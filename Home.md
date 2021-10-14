# Welcome to the TitanTalks wiki!
## Navigation Flows
![](https://github.com/NLTN/titan-talks/blob/main/NavigationFlows.png?raw=true?raw=true)

## Frontend - Backend Connection
![](https://github.com/NLTN/TitanTalks/blob/main/app-diagram-2.png?raw=true)

## Folder Structures
mobileapp/<br/>
&emsp;|____ assets/: Static files like images, logo, icons, and fonts.<br/>
&emsp;|____ components/: Reusable and UI components such as TabBar, Custom Button, SlideView, etc.<br/>
&emsp;|____ screens/: All the screens that user can navigate to.<br/>
&emsp;&emsp;&emsp;&emsp;|___ HomeScreen.js<br/>
&emsp;&emsp;&emsp;&emsp;|___ SearchScreen.js<br/>
&emsp;&emsp;&emsp;&emsp;|___ ProfileScreen.js<br/>

server/ : API services using Feather.js<br/>
&emsp;|____ db/: SQLite database file goes here<br/>
&emsp;|____ models/: Data models<br/>
&emsp;|____ utils/: All the utils/helpers files go here that storing reusable methods and logic<br/>