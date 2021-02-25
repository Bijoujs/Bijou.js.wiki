# Documentation on how to contribute to Bijou.js

## Contributing to the docs
- Make sure every function's docs follows the following template:
```js
/**
* Description here
* @memberOf bijou
* @function
* @param {String} str Any parameters
* @example
* //A simple, working example of how to use the code in JS.
* @returns {String} What it returns and the type of thing it returns.
*/
```
- Make sure each example is runnable, documented and easy to understand.

## Adding new functions
- Make sure that it's in the correct category, you can find categories in folding regions:

![image](https://user-images.githubusercontent.com/61319150/109174891-e351b480-774a-11eb-8418-343dc1260345.png)

Unfold the one you are going to add and place it in there:

![image](https://user-images.githubusercontent.com/61319150/109175063-0bd9ae80-774b-11eb-9251-fd1a7208077a.png)
- Use the following template:
```js

/**
* Description here
* @memberOf bijou
* @function
* @param {String} str Any parameters
* @example
* //A simple, working example of how to use the code in JS.
* @returns {String} What it returns and the type of thing it returns.
*/
export let functionNameHere = (argument, another_argument) => {
  //Function code here
};
```
- Then add it to `_temp`:
```js
let _temp = {
   //A whole bunch of functions
   //Scroll down and insert in alphabetically into the list:
   functionNameHere: functionNameHere
}
```

## Pushing to github (even your branch)
- Even if you're pushing to a local branch, a good thing to do is to use the `git.bat` file to commit and push.
- **Definitely** make sure that you do this before your PR is merged if you have a PR.
- The file `git.bat` does these things:
   - Minifies `bijou.js` into `bijou-min.js`
   - Compiles ES6 syntax into ES5
   - Compiles ES6 import and exports to CommonJS and creates `bijou_node.js`, for use in Node.
   - Generates docs with JSDocs from the commments in `Bijou.js`.
   - Beautifies bijou.js with prettier, and fixes problems with eslint.