
Node is an environment, and it has it's own environment APIs in addition to Javascript.
* Filesytem
* CLI
* server
* HTTP modules

Browser is a different environment that has it's own APIs
* Such as the DOM

The DOM is not available in Node, and the fs module is not available in the browser.
We know about JavaScript and the browser environments, so let's look at some of Node's APIs. 
One of the common uses for node is to write command line apps.

##Lab 1
Draw attention to similarities between methods and what they do.
You **must** read the callback signature, because you don't have control over their order.
readdir controls the order that these get called.
In Node, error is always the first argument for **any** asynchronous call.

readdir feeds data into the callback. If there's an error call the callback with error, null. If it's successful, call it with null, and the file.

### Big Picture: 
readdirSync doesn't take a callback. We prefer async, because we write web applications, and synchronous calls could cause a timeout error. Async is fast, efficient and less prone to breaking things.
Synchronous methods are for use by experts. We will always use Async, that take callbacks.

#### CFU
What could cause an error when we're reading a directory? Wrong path.

### Things to emphasize
readFile - repeat formula - fs.readFile(file[, options], callback) is the signature. It takes a file, some options, and a callback.

callback is the **last** argument, not necessarily the second
After we look at the signature, we look at the code example.

#### CFU
What kind of errors can we get from readFile? Typing the file name wrong

### Things to emphasize
Second argument to callback is usually the success argument.  Refer to fs.readFile as 'the method' and the callback passed to it as 'the callback'.

Make it clear that the method is feeding the data into the callback.

For lab, compare 1 to 2, then 1 to 3, then 3 to 4.

## Code Along
Emphasize doing things step by step and checking our work. First, console.log inFile, make sure we have the right thing. Then pass it to the function. Make sure that function is running properly by moving the previous console.log into the function exported in `lib/hey-yall.js`. 
Then create the error handler. Check that the error handler works correctly by passing an invalid file name. Then emphasize that we **now** know that we have valid data, so we can use it.  
### CFUs
As you go through, ask developers (using name cards) what we need to do next.  Ask them **how** they figured out what to do (referencing documentation or the annotate-along). 

