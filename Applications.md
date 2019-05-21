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