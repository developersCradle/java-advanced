# Chapter 04 - JVM Memory, Garbage Collection, and Bytecode Instructions. ✅

JVM Memory, Garbage Collection, and Bytecode Instructions.

# What I learned.

# Introduction to Runtime Data Areas of JVM. ✅

<div 
align="center">
    <img 
    src="Runtime_Data_Areas_Intro.PNG"  
    alt="Java JVM." 
    width="500"
    />
</div>

1. Memory areas for the **JVM**. One needs to know, this to **performance tuning**!

<div
align="center">
    <img 
    src="Process_Virtaul_Address_Address_Space.PNG"  
    alt="Java JVM." 
    width="600"
    />
</div>

1. Native memory!
    - This will have **User Space**!
    - This will have **Kernel Space**!

<div 
align="center">
    <img 
    src="JVM_Architecture.PNG"  
    alt="Java JVM." 
    width="600"
    />
</div>

1. **JVM memory** is **user space** for JVM! 
2. These are runtime areas of JVM!

> [!NOTE]
> 📝 **JVM** relies heavily on the calling **native methods**. 📝 

<div 
align="center">
    <img 
    src="JVM_User_Spaces.PNG"  
    alt="Java JVM." 
    width="600"
    />
</div>

1. Native heap = User space - Java Heap. Java splits **Native Heap** into **multiple smaller areas**!
2. **Java Heap** stores Java objects.   
    - Setting **good Java Heap** size is **important** for optimization!
3. **Method Area** contains, method data for the class and also the method byte code!
    - Example, if there is **Java multithreading**, they would point into same **Method Area**!
4. **Every Thread** has their own data, the **Stack** would hold those data!
5. **PC** is **p**rogram **c**ounter, it points into next instruction line!

# Method Area & Heap. ✅

<div 
align="center">
    <img 
    src="Method_Area_And_Heap_Intro.PNG"  
    alt="Java JVM." 
    width="600"
    />
</div>

1. Let's look how **method area** and **heap** is connected!
    - How these are connected!
<div 
align="center">
    <img 
    src="Method_And_Heap_Memory.PNG"
    alt="Java JVM." 
    width="600"
    />
</div>

1. **Heap** is all about **Objects**! **Java object** are stored in the **heap**!
    - All that `new` operator!
        - Those **object size** depends on instance variables, object headers, references, and JVM alignment.
2. **Method Area** is all about **classes**!
    - Stores **class-level** `information` and `metadata`.
        - Class name and parent class information.
        - Field (instance and static variable) information.
        - Method metadata and bytecode.
        - Runtime constant pool.
        - Static variables (depending on JVM implementation).

<div 
align="center">
    <img 
    src="Mehod_Area_And_Heap.gif"
    alt="Java JVM." 
    width="600"
    />
</div>

1. We want to **create instance** of the **class** → **loader check** if the **class is** on the **heap**!
    - If It's not, it will create **Class object** on **the heap** and **class data** on the **method area**!
        - **Class object**: For each loaded class, a single `java.lang.Class` instance is created in the **heap**, which is used, among other things, in reflection. The red arrow illustrates the connection between this Class object in the heap and the class data in the method area.
2. **JVM** will create **new instance** of **object** is created in **heap**!
3. New object of **same** class is created, in this case only object is **created**!
    - **Class Loader** knows of the **Class Object** and **Class Data**, so it does not create these **once again**!
4. There will be more stuff created in **head** and **method area** over time!
    - There will be also **relationships**, like two-way arrow!

<div 
align="center">
    <img 
    src="Method_Area.PNG"
    alt="Java JVM." 
    width="600"
    />
</div>

1. Method area stores:
    - **Meta Info**, which means information about a class, rather than the actual objects created from that class.
        - Such as:
            - Class name.
            - Fields and their types.
            - Methods and their signatures.
            - Parent class.
            - Method bytecode.
2. Method area stores:
    - **Reference to Class object**.
        - **Class Data** includes reference back to the **Class Object**!
            <div 
            align="center">
                <img 
                    src="Bi_Directional.PNG"
                    alt="Java JVM." 
                    width="300"
                />
            </div>
3. Method area stores:
    - **Field Info**
        - Field Metadata stores field name, type, access flags, modifiers and attributes. Actual instance field values are stored in **Heap objects**.
4. todo

# Method Table ~ Achieving Dynamic Method Dispatching. ✅

# Garbage Collection: Introduction. ✅

<div 
align="center">
    <img 
    src="Chapter_Garbage_Collection.PNG"  
    alt="Java JVM." 
    width="500"
    />
</div>

1. Did you know **heap memory**, is holding `Objects`? These are controlled by garbage collection!

<div
align="center">
    <img 
    src="Explicit_Memory_Usage.PNG"
    alt="Java JVM." 
    width="500"
    />
</div>


Explicit Memory Management

    The core action is to explicitly allocate & free memory.

Two Divergent Paths:

    Efficient applications: This is the result of successful management.

    Program crash: This is the result of management failure.

# JVM's Garbage Collection Algorithms. ✅

# GC: Generational Collections. ✅

# Demo: Tuning JVM Heap & Analyzing GC Cycles. ✅

# Item 06: Eliminate Obsolete Object References. ✅

# Stack. ✅

# Stack Frame. ✅

# Instruction Set: invokespecial & invokevirtual + Demo. ✅

# Quiz 02: Chapter Quiz. ✅

# Important Q&A Discussions! ✅ 