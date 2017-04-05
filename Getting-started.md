# Have you ever had the need to copy an object? 

If you had, you should know that the only support from the .NET framework is provided by the **MemberwiseClone** method. 
**MemberwiseClone** performs a bit-by-bit copy for value types, but **only copies the reference of reference types**.

This kind of copy is known has '**Shallow copy**' and it means that **every reference field of the object being cloned will share the same reference of the cloned object**. As a result, subsequent manipulations of the instances will affect both instances.

# So, how do i get a real copy of an object?

If you need a real copy of your object you need a '**Deep copy**'.
To get a deep copy of an object you have **two alternatives**:

1. You can get a deep copy of an object via **serialization/deserialization**.
   This technique performs bad and involves significant unnecessary overhead.
2  You can use a **UltraMapper**.

UltraMapper solves the problem of deep copying an instance of an object.
If there's only one type involved, we can talk about a Cloner.

But what if you want to transform your instance of type T into an instance of type V?
UltraMapper is capable of mapping between different types.




