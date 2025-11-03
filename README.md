# swe-sr-1-1

Welcome to your first short response assignment! If the code that you write is what gets your foot in the door for a job interview, how you communicate is what will get you the job. So, treat these assignments seriously! Write your responses as if you were planning on publishing them in a blog for the world to see (and, if you're confident, actually publish them!).

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```

## Prompt

Imagine you are teaching a brand new programmer a brief lesson about functions and function calls. Your lesson should have the following components:

* A technical definition ("According to MDN, a function is...").
* An explanation of the concept with an analogy ("You can think of a function a ...")
* An example of the syntax for an arrow function using a JavaScript code block (triple backticks)
* An explanation of the syntax using the terms **arrow function**, **parameter**, **code block**, **return statement**, and **call/invoke**.

Below, we've provided an outline for your response but feel free to modify it as you see fit.

### Response
"Functions are one of the fundamental building blocks in JavaScript. A function in JavaScript is similar to a procedure—a set of statements that performs a task or calculates a value, but for a procedure to qualify as a function, it should take some input and return an output where there is some obvious relationship between the input and the output. To use a function, you must define it somewhere in the scope from which you wish to call it."(https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions). This is according to MDN, in a sense it is similar to cooking utensils, in which certain tools were made to do certain tasks, like the masher, it is used to mash potatoes, beans, berries, and so on, or the whisk to mix ingredients, each tool is made to be stored and reusable for the same task with different ingredients.
Check out this example:

```js
// Add your example here
//a regular fuction
function add(a,b){
    return a+b;
}
//arrow fuction
const sub =(a,b)=>{
    return a-b;
}
console.log(add(1,8));//prints 9
console.log(sub(8,7));//prints 1
```
In this example, it does two functions: add and subtract, which add two numbers and the other subtracts two numbers.
The first function add is the default way to declare a function, basically telling JavaScript to save a space and create a reference to said space for the code and be able to call upon it when the name, such as in this case, is add, is called. Then the parameters are declared inside the (), this means this function requires two elements to run the code inside, in this case, it is a and b.

Then once the declaration is done, the code block within will run. In this case, only a return is read, and in that return, the parameters a and b will be added. A return means that the code block has ended and will give back a value in this function; it will be whatever a and b are assigned later on.

The arrow function is a way to shorthand a function declaration. Instead of declaring the function with the function keyword, we use const because we never really want to change what that code block will do. We will always want it to be a block of code that is reusable, the same way, much like a potato masher, we wouldn't want to make it into a whisk if we already have one. After we add the name of the function and use the equal sign, we declare the parameters that require elements to run the code block, and finally execute a-b and give the result back when called.

Finally, the two consoles. Logs at the end will call upon the functions and print out the value the functions have returned.