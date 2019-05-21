# Creating your first application

We'll keep this example to a minimum, but you can easily expand and make it your own.<br>
Imagine you want to keep track of the books you've read. 
All books have authors, but we don't want write this down for every entry. This can be a second app. If we only store the author's name, it wouldn't be of much use. Let's keep track of how many books we read by this author. 

We're going to make two apps: authors, books.<br>
We start of by defining the apps in the system configuration. This is the starting point where Unchained reads the available applications. It's also where we define our [basic routing](#routing).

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
Sources describe other applications. Fields with a source reference their value from the described source. By configuring sources, you assign an application to an internal reference. It sounds more complicated that it really is.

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

This will always get the exposed fields. Suppose you want to show the photo of this author: `source: the_author.photo` (given you've configured a photo field in authors)

## How it works
Every application exposes an ID field. This ID is used as the reference for the requesting application. The referred ID is stored within the current app.<br>

## Advanced
You sometimes want something more complex, like when maintaining two apps for one entity and include the fields of the one in the other. You then want to invert the join. Like for example: 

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
 fields    | Fields configuration   |  X  |  [Configuring fields](###fields) | -
 meta      | Extra configuration, mainly which fields are exposed |  |  | 
 sources   | Configured sources    | O  | [Sources](#sources) | |
 modules   | Configure visibility in modules |  | | |

## Field types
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