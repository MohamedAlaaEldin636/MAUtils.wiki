# THIS PAGE IS EXPERIMENTAL
# THIS PAGE IS EXPERIMENTAL
# THIS PAGE IS EXPERIMENTAL

# MAUtils <a name="contents"></a>

- Multi-module Android Library to facilitate common usages.
- Each module is built on top of an/other library/s to add new features to it and/or facilitates the usage of its current features.
- Most of the modules will be very useful for almost any Android Application, Since the goal of this Library is to save the developer time by using less boilerplate code for common tasks.
- There are some modules that are stable (via stable releases of this library) so they have been tested and won't change but those are the ones only documented in README.md & here otherwise, the rest are experimental (alpha release), so don't get confused when you see releases without the extension `-alpha.#` this yes means stable but in the meantime for some modules, not the whole library.
- for a temp. in production use, Ex. Google Play publish you can use the stable modules but sometimes this might mean implementing other non-stable modules, So **Make That as the last resort** until the whole library is stable.

# Contents [▴](#mautils)
- [Library Setup](#library-setup-) ( Needed for any module in this library )
    - [Jitpack Environment](#jitpack-environment-)
    - [Library Version](#library-version-)
- [Currently stable modules](#currently-stable-modules-)
    - [gson & gson_annotation & gson_processor modules](#gson--gson_annotation--gson_processor-modules-)
        - [`Full Details`](gson-&-gson_annotation-&-gson_processor-modules)
    - [shared_pref_core module](#shared_pref_core-module-)
        - [`Full Details`](shared_pref_core-module)
    - [shared_pref_annotation & shared_pref_processor modules](#shared_pref_annotation--shared_pref_processor-modules-)
        - [`Full Details`](shared_pref_annotation-&-shared_pref_processor-modules)
    - [core_android module](#core_android-module-)
        - [`Full Details`](core_android-module)
    - [core_kotlin module](#core_kotlin-module-)
        - [`Full Details`](core_kotlin-module)
- [License](#license-)

# Library Setup [▴](#contents-)

- [Jitpack Environment](#jitpack-environment-)
- [Library Version](#library-version-)

## Jitpack Environment [▴](#library-setup-)

in your Gradle **Top-level build file** add below code

``` groovy
allprojects {
    repositories {
    	// ...
    	maven { url 'https://jitpack.io' }
    }
}
```

## Library Version [▴](#library-setup-)

Ensure having mautils_version defined in your Gradle **Top-level build file** as below

``` groovy
buildscript {
    ext.mautils_version = '1.1.0'
}
```

_**OR**_ in your gradle **app module** as below

``` groovy
dependencies {
    def mautils_version = '1.1.0'
}
```

# Currently stable modules [▴](#contents-)

- [gson & gson_annotation & gson_processor modules](#gson--gson_annotation--gson_processor-modules-)
- [shared_pref_core module](#shared_pref_core-module-)
- [shared_pref_annotation & shared_pref_processor modules](#shared_pref_annotation--shared_pref_processor-modules-)

## gson & gson_annotation & gson_processor modules [▴](#currently-stable-modules-)

- [Full Details](gson-&-gson_annotation-&-gson_processor-modules)

### Features [▴](#gson--gson_annotation--gson_processor-modules-)

1. support conversion to/from JSON just by using extension functions of `Any?.toJson` & `String?.fromJson`.
2. support conversion of **sealed classes** / **abstract classes** / **interfaces**
this is only where the annotation is needed and only for root type, Not needed for nested ones.
3. (kotlin) object keyword(class) conversion maintains the same instance.
4. support conversion for the above cases even if they are inside another class as a property.
5. Supports conversions of types with type params even in case of nested type params no matter how deep nesting is, Without the use of `TypeToken` for kotlin consumer code 
(for java consumer code `GsonConverter` is needed in case of any type params like `TypeToken`) isa.
6. building on top of [`core_android module`](core_android-module) for `Bundle` using `buildBundleGson(vararg values: Any?)`
to save any custom object on a bundle, And surely that is, in addition, to put & get values from bundle easily without the need of explicitly mentioning the key
which is already the feature of `buildBundle` in [`core_android module`](core_android-module). 

## shared_pref_core module [▴](#currently-stable-modules-)

- [Full Details](shared_pref_core-module)

### Features [▴](#shared_pref-module-)

1. Custom classes -> Spans, Dialogs & Application for common use cases.
2. Binding Adapter functions for better attributes in layout xml.
3. extension functions for core android to facilitate common usages.

## shared_pref_annotation & shared_pref_processor modules [▴](#currently-stable-modules-)

- [Full Details](shared_pref_annotation-&-shared_pref_processor-modules)

### Features [▴](#shared_pref_annotation--shared_pref_processor-modules-)

1. eliminates the need of a lot of constants in your codebase to define your `SharedPreferences` files names and their keys now by an annotation specific functions made according to that specific key so more concise code in generating and calling the `SharedPreferences` key/value pairs.

2. Since it's built on top of [shared_pref_core module](shared_pref_core-module) it supports **Any Type** not just the types supported by `SharedPreferences` thanks to [gson module](gson-&-gson_annotation-&-gson_processor-modules) of this library isa.

3. Supports additional functions not just setter/getter for key/value pairs for ex. to have an onChange listener for `SharedPreferences` you would need the file name and get an instance then register now a function will be created for you only if you require it in the annotation `MASharedPrefFileConfigs` to register/unregister and a lot of other functions as well to have full control to do whatever suits your use case.

4. supports default value in annotation so when you call `Context.sharedPref${FileName}_GetName()` function to get a value of a key `name` for example there will be only optional arguments no required arguments needed for more concise and better and faster coding for you, also if you don't specify a default value then it will be auto-created for you which is gonna be `0` for numbers, empty string for `String`, `false` for `Boolean` and `null` for custom types, **Also** defaultValue accepts kotlin code expressions so you can make the default value emptyList() for example if you want isa.




