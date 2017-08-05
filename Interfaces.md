# Overview
Currently, [Ganalytics](https://github.com/programmerr47/ganalytics) works with two types of interface.
1. **_Category Interfaces_** that produce output events. Example:
```kotlin
interface SampleInterface {
    fun method1()
    fun method1(String label)
}
```
will produce next events:
- invocation `sampleInterface.method1()` -> *category*="sampleinterface", *action*="method1"
- invocation `sampleInterface.method2("test")` -> *category*="sampleinterface", *action*="method2", *label*="test"
2. **_Group Interfaces_**  that produce **_Category Interfaces_**. They have next structure:
```kotlin
interface SampleGroupInterface {
    fun method1(): SampleInterface1
    fun method2(): SampleInterface2
}
```

# Category Interfaces
Those types of interfaces are used for producing output events.