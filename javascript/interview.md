## 1. Data types in JavaScript

JavaScript has **primitive** & **composite** data types.

### Primitive data types

 - **Number**: Represent numeric value, including _integer_ & _float_
 - **Null**: Represent empty state of any value
 - **Undefined**: Represent where value is not assigned yet. Could be a value of object, or data from other origin
 - **String**: Represent sequence of characters
 - **Boolean**: Logical value of **true** & **false**
 - **BigInt**: Used to represent a really big number which is larger than `Number`
 - **Symbol**: Represent unique identifier keys in objects, or in classes for private properties
    
    ```js
    // create a symbol
    const mySymbol = Symbol()
    console.log(typeof mySymbol)
    ```

### Composite data types

 - **Objects**: Represents a set of key-value pairs, used for complex data structure.
 - **Function**: A function is block of code that performs a specific task based on code that's been written.


### Notable characteristics

 - **Dynamically-typed** ( _data type can be changed at execution time_ )
 - **Data type coercion** ( _happens when operations involving different data **types**_ )
 - **Implicit type conversions**

 ## 2. What is the difference between _null_ and _undefined_?

 **undefined**: When a variable is declared but never assigned value to it.
 **null**: Defining the value as `null/absent`