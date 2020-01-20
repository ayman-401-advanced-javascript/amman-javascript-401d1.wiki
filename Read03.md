#  Hoisting
Hoisting is a concept in JavaScript, not a feature. In other scripting or server side languages, variables or functions must be declared before using it ,in JavaScript, variable and function names can be used before declaring it. The JavaScript compiler moves all the declarations of variables and functions at the top so that there will not be any error. This is called hoisting.

# Javascript Runtime
Chrome's javascript runtime is Google's V8 engine which was developed by Google to be used with Google Chrome and also can be used with Node.js

# Call Stack
avaScript engine uses a call stack to manage execution contexts, if a function calls another function, the JavaScript engine creates a new Function Execution Context for the function that is being called and pushes it on top of the call stack.

# The Callback Queue

A queue callback is a flow option presented to a caller waiting in a queue. After waiting a specified length of time, the caller can choose to receive a callback from an agent when their request reaches the top of the queue instead of waiting on the phone. The feature and associated media prompts are configured through the flow object parameter settings.

# The Event Loop
The event loop is in charge of dequeueing callbacks from the V8 callback queue and pushing them on to the call stack. It has one rule for doing this. It will only push a callback on to the call stack if it is empty.

# Javascript Callback Pattern
A callback function is a function passed into another function as an argument, which is then invoked inside the outer function to complete some kind of routine or action and in Node.js this is make it easier for us.

# Defining an Error First Callback
for the first callback:
“error first” callbacks have the function signature (err, result) => {}
the value will be null or undefined if there is no error.

# Javascript Promise Pattern (promises)
A Promise is an object representing the eventual completion or failure of an asynchronous operation. Since most people are consumers of already-created promises, this guide will explain consumption of returned promises before explaining how to create them.

# File System I/O
The fs module provides a lot of very useful functionality to access and interact with the file system , the fs module has the ability to Create, Read, Update, and Delete files using many different methods. 

# Buffer
Buffer is a global constructor in NodeJs and we must know that buffer is an array of bytes and also The data in buffers can be decoded as integers, floating point numbers, and strings.

# Asynchronous Testing
It's common in JavaScript for code to run asynchronously. When you have code that runs asynchronously, Jest needs to know when the code it is testing has completed,  When testing a promise, the done() callback is unnecessary. Rather, you can simply return the promise with your expect() clause in the .then() or .catch() blocks and jest will handle it for you.

# Mock Testing
we can called the test monk when testing outside functionality as a database .
