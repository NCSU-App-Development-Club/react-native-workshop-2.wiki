In this section, you will create an interface that allows users to view and read the top 10 HackerNews articles. To get there, you'll need to build your own component.

## Building and Using the ArticleCard Component
1. Create a new directory called `components` in the root of you project. In this new directory, create a file called `ArticleCard.tsx`. Paste the following code into the new `ArticleCard.tsx` file:
   ```ts
   import { Text } from 'react-native'
   import { useState, useEffect } from 'react'
   import * as WebBrowser from 'expo-web-browser'

   interface ArticleCardProps {
       itemId: number
   }

   interface Item {
       id: number,
       deleted?: boolean,
       type?: string,
       by?: string,
       time?: any,
       text?: string,
       dead?: boolean,
       parent?: number,
       poll?: number,
       kids?: number[],
       url?: string,
       score?: number,
       title?: string,
       parts?: any,
       descendants?: any
   }

   export default function ArticleCard(props: ArticleCardProps) {

     const [articleInfo, setArticleInfo] = useState<Item | any>({});
     const [error, setError] = useState(false);
  
     return (
         <>
         </>
     )
   }
   ```
   If you're curious about the interfaces in this file, feel free to read up on them [here](https://www.typescriptlang.org/docs/handbook/interfaces.html). This file contains, you guessed it, a React component called `ArticleCard` that you are responsible for building on your own. This component can be imported into your `App.tsx` file the same way that GluestackUI components were imported in the previous workshop.

2. Using the URL mentioned in Part 0, implement data fetching and displaying for the relevant HackerNews story.

3. Your component should return a blue `<Text/>` element that opens the URL for its respective story when pressed. To accomplish this, use [Expo Web Browser](https://docs.expo.dev/versions/latest/sdk/webbrowser/).

4. In `App.tsx`, use the `.map()` method to render multiple instances of your nes `ArticleCard` component instead of `Text` components.

5. Lastly, add a header to `App.tsx` that says "Top 10 from HackerNews".

After completing the steps above, you should end up with a page that looks something like this:

<p align="center">
<img src="https://github.com/NCSU-App-Development-Club/react-native-workshop-2/blob/main/wiki-images/RN-2-Part-2-1.PNG?raw=true" alt="drawing" width="256" style="margin: auto" align="center"/>
</p>

Clicking on any of the blue text should open the relevant HackerNews story.

This section is rather difficult - as always, if you need any help, feel free to raise your hand or come up to my desk.

Next up: [Part 3](https://github.com/NCSU-App-Development-Club/react-native-workshop-2/wiki/Part-3:-Final-Touches)
