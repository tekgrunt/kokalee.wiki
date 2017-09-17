The vision for this project is such that we create a far edge network with specialized computing devices that can operate off grid and then sync their data to a local network server and then the cloud whenever a network or user is connected. 

In order to bootstrap this project and bring this technology to market I envision several milestones.

Stage 1: Create a mobile network that lets users communicate and share files with each other. This mobile network must be easy to deploy. The hardware should be plug-and-play and give the user feedback about status and allow the user to take action (restart the applications, etc). This mobile network should provide some kind of admin functionality(in order for this to operate offline properly an admin would need to be able to reset passwords, disable accounts, view stats, etc when everything is offline).

Stage 2: Desktop to web sync. The web app for Rocket Chat is wrapped in something called Electron... this project takes web applications and wraps them so that they can be shipped with installers. Electron is JS and I think we could wedge in our syncing code to the desktop application.

Step 3: Mesh networking and relay message passing.