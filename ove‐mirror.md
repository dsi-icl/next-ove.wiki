# ove-mirror browser extension
**/apps/ove-mirror**:
- is a installable browser extension for users to install into their browser
- uses the ove-mirror tool library in /libs/ove-mirror-tools directory

Installation:
1. Install on user's browser:
    1. Build the ove-mirror app manually (not on ci pipeline)
    2. Load the build file from file system into the browser
2. Install on every node
    1. Load the app into every node by running the Electron app deployment script

The idea is:
1. To allow user to interact with a webpage displaying on DO through controller
2. User interacts with the webpage through controller eg clicked a button at iframe C
3. ove-mirror tool captures this interaction
4. Sends the message to iframe C's parent iframe
5. And sends it to the next parent iframes and so on (and record the path it goes through), all the way back to the html rendering app 
6. HTML rendering app then sends it to DO's webpage following the recorded path so ultimately it reaches the correct iframe 
7. And perform the same action => can mirror the user's interaction on DO

To do: 
1. The 2 way communication (socket) is implemented
2. But currently html app does not know how to send message to iframes