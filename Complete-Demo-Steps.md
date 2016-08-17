# Preliminaries
* The server URL has to use HTTPS protocol. A free way to this is using the letsencrypt..
* When the smartphone is scanning to detect a beacon signal could be a delay before notify to server. This is because the smartphone will be scanning in 10s periods and after that, will rest for another 10s. This should be like this because if not the bluetooth could drains the smartphone battery in less than an hour (depends on the state of the battery). So, the maximum delay since the smartphone detects the beacon and you gets notified is 20s (the minimum time is about 4s)
* The system works only with the shortened urls using goo.gl as provider. Before start the mission you have to check if the URL setted in the beacon and the url registered in the administration panel is the same URL. I insist, check that boths urls are the same one.
  * Q: How can I do that? The physical web application shows the long url format.
  * A: You can download one of those applications where you can see the shortened URL:
    * Beacon Tools - Google - https://goo.gl/M6yMSi 
    * Beacon Toy - https://goo.gl/Im5gfc
  * Q: I already set the URL in the beacon but i cannot remember the short url but I can short it again using goo.gl. This will work?
  * A: No! Every time you use the goo.gl short, although you’re using the same URL you will get a different shortened url. Be careful with this.
  * Q: Another way to set the URL in beacon?
  * A: **Yes**, first create the user in the administration panel in the web application. Then, when the user has been registered you can set the secure url (https) url in your beacon using the physical web official application.
    * Sometimes if you’re using the new beacon version you have to change the version from 1 to 2 in the settings and change the working mode (in the physical web application).

# Drone’s Application: 

1. Download the IBRI Android drone application from https://goo.gl/B4rU1a (updated 07/31/2016)
2. Install it (you’ve to check the Unknown Sources in Settings > Security > Device Administration). The apk is compatible with Android > 4.0 and just requires that the smartphone has a camera, has Bluetooth 4.1 (for BLE beacons), access to local media files and internet connection with GPRS, H+ or similar data. Open the IBRI application.
3. The first button should be in "Start Service" (don’t click it for now)
4. The Server:Port should be stablished at the https url of your server
5. Password is hidden. If you change it you should set the same password in the server configuration. For this demo purpose, the password is “QHahUjmgS7KWh3”.
6. The DroneId represents the drone number identification. In other words, if the mission has two drones, the first application should have “1” as drone id and the second application “2” as drone id.
 
We will continue with this section before explaining how the web platform works.

# Web Application (operator guide)

1. Open your IBRI application in your browser or smartphone (dessign compatible with smartphones)
2. At first screen you should see a login page. Use this data to access to demo if you followed the install described in the main Github IBRI project.
  * Username: ibriadmin
  * Password: ibriadmin
3. After login you have to be in the main operator page (where you can see the google maps)
  1. On the top right appears a weather panel information and a button that displays a user in search panel.
  2. On the middle you have to see a map
  3. On the bottom you should see tree sliders. The first one controls the number of drones in the mission (for this demo has been established to 1 unless you have more than one drone).  The second and third slides changes the distance between map points and the grid size and the last slider changes the fly altitude. This just affect to the KML generated file.

# Demo time!
1. Download and install the original Android application from the Physical Web team https://goo.gl/7RqXOK this will be used to write the new URL in your Physical Web Beacon.
2. Let’s register a new person in our system
  1. Go to admin page in https://yourserver/ibri/admin/ (you have to be logged in).
  2. On the left menu, click on Clients > Add New and fill the data. Don’t forget to check the last checkbox “In Search”. When the register ends you should see a message on the top that says something similar to “Moisés was created successfully”.
  3. Now, go to the left menu to check if the user has been created. Click on Clients > List.
    1. Now launch the physical web application and set your beacon URL to the URL next to the name of the registered person (is a shorted url like http://goo.gl/ABCDE).
  4. When you set the URL in the beacon, you can turn off it to turn on later to simulate a "real case" or just simply let it on.
3. Go to the panel where is the map (click on the first option in the admin panel)
  1. First, double click or right click to stablish the drone base. This point represents the place where you’ll be placed as “base”.
  2. Then click over the area where you will do the demo.
    1. Warning: If it’s windy (>10 kmph) an alert message will appear and the mission won’t be launched.
    2. Warning: If there’s more humidity than 100% or it’s raining, the drone also will not be able to fly.
  3. Click over the green button (play).
    1. Check if the route is drawn with a red line over the map
    2. Don’t close the web panel if you want to see the data in real time 
    3. Now you the web application is waiting for the drone data.

## On the field
1. The smartphone have to have a special support for the size of the smartphone to be used. The front camera (no the selfie camera!) should be point to the floor. 
2. Open the IBRI application and press the “Start Service”. In the middle of the application now you should see a “Connected!” message. If not, check the internet connection and the server URL.
  * Note: When the “Start Service” button is clicked, the Android application will connect to the server and will download the last mission data stored on the server. In this case, if you create a new mission on the web application but you don’t reset (turn off the android application/stop service and start a new service) you won’t see anything when the web application is monitoring because the web application will be waiting for a mission id while the drone is sending to the server another mission information.
3. If “Connected” message appears, now you can turn off the screen and focus on the drone’s flight.
4. When the drone is in flight you can turn on the beacon if you have turned it off (it takes more or less 30 seconds to start emitting the URL).
5. After 30-40 seconds, when the application detects the beacon signal, you should see the picture that was taken in your smartphone (web panel).
  * This works as if was an streaming “video”. In other words, when the application sends the photo to the server, the web application shows it. If the drone takes another photo the previous photo will be refreshed in the same place.
    1. So, the server won’t stores all the photos that the drone sends? Yes, the server will store those photos to visualize later in the administration panel.


### Questions
* What happens if we want to do multiples test? (different heights, different speeds, …)
  * There are some ways to do that
    * On the web application creates a new mission and press the play button. Without closing the web application open the android application and press the “Start Service” button. After a time the photos will appear in the web application. Now, if the drone continues the flight in a different altitude if the android application still detects the beacon, the drone will send another cenital photo to the server that could be visualized in the web application (see the “on the field 5.a” section to get more information about how works the refreshing on the web panel.
    * Other way to test that the application works properly is creating a mission, start the android application, fly the drone, watch if it’s working and land the drone. Stop the android application and repeat this point so many times as tests you want to do.



