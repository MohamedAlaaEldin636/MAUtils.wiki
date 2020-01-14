# Contents

- [Notes](#notes-)
- [Features](#features-)
- [Download](#download-)
- [How to use](#how-to-use-)
    - [Simple Use Cases](#simple-use-cases-)
    - [Complex Use Cases](#complex-use-cases-)
    - [All Cases](#all-cases-)
- [Dependencies](#dependencies-)

## Notes [▴](#contents)

- This module better be used with [shared_pref_annotation & shared_pref_processor modules](shared_pref_annotation-&-shared_pref_processor-modules) since these will enable you to generate code with annotation and eliminate all the constant
strings for the shared pref file names and keys, it's highly recommended to use annotations
but this module is public instead of being internal in case of old projects which
don't wanna migrate to annotations.

## Features [▴](#contents)

1. for quicker coding it would be better instead of putString putInt to have one function name here is why `Context.sharedPrefSet` exists use it for all types, Also quicker than getting the `SharedPreferences` instance than edit then commit or apply changes all of that in one function with default parameter for common use cases so actually you only provide 3 things fileName, key and value. <br/>
`/*for Java*/ SharedPrefUtils.set`

2. Supports **Any Type** thanks to the other module in this library which is [gson module](gson-&-gson_annotation-&-gson_processor-modules) auto conversion will be done for you so you can save any custom object to `SharedPreference` easily without making the conversion to/from String yourself.
Remember that's only in case the custom type is suitable for `SharedPreferences` otherwise for non-small sizes consider other options such as databases, files or cloud.

3. additional functions are added for quick access instead of getting instance to `SharedPreferences` then performing edits for Ex. clearing all keys removing specific key in the file or checking if a key exists you just provide the file's name and we do the rest but also all other parameters are optional for customizability so No trade-offs for the concise code.

## Download [▴](#contents)

- add below in module level gradle
``` groovy
dependencies {
      implementation 'com.github.MohamedAlaaEldin636.MAUtils:shared_pref_core:$mautils_version'
}
```

## How to use [▴](#contents)

- [Simple Use Cases](#simple-use-cases-)
- [Complex Use Cases](#complex-use-cases-)
- [All Cases](#all-cases-)

### Simple Use Cases [▴](#how-to-use-)

``` kotlin
// No need for specific type name like putString
val string = "string"
context.sharedPrefSet("fileName", "key", string)
string == context.sharedPrefGet("fileName", "key", "") // true

// since Shared preference donot save null types then fallback 
// to delete the key if is null
val int: Int? = /*some code which might be null*/
context.sharedPrefSet("fileName", "key", int, removeKeyIfValueIsNull = true)
assertEquals(
    int,
    context.sharedPrefGet<Int?>("fileName", "key", null)
) // true
```

<details>
<summary><i><strong>Java Code</strong></i></summary>
<p>

``` java
// No need for specific type name like putString
String string = "string";
SharedPrefUtils.set(context, "fileName", "key", string, String.class);
string == SharedPrefUtils.get(context, "fileName", "k1", "", String.class); // true

// since Shared preference donot save null types then fallback
// to delete the key if is null
Integer someInt = /*some code which might be null*/
SharedPrefUtils.set(
    context, "fileName", "key", someInt, Integer.class, true /* removeKeyIfValueIsNull */
);
Integer newSomeInt = SharedPrefUtils.get(
    context, "fileName", "key", null, Integer.class
);
someInt == newSomeInt // true
```

</p>
</details>

### Complex Use Cases [▴](#how-to-use-)

``` kotlin
// Custom Type
data class Address(val fullDetails: String, val abbreviation: String)
data class Person(val name: String, val age: Int, val address: Address)
val listOfPerson = listOf(person1, person2)
context.sharedPrefSet(
    "fileName", 
    "key", 
    listOfPerson, 
    commit = true /* default to false meaning using .apply() to make the change */, 
    mode = Context.MODE_PRIVATE /* default value */
)
assertEquals(
    listOfPerson,
    context.sharedPrefGet("fileName", "key", emptyList())
) // true

// Custom type with nested type params, this as the `gson` module in this
// library states needs GsonConverter class so you can as well add it
// for the conversion so that ANY type can be saved in shared preferences
val value: Pair<Boolean, List<Pair<Int, Pair<Float, Double>>>> = true to listOf(
    5 to (6f to 5.6)
)
context.sharedPrefSet(
    fileName,
    "k3",
    value,
    gsonConverter = GsonConverterPairBooleanAndListPairIntAndPairFloatAndDouble()
)
```

### All Cases [▴](#how-to-use-)

``` kotlin
// clear all keys in a file
context.sharedPrefClearAll("fileName")

// remove 1 key
context.sharedPrefRemoveKey("fileName", "key")

// check if a key exists
context.sharedPrefHasKey("fileName", "key")
```

## Dependencies [▴](#contents)

- This module is built on top of the following dependencies
``` groovy
dependencies {
    // Gson
    api project (':gson')
}
```