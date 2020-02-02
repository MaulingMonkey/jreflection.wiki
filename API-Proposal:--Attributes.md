## Problems

### 1. No access to information about generics

Needed for [API Proposal: Types]

### 2. Possible codegen changes based on actual attributes

* [x] [ConstantValue](https://docs.oracle.com/javase/specs/jvms/se7/html/jvms-4.html#jvms-4.7.2) allows defining constants
* [x] [Deprecated](https://docs.oracle.com/javase/specs/jvms/se7/html/jvms-4.html#jvms-4.7.15) allows marking `#[deprecated]`
* [ ] [Exceptions](https://docs.oracle.com/javase/specs/jvms/se7/html/jvms-4.html#jvms-4.7.5) could allow eliminating `Result`s if the method can throw no exceptions?
* [ ] [Signature](https://docs.oracle.com/javase/specs/jvms/se7/html/jvms-4.html#jvms-4.7.9) for generics info
* [ ] [RuntimeVisibleAnnotations](https://docs.oracle.com/javase/specs/jvms/se7/html/jvms-4.html#jvms-4.7.16) for annotations
* [ ] [RuntimeInvisibleAnnotations](https://docs.oracle.com/javase/specs/jvms/se7/html/jvms-4.html#jvms-4.7.17) for annotations


### 3. No access to @Annotations

There's a few of interest:

#### [`androidx.annotation.*`](https://developer.android.com/reference/androidx/annotation/package-summary)

##### Codegen Shape

* [`@CheckResult`](https://developer.android.com/reference/androidx/annotation/CheckResult) - convert to `#[must_use]`?
* [`@NonNull`](https://developer.android.com/reference/androidx/annotation/NonNull) - `Option` generation
* [`@Nullable`](https://developer.android.com/reference/androidx/annotation/Nullable) - `Option` generation
* [`@Size`](https://developer.android.com/reference/androidx/annotation/Size) - use value arrays instead of slices?

##### Codegen Visibility

* [`@Keep`](https://developer.android.com/reference/androidx/annotation/Keep) - might warn if missing in some JNI scenarios?
* [`@RequiresApi`](https://developer.android.com/reference/androidx/annotation/RequiresApi) - docs?
* [`@RequiresFeature`](https://developer.android.com/reference/androidx/annotation/RequiresFeature) - docs?
* [`@RequiresPermission`](https://developer.android.com/reference/androidx/annotation/RequiresPermission) - docs?
* [`@RestrictTo`](https://developer.android.com/reference/androidx/annotation/RestrictTo)
* [`@VisibleForTesting`](https://developer.android.com/reference/androidx/annotation/VisibleForTesting)

##### Thread Safety

These annotations might be useful for generating or supressing Send/Sync

* [`@AnyThread`](https://developer.android.com/reference/androidx/annotation/AnyThread)
* [`@BinderThread`](https://developer.android.com/reference/androidx/annotation/BinderThread)
* [`@GuardedBy`](https://developer.android.com/reference/androidx/annotation/GuardedBy) - the odd one out, akin to clang thread safety annotations...
* [`@MainThread`](https://developer.android.com/reference/androidx/annotation/MainThread)
* [`@UiThread`](https://developer.android.com/reference/androidx/annotation/UiThread)
* [`@WorkerThread`](https://developer.android.com/reference/androidx/annotation/WorkerThread)

##### Macro Warnings

* [`@CallSuper`](https://developer.android.com/reference/androidx/annotation/CallSuper) - make JNI macros check for super calls?


[API Proposal: Types]: https://github.com/MaulingMonkey/jreflection/wiki/API-Proposal:--Types
