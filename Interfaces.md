# Overview
Currently, [Ganalytics](https://github.com/programmerr47/ganalytics) works with two types of interface.
1. **_Category Interfaces_** that produce output events. Example:
```kotlin
interface CategoryInterface {
    fun action()
    fun otherAction(String label)
}
```
will produce next events:
- invocation `categoryInterface.action()` -> *category*="categoryinterface", *action*="action"
- invocation `categoryInterface.otherAction("test")` -> *category*="categoryinterface", *action*="otherAction", *label*="test"
2. **_Group Interfaces_**  that produce **_Category Interfaces_**. They have next structure:
```kotlin
interface GroupInterface {
    fun category1(): CategoryInterface1
    fun category2(): CategoryInterface2
}
```

# Category Interfaces
Those types of interfaces are used for producing output events. Here is the summary of annotations that can be used in such interfaces (next will be the list of annotations with scope and brief description):
1. **_For interfaces:_**
 - `@Category` - explicit denotation of category of all events produced by this interface
 - `@Convention` - specific naming convention that will be used for formulating output _categories_ and _actions_ produced by this interface
 - `@HasPrefix`/`@NoPrefix` - denotation that either all methods of this interface will produce an action with some prefix or none of them will produce any prefixes
2. **_For methods:_**
 - `@Action` - explicit denotation of action of event produced by this method
 - `@HasPrefix`/`@NoPrefix` - denotation that either this method will produce action with some prefix or it is forbidden to produce prefix for that method
3. **_For parameters:_**
 - `@Label` - explicit designation how input parameter of the method should be converted to output label

# Group Interfaces
Those types of interfaces are used for producing **_Category Interfaces_**. Here is the summary of annotations that can be used in such interfaces (next will be the list of annotations with scope and brief description):
1. **_For interfaces:_**
 - `@Convention` - specific naming convention that will be used for formulating output _categories_ and _actions_ produced by all **_Category Interfaces_** produced by this **_Group Interface_**
 - `@HasPrefix`/`@NoPrefix` - denotation that either all methods of all **_Category Interfaces_** produced by this interface will produce an action with some prefix or none of them will produce any prefixes
2. **_For methods:_**
 - `@Category` - explicit denotation of category of all events produced by interface returned from this method
 - `@Convention` - specific naming convention that will be used for formulating output _categories_ and _actions_ produced by **_Category Interface_** returned from this method
 - `@HasPrefix`/`@NoPrefix` - denotation that either all methods of **_Category Interface_**, returned from this method, will produce an action with some prefix or none of them will produce any prefixes

**Note:** To be more clear _all annotations from **Group Interface** method will work same as annotation for **Category Interface**_. So the choice where to place, example, `@HasPrefix` annotation: to **_category interface_** or to method of **_group interface_** that will return this **_category interface_** - will depends on the design and architecture of project. 

# From (v1.1)
Added supporting of properties. Now, if you have a Group interface like:
```kotlin
interface GroupInterface {
    fun category1(): CategoryInterface1
    fun category2(): CategoryInterface2
}
```
You can **transform it** to:
```kotlin
interface SampleGroupInterface {
    val category1: CategoryInterface1 
    val category2: CategoryInterface2 
}
```
So the invocation will be look like, _for example_, 
```kotlin
groupInterface.category1.action()
``` 
**instead of** 
```kotlin
groupInterface.category1().action()
```