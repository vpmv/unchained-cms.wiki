# Creating your first application

We'll keep this example to a minimum, but you can easily expand and make it your own.<br>
Imagine you want to keep track of the books you've read. 
All books have authors, but we don't want write this down for every entry. This can be a second app. If we only store the author's name, it wouldn't be of much use. Let's keep track of how many books by this author we read. 

We're going to make two apps: authors, books.<br>
We start off by defining the apps in the system configuration. This is the starting point where Unchained reads the available applications. It's also where we define our [basic routing](#routing).

```yaml
## /user/config/system/applications.yaml

applications:
    authors: 
      public: false  # let's keep this to ourselves    
    books: ~
    
```

```yaml
# /user/config/applications/authors.yaml
application:
  fields:
    name:
      type: text
      required: true
    surname:
      type: text
      required: true
    books:
      type: number
      source: count_books

  meta:
    exposes: [name, surname]

  sources:
    count_books:
      application: books
      function: count
```

```yaml
# /user/config/applications/books.yaml
application:
  fields:
    author:
      source: author
      required: true
    title:
      type: text
      required: true
    rating:
      type: rating
      options: [ 1,2,3,4,5 ]
    comment:
      type: textbox
      public: false

  meta:
    exposes: [author, title]

  sources:
    author:
      application: authors
```

# Sources
Sources describe other applications. We define sources by an alias and tell the system which application to grab the information from. Fields with a source reference their value from the described source. Source values are referenced internally. Every application exposes certain fields (see `meta`), which are displayed by default.<br> Unless you want something special, you don't need to do anything other than write the link.

It may sound more complicated that it really is:

```yaml
# /user/config/applications/books.yaml
sources:
   the_author:
     application: authors

fields:
   # Because this fields refers to a source, it's automatically configured as a choice and will be visible as such in the backend.
   author:
      source: the_author
```

Because "authors" exposes "name" and "surname", you'll be presented with these values. Suppose you want to show the photo of this author: `source: the_author.photo` (given you've configured a photo field in authors)

## How it works
Every application exposes an ID field. This ID is used as the reference for the requesting application. The referred ID is stored within the current app.<br>

## Advanced
You sometimes want something more complex. Imagine having two apps, one for internal reference and one which is published, referencing each other. You likely want to show the fields of the foreign app, but the primary key belongs to the current. You want an invert join: 

```yaml
# ../riding-gear.yaml
application:
   category: riding
   fields:
      horse:
         source: horses.photo
      saddle:
         type: image
      boots:
         type: image

   sources: {horses: {application: horses}}
```

```yaml
# ../horses.yaml
application:
   category: riding
   fields:
      photo:
        type: image
        required: false
      name:
        type: text
      saddle:
        source: gear.saddle
      boots:
        source: gear.boots
   
   meta:
      # primary exposure is name. So when showing the photo, the name is included as well
      exposes: name

   sources:
       gear:
          application: riding-gear
          invert_join: true  # linking <this>.ID to gear.<horses>.ID
          fields: [saddle, boots] # limit included fields, not required
```

# Pointers
Pointers are special fields, pointing to local fields and calculate their value within an extension. This example uses a custom date range calculation. The application runtime requires the extension `/user/extensions/app_people.php` to exist.

```yaml
# ../people.yaml
#####
#####
   experience:
      type: text
      pointer:
        fields: [date_started, date_stopped]
        type: external
```

```php
<?php
// this example outputs a translatable message`{"time.year.nn", {nn: 2}}`

class People implements \App\System\Constructs\UserExtensionInterface 
{
    public static function transformExperience(array $context)
    {
        /// $context = ['date_started' => "<yyyy-mm-dd>", 'date_stopped' => "<yyyy-mm-dd>"]
        /// ...
        $period = 'year';
        $result = 2;

        return new \App\System\Application\Translation\TranslatableValue($period.'.nn', ['nn' => $result], 'time');
    }
}

```

# Transformers
Transformers allow fancy transformations like date calculations, number formatting and adding text suffixes. This makes it a lot easier to get the output you want. Transformers are configured per field:

```yaml
###
    date_of_birth:
      type: date
      label: Age
      format: ddMMyyyy
      year_min: 99
      year_max: -5 # Y + -5
      required: false
      _transform:
        date:
          round_to: year
```

Field type | Transformers  | Values   | Effect
-----------|---------------|----------|---------
 date      |  *round* <br> *round_to* |  floor, ceil, round <br> year, month, week, day, hour, minute | Round to whole period, up to present              
 number    |  *round* <br> *round_precision* <br> *suffix* | floor, ceil, round <br> \<int\> <br> \<string\> | Round number<br> decimal precision<br>added suffix
 text      |  *suffix* | \<string\> | Add suffix

# Routing

We can easily update the routes for our applications (and categories). Routes are configured with i18n in mind, so you'll need to define an array of locale-route.

```yaml
# /user/config/system/applications.yaml
categories:
   books:
     routes:
        en: books
        de: bucher
        fr: livres

applications:
   authors:
      routes:
        en: authors
        de: autoren
        fr: auteurs
```

# Technical details

## Application definition
Attribute  |  Purpose                | Required | Example   | Default
---------- |----------------------   |  ------- |---------- |------
 category  | Category to contain app |        |  public   |  _default
 name      | Override `title.` translation string   |   | favorite books (= `title.favorite_books`) | application name (e.g. books => `title.books`)
 fields    | Fields configuration   |  X  |  [Configuring fields](#field-definition) | -
 meta      | Extra configuration, mainly which fields are exposed |  |  | 
 sources   | Configured sources    | O  | [Sources](#sources) | |
 modules   | Configure visibility in modules |  | | |

## Field definition
 Attribute | Purpose | Application | Example
-----------|-------------|---------|---------
 type      | The type of the field | | [Field types](#field-types)
 required  | Is this field required? (default `false`) | Boolean (`true`/`false`) | `true`
 public    | Is this field visible to the public? (default: `true`) | Boolean (`true`/`false`) | `false`
 default   | Default value | any except `source` & `pointer` | `fruit: {type: choice, options: [apple, orange, banana], default: 1}` (= orange, arrays start with 0)
 label     | Overrides translation label | any | `books: {type: number, source: count_books, label: "no of books"}` => `label.no_of_books`
 maxlength    | Maximum length | `text`, `number` |
 options   | Options of a `choice` field | `choice`, `rating` | `[apple, orange, banana]`
 multiple  | Allow multiple values? (boolean) | `choice`, source fields | `true`
 source    | Source of the field | Converts field to `choice`, unless specified | authors.photo
 format    | Date/time format within backend | `date`, `datetime` | `"ddMMYYYy"`
 pointer   | Point to other fields and calculate the value | Get date ranges, call extensions | [Using pointers](#pointers)
 dashboard | Manage application dashboard representation | | [Visibility levels](#field-visibility)
 ignored   | Can we ignore this field in the backend? (default: false) | Useful when value is used as a reference | `true` 
 year_min  | Minimal year in date picker | `date`, `datetime` | `"now"`, `15` (now - 15 years), `1999`
 year_max  | Maximum year in date picker | `date`, `datetime` | `"now"`, `15` (now + 15 years), `2150`

Boolean attributes are weak typed, meaning you can either assign them as `1`, `true`, `yes`, `on` or their falsy counterpart.

**Beware when extending `options`**. The values are stored by the index. Adding values in between, will result in shifting values in the frontend. New values must be appended to the back of the list.

### Field types
Type     | SQL equiv  | default length
-------- | --------- | ---- 
text     | varchar | 255   |
image    | varchar | 255   |
file     | varchar | 255   |
url      | varchar | 255   |
textbox  | text    | -   |
date     | date    | -   |
datetime | datetime | -   |
time     | time    |  -  |
choice   | int     |  11  |
number   | int     |  11  |
float    | float   |  11  |
boolean  | tinyint |  1  |
checkbox | tinyint |  1  |
rating   | int     |  11  |

### Field visibility
Manage field visibility within the `dashboard` attribute. Only one level can be assigned per field.
If a field is assigned to the `large` breakpoint, and you're viewing in portrait mode, it is hidden from the large view and displayed in the subtable of a row.

Breakpoint  |  Bootstrap counterpart
------|------------
all       | all (default)
visible   | all
invisible | never <br> The field is only displayed in the Detail module
detail    | none <br> See `invisible`
large     | tablet-l desktop
small     | mobile-p mobile-l tablet-p
desktop   | desktop
portrait  | mobile-p tablet-p
landscape | mobile-l tablet-l
mobile    | mobile-p
tablet    | tablet-l tablet-p

```yaml
#####
#####
    field:
       dashboard:
          visibility: mobile
    field1:
       dashboard:
          visibility: detail
```