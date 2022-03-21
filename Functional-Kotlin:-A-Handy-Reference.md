# Algebraic Data Types
Kotlin has no native support for Algebraic Data Types (ADTs), nor does it have a `type` construct specifically to create types. Therefore, various sorts of classes are used to emulate ADTs.

## Sum Types

### Enumerations
The most simple cases are enumerations, which have a native construct in Kotlin:

```kotlin
enum class Vehicle {
    CAR,
    BIKE
}
```

You can then refer to these enumerated values as `Vehicle.CAR` and `Vehicle.BIKE`.

### Sealed classes
Often enumerated values won't suffice. In these cases we can use the sealed class to emulate the sum type:

```kotlin
sealed class Vehicle {
    data class Car(val isElectrical: Boolean) : Vehicle()
    data class Bike(val type: String) : Vehicle()
}
```

Note that each data class represents a type, but also serves as its data constructor. Using this `Vehicle` type would look like this:

```kotlin
val suzuki = Vehicle.Car(isElectrical = true)
```

An alternative way of structuring the code would be as follows:

```kotlin
sealed class Vehicle

data class Car(val isElectrical: Boolean) : Vehicle()
data class Bike(val type: String) : Vehicle()
```

This is equivalent, except for the fact that now the `Car` and `Bike` types are member of the global namespace, rather than the one defined by the `Vehicle` type. So, this way, usage would looke like:

```kotlin
val suzuki = Car(isElectrical = true)
```

#### Can't Reuse Types
It may be useful to note something that may be expected to work, but does not, namely the following:

```kotlin
// This does not work.
data class Email(val address: String)

sealed class Person {
    Email
}
```

Even trying to work around this using `typealias` (which would be ugly and limiting anyways) won't do:

```kotlin
data class Email(val address: String)

sealed class Person {
    typealias Email = Email  // Error: `typealias` cannot be used in local and nested scope.
}
```

So there's no way to use an existing type definition in a sealed class. That's a shame, since it thwarts reusage of types that occur in multiple ADTs. For instance, suppose that in the example above there was also an ADT called `ContactOptions`, then `Email` could have been reused there. Sadly, this cannot be done.

#### Value Classes vs Data Classes
Finally, there's cases where instead of data classes it makes sense to choose (inline) value classes. They allow wrapping primitive and 3rd party types in a performant way. Note that they are limited to one argument, so they cannot replace data classes fully. Which one to choose depends on the situation.

## Product Types
