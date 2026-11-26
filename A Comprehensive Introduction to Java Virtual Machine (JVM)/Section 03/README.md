# Chapter 03 - Reflection. ✅

Reflection.

# What I learned. ✅

# Introduction to Reflection. ✅

<div 
align="center">
    <img 
    src="Reflection_Intro.PNG"  
    alt="Java JVM course!" 
    width="500"
    />
</div>

1. We will be looking for the reflection!

<div 
align="center">
    <img 
    src="Reflection_Points.PNG"  
    alt="Java JVM course!" 
    width="500"
    />
</div>

1. We can the access the **meta information** in the **compile time**!
    - **Fields** and **methods** of the class!
2. We can get hold of the class on runtime and do magic to it!
    - Example: We can call their methods or instantiate the classes!

<div 
align="center">
    <img 
    src="Uses_Of_The_Reflection.PNG"  
    alt="Java JVM course!" 
    width="500"
    />
</div>

1. The **reflection** is used by the **Eclipse IDE**, when one is typing, there will be the **Intelli sense**!
    <div 
    align="center">
        <img 
        src="Intelli_Sense_Working.PNG"  
        alt="Java JVM course!" 
        width="400"
        />
    </div>
    1. This feature is provided by the <b>reflection</b>!
2. The **reflection** is used for the processing of the **annotations**!
    - **Annotations** are just **metadata** added to source code!
3. We can create the **Dynamic Proxy** via **reflection**!
    - This allows you to wrap an **existing object** (like a Student service) inside a dynamic proxy.
        - This could be used for measuring execution time of the `updateProfile`!

<div 
align="center">
    <img 
    src="Class_Diagram.PNG"  
    alt="Java JVM course!" 
    width="500"
    />
</div>

1. **Reflection works** through **Class objects** to discover information about classes while the program is running.

- ToDO check why class is connect to reflection

# Accessing Class Object. ✅

<div 
align="center">
    <img 
    src="Class_Diagram.PNG"  
    alt="Java JVM course!" 
    width="500"
    />
</div>

1. How we can **access Class Object**!

<div 
align="center">
    <img 
    src="Accessing_Class_Object_Three_Ways.PNG"
    alt="Java JVM course!" 
    width="500"
    />
</div>

1. `Class<?> c = student.getClass();`.
2. `Class<?> c = Class.forName("Student");`.
3. `Class<?> c = Class.forName("com.example.Student");`.

| Approach | Needs an object? | Uses a String? |
|---|---|---|
| `getClass()` | Yes | No |
| `Class.forName()` | No | Yes |
| `Student.class` | No | No |

- Let's look for **first** method:

<div 
align="center">
    <img 
    src="Using_Object_Reference.PNG"
    alt="Java JVM course!" 
    width="500"
    />
</div>

1. `getObject()` is executed on the **String literal!** This will return **String** class!
2. `getClass()` returns the actual runtime class of an object, not the type of the reference variable!
3. The `zz` the naming convention is for class file!

- Let's look for **second** method:

<div 
align="center">
    <img 
    src="Using_Class.PNG"
    alt="Java JVM course!" 
    width="500"
    />
</div>

1. Must use **fully-qualified** class name!
2. `[` is marking o**ne-dimensional**! `[[` is marking **two-dimensional**!
3. **One-dimensional** array of **String**!
4. **Two-dimensional** array of **String**!

- Third approach:

<div 
align="center">
    <img 
    src="Using_Class_Literals.PNG"
    alt="Java JVM course!" 
    width="500"
    />
</div>

1. This **works** for the **primitives**!

<div 
align="center">
    <img 
    src="The_Different_Approaches.PNG"
    alt="Java JVM course!" 
    width="500"
    />
</div>

1. **Compiler-time Check**, if there will be exception if it exists **or not**!
2. **Initialization**, means **loaded** and **initializes** for the first time. Initialization means preparing a class for use by executing its static initialization code and assigning initial values to its static variables.
    - For classes this done as soon as `forName()` is called!
    - For literals, it's done lazily!
3. **Primitives**, we are not getting for **Class Object**. For the **Class Literals** this is working!

<div 
align="center">
    <img 
    src="Type_Field_And_Void.PNG"
    alt="Java JVM course!" 
    width="500"
    />
</div>

1. For primitives, there is **TYPE** `Boolean.TYPE`! 
2. `Void.TYPE` class will return `void.calss`!
3. `.class` is preferred!

> [!TIP]
> 💡 This exists primarily for historical reasons (older versions of Java didn't support `.class` literals for primitive types) and for consistency when using older reflection APIs. 💡

- Link to the [notes](https://github.com/developersCradle/java-advanced/blob/main/A%20Comprehensive%20Introduction%20to%20Java%20Virtual%20Machine%20(JVM)/Section%2003/12_6_supplementary_notes.pdf), notes for those:
    - Array Element Type Notations.
        - The document lists the single-character codes used for each data type:
            - boolean: Z
            - byte: B
            - char: C
            - class or interface: Lclassname; (e.g., Ljava.lang.String;)
            - double: D
            - float: F
            - int: I
            - long: J
            - short: S
    - Example we can load the class types `Class.forName("[D");`!
        ````Java
                    // 1. Array of primitive double ([D)
                    Class<?> doubleArrClass = Class.forName("[D");
                    System.out.println("Type: " + doubleArrClass.getName()); 
                    // Output: [D

                    // 2. Array of primitive int ([I)
                    Class<?> intArrClass = Class.forName("[I");
                    System.out.println("Type: " + intArrClass.getName()); 
                    // Output: [I

                    // 3. Array of primitive boolean ([Z)
                    Class<?> booleanArrClass = Class.forName("[Z");
                    System.out.println("Type: " + booleanArrClass.getName()); 
                    // Output: [Z

                    // 4. Array of a reference type/class ([Lclassname;)
                    Class<?> stringArrClass = Class.forName("[Ljava.lang.String;");
                    System.out.println("Type: " + stringArrClass.getName()); 
                    // Output: [Ljava.lang.String;

                    // 5. Multi-dimensional array (e.g., int[][])
                    Class<?> multiIntArrClass = Class.forName("[[I");
                    System.out.println("Type: " + multiIntArrClass.getName()); 
                    // Output: [[I
        ````

# Demo: Reflection. ✅

# Coding Exercise 01: Simulate a Basic Unit Testing Framework ~ Putting reflection into action! ✅

<details>
<summary 
id="Coding_Exercise_01_Simulate_Basic_Unit_Testing_Framework"
open="true"> 
<b>Coding Exercise 01 Simulate Basic Unit Testing Framework! My Answer!</b> </summary>

<div align="center">
    <img 
    src="Multithreaded_Exercise_Coding_Exercise_02.PNG"  
    alt="Java threads." 
    width="600"
    />
</div>
 
```Java


```

- **Question 1:** Please implement the `ComplexCalculation`.
    - **Answer:** Below:

````Java

````
</details>