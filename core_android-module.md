# Contents

- [Features](#features-)
- [Download](#download-)
- [Usage](#usage-)
- [Dependencies](#dependencies-)

## Features [▴](#contents)

1. Custom classes -> Spans, Dialogs & Application for common use cases.
2. Binding Adapter functions for better attributes in layout xml.
3. extension functions for core android to facilitate common usages.

## Download [▴](#contents)

- add below in module level gradle
``` groovy
dependencies {
      implementation 'com.github.MohamedAlaaEldin636.MAUtils:core_android:$mautils_version'
}
```

## Usage [▴](#contents)

- [Custom Classes](#custom-classes-)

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
)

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