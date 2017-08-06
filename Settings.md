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