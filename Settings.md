# Overview
In order to decrease duplication and give the user possibility to turn off _specific_ default behaviour, the `GanalyticsSettings` was introduced. Currently there are 4 cases when settings can come to help:

1. When user have to use Prefix for many actions with always same splitter
2. When for overall analytics some specific `NamingConvention` is applied. (**small bonus:** in settings is not necessary to define one of conventions from `NamingConventions` enumeration, any implementation of `NamingConvention` interface is acceptable)
3. When it is necessary to keep _Ananlytics_ prefix for category
4. When you need to define set of label converters in one place

# Settings
### Prefix Splitter
When it is needed to keep for actions category prefix, the `@Prefix` annotation can be used. But there are cases, when prefix and action must be split with some prefix. When in most or all cases same splitter is used, it is allowed to define it in global settings.

For example:
```kotlin
interface SomeInterface1 {
    @Prefix(splitter = "_") fun method1();
    fun method2();
}

interface SomeInterface1 {
    fun method1();
    @Prefix(splitter = "_") fun method2();
}
```
will produce next events:
```kotlin
Event(category = "someinterface1", action = "someinterface1_method1")
Event(category = "someinterface1", action = "method2")
Event(category = "someinterface2", action = "method1")
Event(category = "someinterface2", action = "someinterface2_method2")
```
When `prefixSplitter` in global settings is set to "_" then first snippet will be changed to:
```kotlin
interface SomeInterface1 {
    @Prefix fun method1();
    fun method2();
}

interface SomeInterface1 {
    fun method1();
    @Prefix fun method2();
}
```
Thus, the duplication will be eliminated

### Naming Convention
There are some cases when it is needed to use one global naming convention for all [Category](https://github.com/programmerr47/ganalytics/wiki/Interfaces#category-interfaces) and [Group](https://github.com/programmerr47/ganalytics/wiki/Interfaces#group-interfaces) interfaces. Then setting `namingConvention` can be used.

**Note:** if there is only one _group interface_ and it is needed to use convention from [standard pack](https://github.com/programmerr47/ganalytics/blob/master/ganalytics-core/src/main/java/com/github/programmerr47/ganalytics/core/conventions.kt) then `@Convention` annotation can be applied to single _group interface_.

Main advantages of usage `namingConvention` settings compare to group interface annotation, is:
1. Ability to use several _group interfaces_ without duplicating annotation
2. Ability to use completely custom naming convention **_(currently it is not possible throw annotation)_**

### Disabling cutting off _Analytics_ prefix
By default for all interfaces that have _Analytics_ prefix in their name, this prefix is cutting off. The exception will be explicit declaration of _category_ name through `@Category` annotation:

For example:
```kotlin
interface AnalyticsInterface {
    fun method();
}
```
will transform to `Event(category = "interface", action = "method")`.
But:
```kotlin
@Category("analyticsinterface")
interface AnalyticsInterface {
   fun method();
}
```
will transform to `Event(category = "analyticsinterface", action = "method")`

So, there are cases when _Analytics_ prefix must be stayed. One of major is unexpected default behavior. For the possibility to disable cutting off unnecessary _Analytics_ prefix, `cutOffAnalyticsClassPrefix` is introduced. **By default** it is **true**. When it is set to **false** then _Analytics_ prefix will remain, thus, no need to put explicit `@Category` annotations (for above snippet of code)

### Type converters for _labels_
From [documentation of](https://github.com/programmerr47/ganalytics/wiki/Annotations#label) `@Label` annotation it is known, that user can explicitly point how to convert passing argument to appropriate _label_ through special `LabelConverter` implementation.

But there are cases, when a lot of labels with same type are passed as parameters through different methods. Moreover, there are situations, when it is more appropriate to gather all converters in one place instead of passing each one in its own position.

Besides, when implementation of `LabelConverter` is passed through annotation, it has to meet the next requirements:
1. Be defined in explicit class
2. Has an [object declaration](https://kotlinlang.org/docs/reference/object-declarations.html#object-declarations) or empty constructor

In some cases it is not acceptable, that's why `labelTypeConverters` setting is introduced.
There are three main usage of that setting:
1. [PlusAssign](https://kotlinlang.org/docs/reference/operator-overloading.html#assignments) and [Plus](https://kotlinlang.org/docs/reference/operator-overloading.html#arithmetic) operators
```kotlin
labelTypeConverters += TypeConverterPair<DummyDataClass> { it.name } +
                        TypeConverterPair<DummyReversedClass> { it.id.toString() } +
                        (DummyClass::class.java to TypeConverter<DummyClass> { it.name })
```
2. [Varargs](https://kotlinlang.org/docs/reference/functions.html#variable-number-of-arguments-varargs)
```kotlin
labelTypeConverters = converters(
                DummyDataClass::class.java to TypeConverter<DummyDataClass> { it.name },
                DummyReversedClass::class.java to TypeConverter<DummyReversedClass> { it.id.toString() },
                TypeConverterPair<DummyClass> { it.name })
```
3. _For **java** users_ 
```java
settings
        .addTypeConverter(DummyDataClass.class, DummyDataClass::getName)
        .addTypeConverter(DummyReversedClass.class, it -> String.valueOf(it.getId()))
        .addTypeConverter(DummyClass.class, DummyClass::getName);
```

By default, if for Type **_A_** introduced `LabelConverter` implementation through settings, then for type **_B_**  (_which is subtype to **A**_) this converter will be applied, if there is no registered converter for type **_B_** and there is no converter through `@Label` annotation. To disable that default behavior, `useTypeConvertersForSubType` must be set to **false**.

# Example
Below an example of formulating `GanalyticsSettings` is shown (in Kotlin):
```kotlin
GanalyticsSettings {
    cutOffAnalyticsClassPrefix = false
    prefixSplitter = "_"
    namingConvention = NamingConventions.LOWER_SNAKE_CASE
    useTypeConvertersForSubType = false
    labelTypeConverters += TypeConverterPair<DummyDataClass> { it.name } +
            TypeConverterPair<DummyReversedClass> { it.id.toString() } +
            TypeConverterPair<DummyClass> { it.run { "$id.$name" } }
}
```