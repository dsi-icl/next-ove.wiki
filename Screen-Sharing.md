# Screen Sharing on DO
Steps:
1. Go to do-ove.dsi.ic.ac.uk/ui/launcher
2. Select:
    - application: WebRTC, 
    - space: DOCluster, 
    - x, y, width, height: multiple of your screen size
    - existing state: ScreenShare
    - Delete exisiting sections = delete anything currently on DO
    - Open controller = open a new web page for controller 
3. After clicking "Launch", you will see a new web page, and click the people icon to join the video call (can open console to see if any errors)
4. An ID will then show on screen, copy it
5. Go to do-openvidu.dsi.ic.ac.uk
6. Login (username: admin, password is saved as OPENVIDU_SECRET in openvidu .env file in openvidu instance)
7. Replace the session name with the copied ID and join the call
8. Openvidu might need a restart (because it is running but doesn't get used for a long time):
    1. ssh into the ubuntu@do-openvidu.dsi.ic.ac.uk
    2. cd into /opt/openvidu
    3. restart: `sudo ./openvidu restart`
    4. ctrl+c will come out of it but openvidu still running in background 

Note:
- This suffers from fast-moving content due to network, so static content is better

## Openvidu
- It is a video calling app
- Website: do-openvidu.dsi.ic.ac.uk
- Currently using version 2 
- The current design is incompatible with v3 api (could be future works)
- May need a restart when it's not working