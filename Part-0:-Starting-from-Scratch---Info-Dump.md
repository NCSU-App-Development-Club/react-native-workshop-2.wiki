## Prerequisites

Before you begin, you will need to install the following software:
- [Visual Studio Code](https://code.visualstudio.com/)
- [Node.js](https://nodejs.org/en)
- [Expo Go](https://expo.dev/go) (a mobile app)

macOS users will additionally need:
- [Homebrew](https://brew.sh/)
- [Watchman](https://formulae.brew.sh/formula/watchman#default)

## Getting Started
1. Open up your terminal (Git Bash for Windows users) and navigate to your designated code directory.
   For me, it's `~/Code`.
2. Once there, clone this repo by running:
   ```
   git clone https://github.com/NCSU-App-Development-Club/react-native-workshop-2.git
   ```
3. Open the cloned repo in VSCode:
   ```
   code react-native-workshop-2
   ```
4. Once VSCode is open, press Ctrl+` to open up a terminal inside of VSCode.
5. Run:
   ```
   npm install
   npm run start
   ```
6. Scan the QR code with your cell phone and it should open up a relatively bare preview app in Expo Go.
<p align="center">
<img src="https://github.com/NCSU-App-Development-Club/react-native-workshop-1/blob/main/wiki-images/Part%201-1.PNG?raw=true" alt="drawing" width="256" style="margin: auto" align="center"/>
</p>

## The HackerNews API
If you're not familiar with HackerNews, take a peek [here](https://news.ycombinator.com/).

Take a second to skim the [docs](https://github.com/HackerNews/API#items) for the HackerNews API to get an idea of what kind of data you can
retrieve from it. For our application, we'll focus on getting the current top 10 stories.

The HackerNews API has an endpoint that returns the IDs of the top 500 stories:
https://hacker-news.firebaseio.com/v0/topstories.json?print=pretty

Each of these IDs can be used in a different endpoint to retrieve more information about that
particular story. For example: https://hacker-news.firebaseio.com/v0/item/8863.json?print=pretty, where `8863`
is the ID.

We'll leverage both of these endpoints to retrieve the data we need about the current top 10 stories
on HackerNews.

## The Fetch API
The Fetch API allows you to fetch data from Web APIs (like the HackerRank API) with a concise syntax:
```js
fetch("https://hacker-news.firebaseio.com/v0/topstories.json?print=pretty")
```
Calling `fetch()` returns a [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) that, according to [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises) represents "_the eventual completion or failure of an asynchronous operation_". There are a couple common ways to handle Promises: **chaining** and **async/await**. You can read more about the differences between those [here](https://www.geeksforgeeks.org/difference-between-promise-and-async-await-in-node-js/). For the sake of this workshop, we will be using async/await syntax.

## The useEffect Hook
useEffect() is a built-in React hook that takes two arguments: a callback function and an array of dependencies. The callback function is executed when any of its dependencies changes. There's more to this (too much to cover in this workshop) that you can read [here](https://react.dev/reference/react/useEffect).


**Next up:** [Part 1](https://github.com/NCSU-App-Development-Club/react-native-workshop-2/wiki/Part-1:-Fetching-Some-Data)




