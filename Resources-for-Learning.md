## Functional Programming

### General

#### 🎬 [The Functional Programmer's Toolkit](https://www.youtube.com/watch?v=Nrp_LZ-XGsY) - Scott Wlaschin (2019, `01:05:50`)
Fantastic talk by Scott Wlaschin which covers much ground. He talks about first principles of FP, how OOP is _actually_ scary rather than FP, and dives deep into domain modeling, function composition and monads.

Scott Wlaschin is a remarkable speaker who has given much more talks that are worth your while. His website [F# for Fun and Profit](https://fsharpforfunandprofit.com/) is also very nice. I recommend checking out his _Railway Oriented Programming_ articles as well if you'd like to learn function composition and monads with the tangible analogy of railways.

### Domain Modeling

#### 📝 [Functional Domain Modeling in Kotlin](https://www.47deg.com/blog/functional-domain-modeling/) - Simon Vergauwen
Great introduction to modeling the domain using types. Covers the basics of Algebraic Data Types and how these are emulated in Kotlin using (among others) sealed classes for sum types and data classes for product types. Also lightly touches on `when` matching and the `Either` type.

#### 📝 [Domain Model Validation In Kotlin: Part 1](https://medium.com/@tibtof/domain-model-validation-in-kotlin-part-1-21fa44c60ef3) - Tiberiu Tofan
Another very good introduction, which covers the use of inline/value classes, how this improves the explicitness of your data model, and how it allows you to add validation logic to even primitive types.

### Error Handling

#### 📝 [Functional Error Handling](https://arrow-kt.io/docs/patterns/error_handling/) - Arrow Core documentation
From an easy example data model, this tutorial explores exceptions, then nullable types, to ultimately build up to the `Either` monad for error handling.