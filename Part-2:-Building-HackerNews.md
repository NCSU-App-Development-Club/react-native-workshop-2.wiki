## The Fetch API
The Fetch API allows you to fetch data from Web APIs (like the HackerRank API) with a concise syntax:
```js
fetch("https://hacker-news.firebaseio.com/v0/topstories.json?print=pretty")
```
Calling `fetch()` returns a [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) that, according to [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises) represents "_the eventual completion or failure of an asynchronous operation_". There are a couple common ways to handle Promises: **chaining** and **async/await**. You can read more about the differences between those [here](https://www.geeksforgeeks.org/difference-between-promise-and-async-await-in-node-js/). For the sake of this workshop, we will be using async/await syntax.

## The useEffect Hook
useEffect() is a built-in React hook that takes two arguments: a callback function and an array of dependencies. The callback function is executed when any of its dependencies changes. There's more to this (too much to cover in this workshop) that you can read [here](https://react.dev/reference/react/useEffect).
