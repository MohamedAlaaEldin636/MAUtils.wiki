# Contents

- [Features](#features-)
- [Download](#download-)
- [Usage](#usage-)
    - [Custom Classes](#custom-classes-)
    - [Data Binding](#data-binding-)
    - [Extension Functions](#extension-functions-)
- [Dependencies](#dependencies-)

## Features [▴](#contents)

1. Custom classes -> Spans, Dialogs & Application for common use cases.
2. Binding Adapter functions for better attributes in layout xml.
3. extension functions for core android to facilitate common usages.

## Download [▴](#contents)

- add below in module level gradle
``` groovy
android {
    dataBinding { // Required even if you won't use data binding since this module use it.
        enabled = true
    }
}
dependencies {
    implementation 'com.github.MohamedAlaaEldin636.MAUtils:core_android:$mautils_version'
}
```

## Usage [▴](#contents)

- We will highlight some of the utilities used since they are a lot, to check them all out [go here](https://github.com/MohamedAlaaEldin636/MAUtils/tree/master/core_android/src/main/java/mohamedalaa/mautils/core_android).

- [Custom Classes](#custom-classes-)
- [Data Binding](#data-binding-)
- [Extension Functions](#extension-functions-)

### Custom Classes [▴](#usage-)

- Spans
``` kotlin
// DrawableSpan -> replaces chars with a drawable with a height == text line Height & width == drawable.intrinsicWidth
spannable[0..4] = DrawableSpan(drawable)

// LinkSpan -> clickable span that is when clicked if the url refers to an email launches an email but if refers 
// to a weblink launches a browser with optional force show in google play app in case you wanna show your application
// on google play for example.
spannable[0..4] = LinkSpan("https://www.google.com")
```

- DialogFragments
``` kotlin
// MADialogFragment -> override it to put features to your dialog just from the optional params it provides along 
// with additional helpful functions.
class SomeDialogFragment : MADialogFragment(
    widthIsMatchPrent = true,
    heightIsMatchPrent = false,
    windowGravity = Gravity.CENTER,
    canceledOnTouchOutside = false
) { /* ... */ }

// MALoadingDialogFragment -> show non-dissmiss-able dialog with circular progress bar and a semi transparent background
// Useful if you want no interaction from the user while loading something (only can be dismissed by the developer).
val loadingDialog = MALoadingDialogFragment()
loadingDialog.show(supportFragmentManager)
// do some work
loadingDialog.dismiss()

// also note in case you wanna use a code that needs to run in the background
// and/or run a suspend function and auto dismiss when done checkout the below extension fun
viewModel.beforeAndAfterDismissInLoadingDialog(supportFragmentManager, Dispatchers.IO, before = {
    // code while showing the loading dialog with CoroutineScope.
}, after = {
    // code after the dismiss of the dialog runs on Dispatchers.MAIN.
})
```

### Data Binding [▴](#usage-)

- BAEditText ( Binding Adapters - any class prefixed with BA it stands for Binding Adapter )

In case you want to use `text=@={viewModel.mutableLiveData}` then observe change via `viewModel.mutableLiveData.observe()`
you will notice in case of dynamically changing `viewModel.mutableLiveData` the observer `onChange` fun will be triggered
twice, Also you can't distinguish between user changes and dynamic changes on the `onChange` fun & that's why
below code is used.
``` xml
<EditText
    editText_textTwoWay="@={viewModel.mutableLiveDataEditTextContent}"
    editText_textTwoWay_enableDistinguishChangeCauser="@{true}"
    ... /> <!-- second attribute is optional -->
```
``` kotlin
// Now the dynamic change will make only 1 trigger also if the optional attribute is provided 
// you can distinguish if it is a user/dynamic change
viewModel.mutableLiveDataEditText1.observe(this, Observer {
    val isUserInputChangeNotDynamicallyChanged = binding.editText
        .getTag(R.id.editText_textTwoWay_isUserInputChangeNotDynamicallyChanged) as? Boolean
    val toastMsg = when (isUserInputChangeNotDynamicallyChanged) {
        true -> {
            "User Change"
        }
        false -> {
            "Dynamic Change"
        }
        null -> {
            "UNKNOWN Change" // If the second attribute wasn't true in the xml or wasn't provided.
        }
    }

    toast(toastMsg) // extension fun in _Context_UI.kt
})
```
Another Binding Adapter
``` xml
<!-- In case you want to clear image in an ImageView depending on a condition -->
<ImageView
    imageView_setImageResOrRemove="@{viewModel.liveDataRemoveImage ? null : R.drawable.ic_image}"
    ... />
```

### Extension Functions [▴](#usage-)

- _Bundle.kt

Ever tired of declaring keys for bundle put/get, Check out the below code.
``` kotlin
// To put values in the bundle use one of the below functions
val bundle = buildBundle( // creates a new Bundle with the following values
    33, // Int
    "string", // String
    false // Boolean
)
// OR if in case of using `onSaveInstanceState` fun, meaning have an existing bundle
// but use one per bundle not both which isn't logically needed
bundle.addValues(
    33, // ...
)

// Then the only restriction when retrieving is to get them in the same order they were put.
val getterBundle = bundle.getterBundle()
val int = getterBundle.get<Int>()
val string = getterBundle.get<String>()
val boolean = getterBundle.get<Boolean>()
```
In case you want to explicitly put the keys, But tired of explicitly use a function name for the specific type
and want instead of `.putString` or `.putBoolean` just use `put` or `add` and it is auto inferred, check out below code.
``` kotlin
bundle.addValuesWithKeys(
    "key1" to 32,
    "key2" to true // and so on...
)
```

## Dependencies [▴](#contents)

``` groovy
dependencies {

    // Core Kotlin
    api project (':core_kotlin')

    // Kotlin stdlib-jdk8
    api "org.jetbrains.kotlin:kotlin-stdlib-jdk8:$kotlin_version"

    // Core
    api "androidx.core:core-ktx:$core_version"

    // Fragment
    api "androidx.fragment:fragment-ktx:$fragment_version"

    // Lifecycle -> Runtime(Ex. lifecycleScope)
    api "androidx.lifecycle:lifecycle-runtime-ktx:$lifecycle_version"

}
```