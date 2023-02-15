Welcome to the journal-patrickmoc wiki!

# JavaScript
## Syntax and Semantics
## Supported Paradigms
JavaScript originates as a scripting language primarily used for manipulating html on webpages. Because of this JavaScript was primarily a procedural scripting language with object oriented elements such as classes and inheritance available but not required. 

JavaScript is not a strongly typed language like Java meaning that variable types do not need to be explicitly stated. This allows for more concise and simple code. As a result of this design, unhandled type mismatches will result in runtime errors. Type sensitive operations need to be checked manually or inferred through compiling from TypeScript.

These paradigm choices make JavaScript an extremely versatile language that sees use in many different places from simple scripting tools to game UI systems.
## Data Structures and Libraries
### Overview
JavaScript coursework was done using the Node.js runtime. This features a library of modules for important functions as well as external modules managed through the Node Package Manager (npm). Some modules worked with in this course included axios (api requests), fs (file-system), readline (user input), html-entities (uri escaping). User created modules are also possible using `exports` and `require()` syntax 
### Axios
Axios is an external module described as a "promise based HTTP client for the browser and node.js". It is used for sending asynchronous HTTP requests through JavaScript to send and receive data across the internet. In this class it was used to send POST requests to the google translate API to detect the language of a string as well as providing translations. Requests are configured by providing an `options` object to an `axios.request()` function. This returns a promise which can then be awaited to asynchronously run the HTTP request. The response is returned as a JavaScript object. Error handling can be implemented as a callback defined within the promise or as a try/catch block surrounding the request.
### FS
FS is a built in module which provides a large array of asynchronous and synchronous file-system functions. In this course this module was used for reading text files. `readFileSync()` accepted a file name and encoding and returned a string to be processed further using string functions such as `.split()` and `.replace()`
### Readline
Readline is a built in module that allows node applications to take control of user input within the command line asynchronously. The `question` function prints a provided prompt to the console and and awaits user input. What is done with the user input is defined as a callback function given to the `question` function. Because the values taken from the prompt need to be used outside of the callback function, the `question` function needed to be wrapped in a promise and awaited. This ensures that the return value is defined properly for the proceeding code.
### HTML Entities
This is an external node module which was only used as a quick way to fix html encoded characters returned in axios requests. For instance, google translate returned `&#39;` in the place of the character `'` which would print incorrectly when logged to the console. This could be fixed by a convoluted `string.replace` setup but it is cleaner to use this library's `decode` function which is made specifically for handling these encoded characters.

## Under the Hood
JavaScript is an interpreted language meaning that there is no compilation, it is read line by line and executed by the interpreter. This can be useful for web development as the scripts can be distributed to browsers as a readable js file rather than a compiled binary file. While interpreting adds some overhead to running the code it makes debugging and programming easier.