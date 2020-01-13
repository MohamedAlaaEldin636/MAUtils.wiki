# Contents

- [Features](#features-)
- [Download](#download-)
- [How to use](#how-to-use-)
- [Dependencies](#dependencies-)

## Features [▴](#contents)

1. You can think of this module as kotlin-stdlib it has extension functions to facilitate common usages in kotlin programming language.

## Download [▴](#contents)

- add below in module level gradle
``` groovy
dependencies {
      implementation 'com.github.MohamedAlaaEldin636.MAUtils:core_kotlin:$mautils_version'
}
```

## How to use [▴](#contents)

- We will highlight some of the extension functions used since they are a lot, to check them all out [go here](https://github.com/MohamedAlaaEldin636/MAUtils/tree/master/core_kotlin/src/main/java/mohamedalaa/mautils/core_kotlin/extensions).

- _General.kt
``` kotlin
// In case you would like to return `Unit` and only have a non-null receiver consider below fun.
fun mustReturnUnitAndWantLessPossibleBrackets(int: Int?) = int.performIfNotNull { // this: Int
    // ...
}
// which is better than fun funName() { int?.apply{} } as it has more brackets.
// & better than fun funName() = int?.apply {} as it returns Int? & sometimes you might override a fun that has to return Unit
```

- _SimpleDateFormat.kt

``` kotlin
// Easily format Long time in millis
System.currentTimeMillis().format(
    "d MMM, yyyy" // pattern used in SimpleDateFormat class
)
```

- _Iterable.kt

``` kotlin
// Ever wanted to used the operator `in` with a nullable List to return false if null
// then using `import mohamedalaa.mautils.core_kotlin.extensions.contains` can do the below code.
val list: List<Int>? = // ...
if (3 in list) { /* code not reached if list is `null` */ }
```

## Dependencies [▴](#contents)

``` groovy
dependencies {

    api "org.jetbrains.kotlin:kotlin-stdlib:$kotlin_version"

    api 'org.jetbrains.kotlinx:kotlinx-coroutines-core:1.3.0'

}
```