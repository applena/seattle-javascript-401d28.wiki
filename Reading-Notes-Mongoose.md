# Mongoose SubDocs
https://github.com/applena/API-Server/pull/2
* In Mongoose, this means you can nest schemas in other schemas.
* Subdocuments have save and validate middleware just like top-level documents. Calling save() on the parent document triggers the save() middleware for all its subdocuments, and the same for validate() middleware.

# populate virtuals
https://mongoosejs.com/docs/populate.html#populate-virtuals
* Using mongoose virtuals, you can define more sophisticated relationships between documents.
*  If you want populate virtuals to show up when using functions that rely on JSON.stringify()
* If you're using populate projections, make sure foreignField is included in the projection.

# mongoose middleware
https://mongoosejs.com/docs/middleware.html
* Mongoose has 4 types of middleware: document middleware, model middleware, aggregate middleware, and query middleware. 