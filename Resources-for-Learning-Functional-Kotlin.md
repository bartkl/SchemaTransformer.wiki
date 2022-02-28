## Domain Modeling

#### [Functional Domain Modeling in Kotlin](https://www.47deg.com/blog/functional-domain-modeling/) - Simon Vergauwen
Great introduction to modeling the domain using types. Covers the basics of Algebraic Data Types and how these are emulated in Kotlin using (among others) sealed classes for sum types and data classes for product types. Also lightly touches on `when` matching and the `Either` type.

#### [Domain Model Validation In Kotlin: Part 1](https://medium.com/@tibtof/domain-model-validation-in-kotlin-part-1-21fa44c60ef3) - Tiberiu Tofan
Another very good introduction, which covers the use of inline/value classes, how this improves the explicitness of your data model, and how it allows you to add validation logic to even primitive types.

## Error Handling

#### [Functional Error Handling](https://arrow-kt.io/docs/patterns/error_handling/) - Arrow Core documentation
From an easy example data model, this tutorial explores exceptions, then nullable types, to ultimately build up to the `Either` monad for error handling.

