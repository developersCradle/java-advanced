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

- We will have the following data class `Used.java`:
    ````Java
        package Coding_Exercise;

        public class User {
            private int id;
            private String name;
            private String email;
            private String gender;
            private String userType;
            User() {
            }
            User (int id, String name, String email, String gender, String userType) {
                this.id = id;
                this.name = name;
                this.email = email;
                this.gender = gender;
                this.userType = userType;
            }
            public boolean saveWebLink(String url, String title) {
            System.out.println("\nSaving new WebLink ...");
            System.out.println("WebLink URL: " + url);
            System.out.println("Title: " + title);
            return true;
            }
            public void postBookmarkReview(int bookmarkId, String bookmarkType, String review) {
                System.out.println("\nPosting a bookmark review ...");
                System.out.println("bookmarkId: " + bookmarkId);
                System.out.println("bookmarkType: " + bookmarkType);
                System.out.println("review: " + review);
                System.out.println("Approved?: NO");
            }
        }
    ````

- Lest go with the **three ways** to access the **class object**:
    - **First** is using the `objectRef.getClass()`!
        ```Java
            // Using objectRef.getClass().
            String[] strArray = {"a", "b", "c"};
            System.out.println("\nstrArray.getClass().getName(): " + strArray.getClass().getName());
        ```
    - **Second** is using the `Class.forName(...)`!
        - With the fully **qualified name**!
            - Also, there is printing any **meta information**!
                ```Java
                // Using for Class.forName.
                Class clazz = null;
                try {
                    clazz = Class.forName("com.semanticsquare.jvm.User");		    
                } catch(ClassNotFoundException e) {
                    System.out.println("\nCan't find class ...");		
                }		
                System.out.println("\nclazz.getName(): " + clazz.getName());
                System.out.println("clazz.isInterface(): " + clazz.isInterface());
                System.out.println("clazz.getInterfaces(): " + clazz.getInterfaces().length);
                System.out.println("clazz.getSuperclass().getName(): " + clazz.getSuperclass().getName());
                ```
        - There is check about the **Exception is thrown** as `Class.forName(...)` cannot be **used on primitives**!
            - As reminder, `.forName(...)` does **not work** with the **primitives**:
            <div 
            align="center">
                <img 
                src="Does_Not_Work_With_Primitives.PNG"
                alt="Java JVM course!" 
                width="300"
                />
            </div>
            
            - Example to test this case:
                ```Java
                // Exception is thrown as Class.forName cannot be used on primitives.
                try {
                    System.out.println("\nClass.forName(\"boolean\").getName(): " + Class.forName("boolean").getName());
                } catch(ClassNotFoundException e) {
                    System.out.println("\nClassNotFoundException due to Class.forName(\"boolean\").getName()");		
                }			
                ```
            - The logs for such: `ClassNotFoundException due to Class.forName("boolean").getName()`!
    - **Third** is using the `.class`!
        ```Java 
        // Using .class
        System.out.println("\nint.class.getName(): " + int.class.getName());
        ```
        - The logs for such: `int.class.getName(): int`!

<div 
align="center">
    <img 
    src="Checking_The_Reflection_For_Discoring_Information.gif"
    alt="Java JVM course!" 
    width="600"
    />
</div>

> [!NOTE]
> 📝 **Java Reflection** 📝 allows you to operate in runtime without knowing the **exact class** structure at compile time, following operations:
>   - Inspect classes.
>   - Constructors.
>   - Methods.
>   - Fields, and even invoke methods dynamically. 

- Let's explore the **Java Reflection API** in Java.
    - We are getting instance using **clazz**!
        - `object = clazz.newInstance(); // MUST HAVE DEFAULT CONSTRUCTOR`.
    - Let's get all method from **java.lang.reflect**:
        ```Java
        	for (Method m : clazz.getDeclaredMethods()) {
		        System.out.println("Method name: " + m.getName());
		    if (m.getReturnType() == void.class) {
		    	System.out.println("Method's return type is void!!! ");
		    }
		}
        ```
        - We are checking for function for return class of **void** → `void.class`!
    - Let's get all constructors from **java.lang.reflect**:
        ````Java
            for (Constructor c : clazz.getDeclaredConstructors()) {
                System.out.println("Constructor: " + c.getName() + ", # parameters: " + c.getParameterTypes().length);
            }
        ````
    - Find a one **constructor** and **invoke it** and execute it dynamically using **Java Reflection**:
        ```Java
            // Fetch constructor & invoke it.
            @SuppressWarnings("unchecked")
            Constructor<User> userConstructor = clazz.getDeclaredConstructor(int.class, String.class, String.class, String.class, String.class);
            @SuppressWarnings("unchecked")
            User user = userConstructor.newInstance(101, "john", "john@semanticsquare.com", "male", "user");
        ```
    - Find a one **method** and **execute it** dynamically using **Java Reflection**:
        - We are querying `saveWebLink` method!
        ```Java
            // Fetch method & invoke it.
            @SuppressWarnings("unchecked")
            Method m = clazz.getDeclaredMethod("saveWebLink", String.class, String.class);
            Object result = m.invoke(user, "http://www.google.com", "Google");
            System.out.println("Result of invoking saveWebLink: " + ((Boolean)result).booleanValue());
        ```

<div 
align="center">
    <img 
    src="Checking_The_Reflection.gif"
    alt="Java JVM course!" 
    width="600"
    />
</div>

1. There are **two methods**.
2. There **two methods** class! 

- We are getting:
    ````Java
            // Using .class
            System.out.println("\nint.class.getName(): " + int.class.getName());
    ````

<details>
<summary 
id="Coding_Exercise_01_Simulate_Basic_Unit_Testing_Framework"
open="true"> 
<b>Demo: Reflection code!</b> </summary>

# ReflectionDemo.java

```Java
package Coding_Exercise;

import java.lang.reflect.Constructor;
import java.lang.reflect.InvocationTargetException;
import java.lang.reflect.Method;

public class ReflectionDemo {
	// Class object access demonstration + meta-information access
	public static void demoClassObjectAccess() {
	    System.out.println("\nIn demoClassObjectAccess ...");
	    
	    // Using objectRef.getClass()
	 	String[] strArray = {"a", "b", "c"};
	 	System.out.println("\nstrArray.getClass().getName(): " + strArray.getClass().getName());
	    
	    // Using for Class.forName
	    Class clazz = null;
	    try {
		    clazz = Class.forName("com.semanticsquare.jvm.User");		    
		} catch(ClassNotFoundException e) {
            System.out.println("\nCan't find class ...");		
		}		
		System.out.println("\nclazz.getName(): " + clazz.getName());
		System.out.println("clazz.isInterface(): " + clazz.isInterface());
		System.out.println("clazz.getInterfaces(): " + clazz.getInterfaces().length);
		System.out.println("clazz.getSuperclass().getName(): " + clazz.getSuperclass().getName());
				
		// Exception is thrown as Class.forName cannot be used on primitives
		try {
		    System.out.println("\nClass.forName(\"boolean\").getName(): " + Class.forName("boolean").getName());
		} catch(ClassNotFoundException e) {
            System.out.println("\nClassNotFoundException due to Class.forName(\"boolean\").getName()");		
		}			
		
		// Using .class
		System.out.println("\nint.class.getName(): " + int.class.getName());
	}
	
	// Demonstrates instance creation & method invocation
	public static void demoCoreReflection(Class clazz) throws InstantiationException, 
	        IllegalAccessException, NoSuchMethodException, InvocationTargetException{
	    System.out.println("\nIn demoCoreReflection ...");
	    
	    Object object = null;
		try {
		    object = clazz.newInstance(); // MUST HAVE DEFAULT CONSTRUCTOR		    
		} catch(InstantiationException e) {	
            System.out.println("Can't instantiate ...");		
		} catch (IllegalAccessException e) {	
            System.out.println("Can't access ...");		
		}		
		System.out.println("object.getClass(): " + object.getClass().getName());
	    
		for (Method m : clazz.getDeclaredMethods()) {
		    System.out.println("Method name: " + m.getName());
		    if (m.getReturnType() == void.class) {
		    	System.out.println("Method's return type is void!!! ");
		    }
		}
		for (Constructor c : clazz.getDeclaredConstructors()) {
		    System.out.println("Constructor: " + c.getName() + ", # parameters: " + c.getParameterTypes().length);
		}
		
		// Fetch constructor & invoke it
		@SuppressWarnings("unchecked")
		Constructor<User> userConstructor = clazz.getDeclaredConstructor(int.class, String.class, String.class, String.class, String.class);
		@SuppressWarnings("unchecked")
		User user = userConstructor.newInstance(101, "john", "john@semanticsquare.com", "male", "user");
		
		// Fetch method & invoke it
	    @SuppressWarnings("unchecked")
		Method m = clazz.getDeclaredMethod("saveWebLink", String.class, String.class);
		Object result = m.invoke(user, "http://www.google.com", "Google");
		System.out.println("Result of invoking saveWebLink: " + ((Boolean)result).booleanValue());
	}
	
	public static void main(String[] args) throws Exception {
    	demoClassObjectAccess();		
		demoCoreReflection(Class.forName("com.semanticsquare.jvm.User"));
	}
}
```

# User.java

```Java

```
</details>

# Coding Exercise 01: Simulate a Basic Unit Testing Framework ~ Putting reflection into action! ✅

<details>
<summary 
id="Coding_Exercise_01_Simulate_Basic_Unit_Testing_Framework_Reflection"
open="true"> 
<b>Coding Exercise 01 Simulate Basic Unit Testing Framework Reflection!</b> </summary>

<div align="center">
    <img 
    src="JVM_Exercise_Coding_Exercise_01.PNG"  
    alt="JVM exercise coding exercise 01 description!" 
    width="600"
    />
</div>

- **Question 1:** implement a very simple version of JUnit using Java Reflection.
    - **Answer:** Below:
    ```Java

    ```

</details>



