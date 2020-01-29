## Sub Documents in Mongoose:
Mongoose is a schema driven ORM, which gives us the opportunity to provide structure to our Mongo documents. By default, Mongo (all NoSQL Databases, really) are not structured by default With the addition of “Sub Documents”, Mongoose gives you the ability to take that a step further and use a schema to describe a deeper part of a data model. This can be useful when a document contains potentially a list of other documents


## Sub-documents docs
Sub Documents are great for supportive data such as comments on a blog post, but they’re not “populated” unless you do this manually. This can be difficult to manage, and does represent a downside to NoSQL modeling