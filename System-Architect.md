# Database Design

## Data model: Question

### Structure

#### Question::

- createdAt: ISO-8601
- updatedAt: ISO-8601
- doctype: "question"
- @version: "1.0.0"
- category: String
- content: String
- contentType: Enum<String>
- choices: [Choice]
- author: String
- status: String

#### Choice::

- id: String
- text: String
- correct: Boolean

```
{
  "_id": "070bc842a2271958f4298c580e872c5b",
  "_rev": "17-3bab8e2cda3a4e9c5c60518c53b445f0",
  "createdAt": "2015-04-27T09:49:56.649Z",
  "updatedAt": "2015-04-28T01:16:51.866Z",
  "doctype": "question",
  "@version": "1.0.0",
  "category": "book",
  "content": "Who wrote the book of Acts?",
  "contentType": "text",
  "choices": [
    {
      "id": "a",
      "text": "Matthew"
    },
    {
      "id": "b",
      "text": "Luke",
      "correct": true
    },
    {
      "id": "c",
      "text": "John"
    }
  ],
  "author": "tom",
  "status": "public"
}
```

### Views

#### Questions: Admin View

Accessible only to the admin portal, items are indexed by the natural `_id` key.

#### Questions: Public View

- Used mainly in the public view, items are indexed by `[category, status]` composite key.
- Only item with `status == 'public'` are visible

#### Question Categories: Public View

- Used to list all available categories of questions

# User Roles

## Admin

## Moderator

## Editor

## Public User

# Server Application Design

## User Authentication

### Admin User

Admin users must created and maintained manually as they can perform system wide alternations.

### Public User

Public user are generated/register on the fly as the log in with a valid auth token from a OAuth2 provider (Facebook, Twitter, Google...).

Personal information of public users is revealed as much as they allow.

## Random Question Generation

Random questions are generated in CouchDB using a specialised view `public-question-r1`. The view is defined by the map function

```
function (doc) {
  if (doc.doctype==='question' && doc.status==='public') {
    emit([doc.category,doc.rFactor[Math.floor(Math.random() * 3)]], doc);
  }
}
```

which will shuffle questions based on the `rFactor` attribute of each questions.

## Sharable Results