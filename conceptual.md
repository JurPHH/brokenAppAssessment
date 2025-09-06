### Conceptual Exercise

Answer the following questions below:

- What are some ways of managing asynchronous code in JavaScript?

1. Callbacks
Callbacks are functions passed as arguments to other functions, to be executed later. They are one of the original ways to handle asynchronous operations.

2. Promises
A Promise is an object representing the eventual completion or failure of an asynchronous operation. 

3. Async/Await
Async/await is a modern syntax built on top of Promises. The async keyword is used to declare an asynchronous function, and await is used inside it to pause execution until a Promise is resolved. This makes asynchronous code look and behave more like synchronous code, which can be much easier to read and write.

- What is a Promise?

A promise is a one time guarantee of future value. This means that a promise will either be rejected 
or resolved with a value and that is guaranteed to happen in the future at some point.

- What are the differences between an async function and a regular function?

An async function will always return a promise whereas a regular function will not. An async function 
supports the use of await and a regular function does not. An async function will run asynchronously whereas a regular function will run synchronously.


- What is the difference between Node.js and Express.js?

Node.js is a technology that allows for JS to be run in a server-side environment. Express.js is a framework for building web applications using Node.js

- What is the error-first callback pattern?

A pattern where Node callbacks will have the error as the first parameter. This is common with older modules that do not support promises or async/await

- What is middleware?

Middleware are functions that run in the middle of a request response cycle. We can use middleware to intercept the request in order to modify it so that routes can use the updated response and take advantage 
of it.

- What does the `next` function do?

The next function will allow the next piece of middleware in succession to run.

- What does `RETURNING` do in SQL? When would you use it?

The RETURNING clause in SQL is used with data manipulation language (DML) statements like INSERT, UPDATE, and DELETE to get data from the affected rows. It allows you to retrieve values in a single query, eliminating the need for a separate SELECT statement after the modification.

- What are some issues with the following code? (consider all aspects: performance, structure, naming, etc)

```js
async function getUsers() {
  const elie = await $.getJSON('https://api.github.com/users/elie');
  const joel = await $.getJSON('https://api.github.com/users/joelburton');
  const matt = await $.getJSON('https://api.github.com/users/mmmaaatttttt');

  return [elie, matt, joel];
}
```

The code fetches data sequentially. Each await forces the function to wait for a request to finish before starting the next one. The requests are independent, so they should be run concurrently using Promise.all() to save time. The function name getUsers is misleading; it's getting user information (profiles), not users themselves. The hardcoded variables (elie, joel, matt) make the function inflexible and hard to maintain if you need to add more users. A better approach would be to use an array and map to handle the requests dynamically.
