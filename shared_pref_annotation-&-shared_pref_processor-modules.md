# Contents

- [Features](#features-)
- [Download](#download-)
- [How to use](#how-to-use-)
    - [Simple Use Cases](#simple-use-cases-)
    - [Complex Use Cases](#complex-use-cases-)
    - [All Cases](#all-cases-)
- [Dependencies](#dependencies-)
- [Release Notes](#release-notes-)
    - [Version `1.2.0`](#version-120-)
    - [Version `1.1.0`](#version-110-)

## Features [▴](#contents)

1. eliminates the need of a lot of constants in your codebase to define your `SharedPreferences` files names and their keys now by an annotation specific functions made according to that specific key so more concise code in generating and calling the `SharedPreferences` key/value pairs.

2. Since it's built on top of [shared_pref_core module](shared_pref_core-module) it supports **Any Type** not just the types supported by `SharedPreferences` thanks to [gson module](gson-&-gson_annotation-&-gson_processor-modules) of this library isa.

3. Supports additional functions not just setter/getter for key/value pairs for ex. to have an onChange listener for `SharedPreferences` you would need the file name and get an instance then register now a function will be created for you only if you require it in the annotation `MASharedPrefFileConfigs` to register/unregister and a lot of other functions as well to have full control to do whatever suits your use case.

4. supports default value in annotation so when you call `Context.sharedPref${FileName}_GetName()` function to get a value of a key `name` for example there will be only optional arguments no required arguments needed for more concise and better and faster coding for you, also if you don't specify a default value then it will be auto-created for you which is gonna be `0` for numbers, empty string for `String`, `false` for `Boolean` and `null` for custom types, **Also** defaultValue accepts kotlin code expressions so you can make the default value emptyList() for example if you want isa.

## Download [▴](#contents)

- add below in module level gradle
``` groovy
// Note since generated code by annotation processor is kotlin code
// so below is needed even if you are a java developer for the generated
// code to work properly
apply plugin: 'kotlin-android'
apply plugin: 'kotlin-kapt'
// ...
dependencies {
      implementation 'com.github.MohamedAlaaEldin636.MAUtils:shared_pref_core:$mautils_version'
      implementation 'com.github.MohamedAlaaEldin636.MAUtils:shared_pref_annotation:$mautils_version'
      kapt 'com.github.MohamedAlaaEldin636.MAUtils:shared_pref_processor:$mautils_version'
}
```

## How to use [▴](#contents)

- [Simple Use Cases](#simple-use-cases-)
- [Complex Use Cases](#complex-use-cases-)
- [All Cases](#all-cases-)

### Simple Use Cases [▴](#how-to-use-)

``` kotlin
// have a key/value pair of type Boolean ( auto default value false )
@MASharedPrefPair(
    name = "nonNullBoolean",
    type = MAParameterizedKClass(
        nonNullKClasses = [
            Boolean::class
        ]
    )
)
// have a key/value pair of type Set<String?> 
// ( nullable type param + kotlin expression default value + support java consumer code )
@MASharedPrefPair(
    name = "setOfNullableStrings",
    defaultValue = "setOf()",
    type = MAParameterizedKClass(
        maKClass = [
            MAKClass(Set::class),
            MAKClass(String::class, true)
        ]
    ),
    supportJavaConsumerCode = MASharedPrefKeyValuePair.JavaConsumerCode.SUPPORT
)
class _SomeClassName

// which will generate the following code.

@Synchronized
fun Context.sharedPref_SomeClassName_SetNonNullBoolean(
    value: Boolean, 
    commit: Boolean = false
): Boolean? = sharedPrefSet<Boolean>(
    privateFileName, "nonNullBoolean", value, Context.MODE_PRIVATE, commit
)
@Synchronized
fun Context.sharedPref_SomeClassName_GetNonNullBoolean(
    defValue: Boolean = false
): Boolean = sharedPrefGet<Boolean>(
    privateFileName, "nonNullBoolean", defValue, Context.MODE_PRIVATE
)

@JvmName("setSetOfNullableStrings")
@JvmOverloads
@Synchronized
fun Context.sharedPref_SomeClassName_SetSetOfNullableStrings(
    value: Set<String?>,
    commit: Boolean = false
): Boolean? = sharedPrefSet<Set<String?>>(
    privateFileName, "setOfNullableStrings", value, Context.MODE_PRIVATE, commit
)

@JvmName("getSetOfNullableStrings")
@JvmOverloads
@Synchronized
fun Context.sharedPref_SomeClassName_GetSetOfNullableStrings(
    defValue: Set<String?> = setOf()
): Set<String?> = sharedPrefGet<Set<String?>>(
    privateFileName, "setOfNullableStrings", defValue, Context.MODE_PRIVATE
)
```

- Another Example

``` kotlin 
// -> add import statements for anything needed to be imported in expressions to use them,
// But no need to import custom types as long as they are declared in type parameter of the annotation isa. 
// -> add additional functions for `SharedPreferences` needed to be used in your code.
@MASharedPrefFileConfigs(
    imports = [
        "mohamedalaa.mautils.sample.general_custom_classes.randomInstanceExtensionFun",
    ],
    addClearFun = true,
    addSharedPrefChangeListener = true,
)
// Custom type.
@MASharedPrefPair(
    name = "person",
    defaultValue = "Person.randomInstanceExtensionFun()",
    type = MAParameterizedKClass(
        maKClass = [
            MAKClass(Person::class, true)
        ]
    )
)
class _SomeClassName

// which will generate the following code.

@Synchronized
fun Context.sharedPref_SomeClassName_clearAll(commit: Boolean = false): Boolean? =
    sharedPrefClearAll(privateFileName, Context.MODE_PRIVATE, commit)

fun Context.sharedPref_SomeClassName_registerSharedPrefChangeListener(
    listener: SharedPreferences.OnSharedPreferenceChangeListener
): Unit = sharedPref_SomeClassName_asSharedPreferences().registerOnSharedPreferenceChangeListener(listener)
fun Context.sharedPref_SomeClassName_unregisterSharedPrefChangeListener(
    listener: SharedPreferences.OnSharedPreferenceChangeListener
): Unit = sharedPref_SomeClassName_asSharedPreferences().unregisterOnSharedPreferenceChangeListener(listener)

@Synchronized
fun Context.sharedPref_SomeClassName_SetPerson(
    value: Person?, 
    commit: Boolean = false
): Boolean? = sharedPrefSet<Person?>(
    privateFileName, "person", value, Context.MODE_PRIVATE, commit
)
@Synchronized
fun Context.sharedPref_SomeClassName_GetPerson(
    defValue: Person? = Person.randomInstance()
): Person? = sharedPrefGet<Person?>(
    privateFileName, "person", defValue, Context.MODE_PRIVATE
)
```

### Complex Use Cases [▴](#how-to-use-)

``` kotlin
// Even if type has a very deep nested type params the conversion will be done for you.
@MASharedPrefPair(
    name = "nestedTypeParam",
    // defaultValue must be provided, since default value for custom types is null and type specified requires non-null isa.
    defaultValue = "emptyList()",
    type = MAParameterizedKClass(
        nonNullKClasses = [
            List::class, Pair::class, Pair::class, Int::class, Set::class, Float::class, String::class
        ]
    ),
    supportJavaConsumerCode = MASharedPrefPair.JavaConsumerCode.DO_NOT_SUPPORT
)

// The generated code will be as the following isa.

@Synchronized
fun Context.sharedPref_SomeClassName_SetNestedTypeParam(
    value: List<Pair<Pair<Int, Set<Float>>, String>>, 
    commit: Boolean = false
): Boolean? = sharedPrefSet<List<Pair<Pair<Int, Set<Float>>, String>>>(
    privateFileName, "nestedTypeParam", value, Context.MODE_PRIVATE, commit
)
@Synchronized
fun Context.sharedPref_SomeClassName_GetNestedTypeParam(
    defValue: List<Pair<Pair<Int, Set<Float>>, String>> = emptyList()
): List<Pair<Pair<Int, Set<Float>>, String>> = sharedPrefGet<List<Pair<Pair<Int, Set<Float>>, String>>>(
    privateFileName, "nestedTypeParam", defValue, Context.MODE_PRIVATE
)
```

### All Cases [▴](#how-to-use-)

``` kotlin
@MASharedPrefFileConfigs(
    addClearFun = true,
    addFileNameFun = true,
    addSharedPrefChangeListener = true,
    addSharedPrefInstanceFun = true
)
@MASharedPrefPair(/* ... */)
class _SomeClassName

// clear all keys in a file
context.sharedPrefClearAll("fileName")

// remove 1 key
context.sharedPrefRemoveKey("fileName", "key")

// check if a key exists
context.sharedPrefHasKey("fileName", "key")

// Get file name
SharedPref_SomeClassName_NoContext.fileName()

// Get Shared Preferences instance
context.sharedPref_SomeClassName_asSharedPreferences()
```

## Dependencies [▴](#contents)

- This module is built on top of the following dependencies + it needs the existence of [shared_pref_core module](#shared_pref_core-module) in your App.
``` groovy
dependencies {
    // Kotlin standard library
    api "org.jetbrains.kotlin:kotlin-stdlib:$kotlin_version"
}
```

## Release Notes [▴](#contents)

### Version `1.2.0` [▴](#release-notes-)

- `MASharedPrefKeyValuePair` is now deprecated & instead use `MASharedPrefPair`
    - just depending on type the nullability will be determined for everything so no need for additional boolean values.
    - no need for manual conversion since auto conversion is efficient enough isa.
- `MASharedPrefGsonConverter` is deprecated as it's not needed at all even
for java consumer code since the generated code will be in kotlin & full type
info will be known so no need to provide it for conversion isa.

### Version `1.1.0` [▴](#release-notes-)

- the stable release of the module.