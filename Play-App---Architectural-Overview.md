This page describes the architecture of the `play` app and the various components that exist within it. 

Generally, `play` can be broken into two connected branches:

### **Pregame:**
The `Pregame` branch and the `GameInProgress` branch. In the `Pregame`, the app is driven by user input, as they enter in a game code, input their name and select an avatar and update the backend with that information. 

### **GameInProgress:**
Once the app has received the required information from the user, the `GameInProgress` branch is switched to. This side of the app is controlled via the backend subscription and is updated by the teacher on the `host` app. This carries the user through the various stages of the game and into the leaderboard. When a game is ended, the `play` drops back to the original `SplashScreen` and the app is back in the `Pregame` phase. 

### **LocalStorage:**
The hinge point between these two branches is the `localStorage` object. When a player completes the `Pregame` phase, their team data and the gameSession id is stored in their `localStorage`. This data allows them to both subscribe to the `gameSession` in the `GameInProgress` phase, as well as rejoin and resubscribe in the event of a crash or navigation away from the page. 

### **Diagram:**
The overall structure of the app can be seen in the below diagram:
