## Kotlin

#### 📝 [Kotlin for Python developers](https://khan.github.io/kotlin-for-python-developers/)
_Aasmund Eldhuset_ (2018)

Great all-round tutorial for learning Kotlin. Especially for those coming from Python, where analogies are drawn with familiar concepts from that language, but certainly also useful for developers who don't "speak" Python.

## λ Functional Programming

### General

#### 🎬 [The Functional Programmer's Toolkit](https://www.youtube.com/watch?v=Nrp_LZ-XGsY)
_Scott Wlaschin_ (2019, `01:05:50`)

Fantastic talk by Scott Wlaschin which covers much ground. He talks about first principles of FP, how OOP is _actually_ scary rather than FP, and dives deep into domain modeling, function composition and monads.

Scott Wlaschin is a remarkable speaker who has given much more talks that are worth your while, including _Power of Composition_ and _Functional Design Patterns_.

His website [F# for Fun and Profit](https://fsharpforfunandprofit.com/) is also very nice. I recommend checking out his Railway Oriented Programming articles as well if you'd like to learn function composition and monads with the tangible analogy of railways.

#### 🎬 [Richard Feldman — The Next Paradigm Shift in Programming](https://www.youtube.com/watch?v=6YbK8o9rZfI)
_Richard Feldman_ (2020, `01:08:06`)

Incredible talk which covers a lot of history of programming paradigms. Feldman makes a very good case for how functional programming has solved many problems for programmers simply from the basics, where OO programmers have to rely on all sorts of constructs.

Even if you don't like or are not interested in FP, this talk is an interesting treatise of programming history worth watching. Keep in mind that Feldman is an avid FP advocate and this historical depiction might be biased.

### Domain Modeling and Typing

#### 📝 [Functional Domain Modeling in Kotlin](https://www.47deg.com/blog/functional-domain-modeling/)
_Simon Vergauwen_ (2021)

Great introduction to modeling the domain using types. Covers the basics of Algebraic Data Types and how these are emulated in Kotlin using (among others) sealed classes for sum types and data classes for product types. Also lightly touches on `when` matching and the `Either` type.

#### 📝 [Domain Model Validation In Kotlin: Part 1](https://medium.com/@tibtof/domain-model-validation-in-kotlin-part-1-21fa44c60ef3)
_Tiberiu Tofan_ (2022)

Another very good introduction, which covers the use of inline/value classes, how this improves the explicitness of your data model, and how it allows you to add validation logic to even primitive types.

#### 📝 [Covariance, Contravariance, and Invariance — The Ultimate Python Guide](https://blog.daftcode.pl/covariance-contravariance-and-invariance-the-ultimate-python-guide-8fabc0c24278)
_Paweł Święcki_ (2018)

One might not expect one of the better tutorials out there about generic types to be about Python, but this one seriously clicked for me. If you're looking to understand covariance, invariance and contravariance in types, this is a great place to learn.

#### 📝 [Scala Variance Explained](https://lansalo.com/2017/10/)
_lansolo_ (2017)

Another great blog about generic types. Lots of examples and closer to home for Kotlin developers due to Scala being more similar to it than Python.

### Error Handling

#### 📝 [Functional Error Handling](https://arrow-kt.io/docs/patterns/error_handling/)
_Arrow Core documentation_

From an easy example data model, this tutorial explores exceptions, then nullable types, to ultimately build up to the `Either` monad for error handling.

#### 🎬 [Exception handling in Kotlin with Arrow - Ramandeep Kaur @ Kotlin Dev Day Amsterdam 2021](https://www.youtube.com/watch?v=ipF540mBG9w)
_Ramandeep Kaur_ (2021, `27:24`)

In part yet another talk on using `Either` for error handling, but with focus on the Arrow library and some good explanations of `map` versus `flatMap`.

What sets this talk apart though is Kaur's specific attention for how to design exception handling in your application. She discusses how she believes that in the core of your code, the `Either` type allows for better error/exceptional case encapsulation, and the actual handling of such cases to the user should be done at the outer layer of your application.

### Arrow

#### 🎬 [Functional programming in Kotlin: Exploring Arrow - Ties van de Ven @ Kotlin Dev Day Amsterdam](https://www.youtube.com/watch?v=Wojgv2MeMGU)
_Ties van de Ven_ (2021, `00:39:43`)

Great introduction to the Arrow library, which is pretty much to go companion for programming functionally in Kotlin.

Ties explains some basics about functional programming, and then dives into a very well explained example of error handling using `Either`. He does a great job of explaining the path one takes to get there, and addresses (and answers) critical questions you may have. He also covers lenses, which are a way of dealing with deeply nested data structures.

### Miscellaneous

#### 📝 [Foldl vs Foldr](https://gist.github.com/CMCDragonkai/9f5f75118dda10131764)
_CMCDragonkai_ (2015)

Concise explanation about the conceptual difference between `foldl` and `foldr`. Includes a clear example and picture, with a reference to a page with more detailed information. Great reference.

## 🧪 Testing

### General

#### 🎬 [🚀 DevTernity 2017: Ian Cooper - TDD, Where Did It All Go Wrong](https://www.youtube.com/watch?v=EZ05e7EMOLM)
_Ian Cooper_ (2017, `01:03:54`)

A great explanation of TDD and how it is misunderstood by many developers still to this day. Cooper emphasizes the importance of the distinction between getting green lights to prove your concept, and refactoring afterwards. He also discusses how many developers equivocate "unit" with "method", which really is missing the point. Finally, he makes you think about tests as contracts, and very emphatically states that tests should be decoupled from implementation details (such as private methods).

Great talk where you learn to give TDD another chance!

#### 🎬 [KotlinConf 2019: Testing: Testing by Christina Lee](https://www.youtube.com/watch?v=SIr7mcnVy98)
_Christina Lee_, (2019, `00:43:42`)

Lee makes the case that when you apply proper domain modeling using algebraic data types, your compiler and IDE will implicitly act as a set of continuous tests. She reviews the testing pyramid and identifies that this focus could improve your test coverage greatly with little cost  and much other benefits.