## Navigation Flow
![](https://github.com/NLTN/Assets/blob/main/TitanTalks/diagrams/sprint1-navigation-flow.png?raw=true)

## Frontend - Backend Data Flows
![](https://github.com/NLTN/Assets/blob/main/TitanTalks/diagrams/DataFlows.png?raw=true)

## Frontend & Backend Communication
![](https://github.com/NLTN/Assets/blob/main/TitanTalks/fontend_backend.png?raw=true)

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