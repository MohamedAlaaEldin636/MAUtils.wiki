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

- Didn't separate the base module from its annotation & processor ones since
mostly they are all needed together & rarely used without them. 
- Several approaches differ depending on if java or kotlin consumer code,
So for java consumer code check out the collapsed **Java Consumer Code** Word
for how to use in java which is usually after kotlin how to use examples isa.

## Features [▴](#contents)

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
      implementation 'com.github.MohamedAlaaEldin636.MAUtils:gson:$mautils_version' // has annotation inside (opt-out).
      kapt 'com.github.MohamedAlaaEldin636.MAUtils:gson_processor:$mautils_version'
}
```

## How to use [▴](#contents)

- [Simple Use Cases](#simple-use-cases-)
- [Complex Use Cases](#complex-use-cases-)
- [All Cases](#all-cases-)

### Simple Use Cases [▴](#how-to-use-)

``` kotlin
// Convert custom object with nested type params just by using toJson/fromJson.
val map: Map<String, List<Pair<Int, Int>>> = mapOf("" to listOf(4 to 3, 5 to 3, 33 to 3))
val json = map.toJson()
val value = json.fromJson<Map<String, List<Pair<Int, Int>>>>()
assertEquals(map, value)

// object declaration -> maintain same instance
val objectInstance = ObjectClass // creation code -> object ObjectClass
val json = objectInstance.toJson()
val value = json.fromJson<ObjectClass>()
assertEquals(objectInstance, value)
```

<details>
<summary><i><strong>Java Consumer Code</strong></i></summary>
<p>

``` java
// Custom Object conversion
String json = GsonUtils.toJson(customObject);
CustomObject value = GsonUtils.fromJson(json, CustomObject.class);
assertEquals(customObject, value);

// Type params need GsonConverter -> can be created anonymously or in a single file whatever you like.
Map<String, List<Pair<Integer, Integer>>> map = // ...
GsonConverter<Map<String, List<Pair<Integer, Integer>>>> gsonConverter = new GsonConverter<Map<String, List<Pair<Integer, Integer>>>>() {};
String json = gsonConverter.toJson(map);
Map<String, List<Pair<Integer, Integer>>> value = gsonConverter4.fromJson(json);
assertEquals(map, value);

// In case using a class from a kotlin code created by object declaration -> maintain same instance isa.
ObjectClassA objectClassA = ObjectClassA.INSTANCE;
String json = GsonUtils.toJson(objectClassA); // No need to specify the class as it's inferred from the instance isa.
ObjectClassA value = GsonUtils.fromJson(json, ObjectClassA.class);
assertEquals(objectClassA, value);
```

</p>
</details>

### Complex Use Cases [▴](#how-to-use-)

``` kotlin
// -- sealed classes / abstract classes / interfaces conversion -- //

// Declaration
sealed class SealedClass {
    // Note it has to be data class or object, otherwise you have to define equals fun.
    data class DataClass(var int: Int) : SealedClass()
    object ObjectClass : SealedClass()
}

// Conversion
val sealedClass: SealedClass = SealedClass.DataClass(77)
val json = sealedClass.toJson() // OR sealedClass.toJson<SealedClass>() If hasn't been explicitly defined.
val value = json.fromJson<SealedClass>()
assertEquals(sealedClass, value)

// -- Even if sealedClass/abstractClass/Interface property inside another class -- //

// Declaration
data class DataClass(
    var string: String,
    var sealedClass: SealedClass
)

// Conversion
val dataClass = DataClass(
    "some string",
    SealedClass.ObjectClass
)
val json = dataClass.toJson()
val value = json.fromJson<DataClass>()
assertEquals(dataClass, value)
```

<details>
<summary><i><strong>Java Consumer Code</strong></i></summary>
<p>

``` java
// -- abstract classes / interfaces / sealed classes(in case calling kotlin code) conversion -- //

// Declaration
@MASealedAbstractOrInterface
public abstract class AbstractClass {} // AbstractClass.java file.

public class Impl extends AbstractClass {
    private int integer; // with public getter/setter
    public Impl(int integer) { this.integer = integer; }
    @Override
    public boolean equals(@Nullable Object obj) {
        return obj instanceof Impl && ((Impl) obj).integer == this.integer;
    }
}

// Conversion
AbstractClass abstractClass = new Impl(4);
String json = GsonUtils.toJson(abstractClass, AbstractClass.class); // Note specifying the class here is a must.
AbstractClass value = GsonUtils.fromJson(json, AbstractClass.class);
assertEquals(abstractClass, value);

// And also if AbstractClass type was inside another class as a field's type
// the serialization/deserialization will still happen as expected isa.
```

</p>
</details>

### All Cases [▴](#how-to-use-)

``` kotlin
// Building on `core_android` module work with `Bundle` & using json conversions
// you can put/get cusom objects in a `Bundle` very easily.

// putting values in a bundle.
val bundle = buildBundleGson(
    "string",
    this.customClass,
    33
)

// getting these values 
val getterBundle = bundle.getterBundleGson()
val string = getterBundle.get<String>()
val customClass = getterBundle.get<ReminderOrAction>()
val int = getterBundle.get<Int>()

// verifying the values
assertEquals("string", string)
assertEquals(customClass, this.customClass)
assertEquals(int, 33) 
```

## Dependencies [▴](#contents)

- This module is built on top of the following dependencies
``` groovy
dependencies {
    // Core Android
    api project (':core_android')

    // Gson Annotations
    api project (':gson_annotation') // Can be excluded

    // Kotlin reflection
    api "org.jetbrains.kotlin:kotlin-reflect:$kotlin_version"

    // Gson
    api 'com.google.code.gson:gson:2.8.5'
}
```