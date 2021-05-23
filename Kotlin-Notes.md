# Kotlin Notes

## `Any` vs `Object`

[[Source]](https://stackoverflow.com/questions/38761021/does-any-object)

* At compile time, `kotlin.Any` and `java.lang.Object` are treated as two different types.
* At run time, `kotlin.Any!` and `java.lang.Object` are treated as the same type. But the `!` also means that the type is a _platform type_, which has implications with respect to disabling null checks, etc.
  * Any reference in Java may be `null`, which makes Kotlin’s requirements of strict null-safety impractical for objects coming from Java. Types of Java declarations are treated _specially_ in Kotlin and called _platform types_. Null-checks are relaxed for such types, so that safety guarantees for them are the same as in Java.
    * _Specially treated_ types are not loaded from Java "as is", but are mapped to corresponding Kotlin types. The mapping matters only at compile time; the run-time representation remains unchanged. Java’s primitive types are mapped to corresponding Kotlin types (keeping _platform types_ in mind).
    * When we call methods on variables of _platform types_, Kotlin does not issue nullability errors at compile time, but the call may fail at run time, because of a null-pointer exception or an assertion that Kotlin generates to prevent nulls from propagating.
  
## Casting `Any` to `Int`

[[Source]](https://stackoverflow.com/questions/43876910/how-to-convert-any-to-int-in-kotlin)

## Passing `interface` argument as a lambda function or otherwise

[[Source]](https://stackoverflow.com/questions/41649535/pass-interface-as-parameter-in-kotlin)