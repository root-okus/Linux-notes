# Class and Constructor

## Class
A **Class** is a **blueprint** for creating objects.

It defines:

- **What data** an object can store (**fields**)
- **What actions** an object can perform (**methods**)

A class itself does **not** represent an actual object in memory. It is merely a description of how objects should be structured.

## Constructor
A **Constructor** is a special method used to **create and initialize** objects.

It:

- Runs **automatically** when an object is created with `new`
- Sets up the object's initial state
- Usually receives arguments that become the object's starting values

Think of it as the **manufacturing process** that turns the blueprint into a real object.

---

## Example

```java
public class IntList {
    // Fields (the data each IntList object stores)
    public int first;
    public IntList rest;

    // Constructor
    public IntList(int f, IntList r) {
        first = f;
        rest = r;
    }
}
```

### Breaking it Down

#### 1. Class Definition (Blueprint)

```java
public class IntList
```

This line defines the blueprint named `IntList`.

Every `IntList` object will contain:

```java
public int first;
public IntList rest;
```

- `first` → stores an integer value
- `rest` → points to another `IntList` object

---

#### 2. Constructor (Manufacturing Process)

```java
public IntList(int f, IntList r) {
    first = f;
    rest = r;
}
```

When you write:

```java
IntList list = new IntList(5, null);
```

Java performs the following steps:

1. Allocates memory for a new `IntList` object.
2. Calls the constructor.
3. Assigns:

   ```java
   first = 5;
   rest = null;
   ```
4. Returns a reference to the newly created object and stores it in `list`.

---

## Visual Representation

### Blueprint (Class)

```
IntList
├── int first
└── IntList rest
```

### Real Object Created by `new IntList(5, null)`

```
list
  │
  ▼
┌───────────┐
│ first = 5 │
│ rest  = ∅ │
└───────────┘
```

---

## Mental Model

| Concept     | Analogy                                | Exists in Memory?   |
| ----------- | -------------------------------------- | ------------------- |
| Class       | House blueprint                        | ❌ No                |
| Constructor | Building process                       | ⚠️ Runs temporarily |
| Object      | Actual house                           | ✅ Yes               |
| `new`       | Hiring builders to construct the house | ✅ Creates memory    |
