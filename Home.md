**Welcome to the InterviewQuestion**

1. What is Call, Apply and bind ? 

    Call - It Invokes the function and helps to replace the `this` with whatever value you want. allows you to pass in arguments one by one.

    `func.call(thisObj, args1, args2, ...)`

    Where,

    **func** is a function that needs to be invoked with a different this object

    **thisObj** is an object or a value that needs to be replaced with the `this` keyword present inside the function `func`

    **args1, args2** are arguments that are passed to the invoking function with the changed this object.

    Apply - It is similar to Call,it allows you to pass in arguments as an array
    `func.apply(thisObj, argumentsArray);`
where, 

    **func** the function which need to be invoke

    **thisObj** Object need to replace

   **argumentsArray** will be an array

    Bind - It returns new function,allowing you to pass any number of arguments
   `func.bind(thisObj, arg1, arg2, ..., argN);`