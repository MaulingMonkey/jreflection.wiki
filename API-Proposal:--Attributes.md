## Problems

### 1. No access to information about generics

Needed for [API Proposal: Types]

### 2. No access to @Attributes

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
