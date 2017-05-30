## Chapter 2 - Creating and Destroying Objects
### 1. Consider static factory methods instead of constructors
**Static Factory Method** is not *Factory Method Design Pattern*. Example: `Boolean.valueOf()`. Advantages:
* **they have names, describe purpose of object**. Example: `BigInteger.probablePrime()` (added since Java 1.4).
* **they are not required to create a new object each time they’re invoked**. This allows immutable classes to use preconstructed instances, or to cache instances as they’re constructed, and dispense them repeatedly to avoid creating
unnecessary duplicate objects.
* **they can return an object of any subtype of their return type**. An API can return objects without making their classes public. Hiding implementation classes in this fashion leads to a very compact API. Example: `Collections.unmodifiableList()`.
* **they reduce the verbosity of creating parameterized type instances**. 

Disadvantages:
* **classes without public or protected constructors cannot be subclassed**.
* **they are not readily distinguishable from other static methods**. Some common names can use: `valueOf`, `of`, `getInstance`, `newInstance`, `getType`, `newType`.

### 2. Consider a builder when faced with many constructor parameters

### 3. Enforce the singleton property with a private constructor or an enum type
***Making a class a singleton can make it difficult to test its clients, as it’s impossible to substitute a mock implementation for a singleton unless it implements an interface that serves as its type.***

```Java
// Enum singleton - the preferred approach
public enum Elvis {
    INSTANCE;
    public void leaveTheBuilding() { ... }
}
```

### 4. Enforce non-instantiability with a private constructor
a class can be made noninstantiable by including a private constructor (e.g. utility class):
```Java
// Noninstantiable utility class
public class UtilityClass {
    // Suppress default constructor for noninstantiability
    private UtilityClass() {
        throw new AssertionError();
    }
    ... // Remainder omitted
}
```
