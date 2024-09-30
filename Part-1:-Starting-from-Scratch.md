## Getting Started
1. Open up your terminal (Git Bash for Windows users) and navigate to your designated code directory.
   For me, it's `~/Code`.
2. Once there, clone this repo by running:
   ```
   git clone https://github.com/NCSU-App-Development-Club/react-native-workshop-1.git
   ```
3. Open the cloned repo in VSCode:
   ```
   code react-native-workshop-1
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

**Next up:** [Part 2](https://github.com/NCSU-App-Development-Club/react-native-workshop-1/wiki/Part-2:-Integrating-Gluestack-UI)




