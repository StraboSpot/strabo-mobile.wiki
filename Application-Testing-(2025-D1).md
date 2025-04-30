## Application Testing
  Testing the app is an important task to ensure the usability, functionality and design. Application testing should be preformed for new versioning before and after deployment to the App store (Apple) or Play Store (Google). If one or more checks fail then an issue must be started with specific descriptions of the failure and the steps taken to arrive at the failure. 

If any item fails the test please create an issue by clicking the `Issues` link above and provide as much detail about the failure, including the steps takes to come to the failure, as possible so we can attempt to recreate the failure and triage.

The main testing parameters will include:

  - Device Checks - Testing application functionality on different devices
  - Network Checks - Testing application functionality in various network connectivity settings
  - App Specific Checks - Testing application functions, both commonly used and discipline specific
  - User Interface Checks - Reviewing user interface (UI) appearance and intuitiveness

Please perform the checks in the following areas and submit an issue when needed. The checks don’t have to be executed in the order they are given.

If you have any questions or suggestions, please contact us at strabospot@gmail.com.

**If you find a problem with the app please click the `Issues` button above and fill out a ticket.**  

***
### Device Check 
_**Test the app on various apple and android mobile phones and tablets**_
- [ ] Can the app be installed on the device?
- [ ] Does the app continue normal function if there is an incoming SMS, call, or local message from another app?
- [ ] Does the app continue normal function if a push message is coming from another app (think of: twitter mentions, whatsapp message, wordfeud invitation, etc).
- [ ] Does the app interact with the GPS sensor correctly (switch on/off, retrieve GPS data)?
- [ ] Is functionality defined for all device buttons or keys when the app is in use?
- [ ] If the device has a “**back**” button, does the “back” button take user to the previous screen?
- [ ] Does the "**main menu**" (house in upper left corner) button show the app home menu?
- [ ] Can the app be de-installed from the device?
- [ ] Does the application function as expected after re-installation?
- [ ] Are all touch screen positions (buttons) working when a screen protector is used?
- [ ] Does the app interfere with other apps when in background/multitasking mode (using GPS, playing music, etc.)?

***
### Network Specific Check
- [ ] Does the app behave according to specification if connected to the internet through Wi-Fi? LTE? 5G? 3G?
- [ ] Does the app behave according to specification if it is out of network reach (or airplane mode)?
- [ ] Does the app resume working when it gets back into network reach from outside reach of the network?
- [ ] Does the app still work correctly when tethering or otherwise connected to another device?

***
### Login
- [ ] Able to login by touching the User Profile section above Spots in Menu?
- [ ] Able to logout?

***
### Manage
- My StraboSpot
  - [ ] Able to upload/download project to StraboSpot server?
  - [ ] Able to start a new project?
  - [ ] Able to switch projects?
  - [ ] Able to export/import project to device?
  - [ ] Do all the buttons on Manage Project page function correctly?

- Active Project
   - [ ] Able to edit project name?
   - [ ] Able to set up a new day and delete it?
   - [ ] Able to add notes? 
   - [ ] Able to add technical details (Instruments, GPS datum, magnetic declination)?
   - [ ] Able to add general details (ORCID, other team members, area of interest, purpose of study, grant ID, funding agency)?
   - [ ] Able to add daily notes? Able to delete daily notes? 
   - [ ] Able to make project public and private (toggle)? 
   - [ ] Any UI or functional concerns? 
 
 - [ ] Preferences > Shortcuts > Able to toggle page controls?  
 - [ ] Preferences > Naming Conventions > Able to enter naming conventions?
 - [ ] Preferences > Miscellaneous > Able to toggle Testing Mode on/off? 

 - [ ] Help > Documentation > Able to open and close files? 

***
### Maps
- [ ] Do all the buttons on Main Map page function correctly?
- [ ] Does that map display when `Main Map` is opened through the menu or with the icon in the Spot's Page?
- [ ] Able to plot a spot,  line, or polygon? Edit?
- [ ] Able to pan in the map and do additional tiles load?

- Baselayers (Mapbox Style, Classic, Topo, Satellite, and OpenLayers)
  - [ ] Able to select different Baselayers when online?
  - [ ] Able to download maps for offline use and select different baselayers?
  - [ ] Able to add other basemaps through `Other Basemaps` in the menu?
  - [ ] Able to select the other basemaps in `Main Map`?
  - [ ] Able to overlay additional maps and vary the transparency?

- Main Map 
  - [ ] Able to open and see map?
  - [ ] Able to get current location pressing on icon in upper right (mobile only)?
  - [ ] Able to zoom in and out of map with + and - buttons and/or pinching-in/pinch-out fingers on screen?
  - [ ] Able to add a spot, line, or polygon to map?
  - [ ] Able to show/hide and switch, Spots, Datasets, and Online Baselayers (i.g. OSM Streets, Mapbox Satallite, Mapbox Topo)
  - [ ] Able to save maps for offline use?
  - [ ] Able to add tags to spots within a polygon?  
  - [ ] Able to lasso spots for Stereonet?
  - [ ] Able to continuously nest spots?
  - [ ] Able to measure distance? 

- Image Basemaps
  - [ ] Do photos selected as image basemaps appear in list?
  - [ ] Able to select and see image as a basemap?
  - [ ] Able to place spots, lines, and polygons on image?
  - [ ] Able to edit lines and polygons?
  - [ ] Able to calculate image width?

- Other Basemaps
  - [ ] Able to add other basemaps from Mapbox Classic, Mapbox Styles, Map Warper, or StraboSpot MyMaps?
  - [ ] Able to delete other basemaps?

- Offline Basemaps
  - [ ] Able to navigate to map by selecting map icon?
  - [ ] Able to delete offline basemaps (one or all)?
  - [ ] When offline (in airplane mode for testing), able to open maps previously saved?  

- Strat Sections
  - [ ] Able to see any Strat sections in the dataset? 

***
### Spots Page
- [ ] Able to open Spots Page from home menu?
- [ ] Able to add a spot and does the form to add information open correctly?
- [ ] Able to rename a spot?
- [ ] Do all the buttons in the Spot's page work correctly (i.e. does the maps button take you to a map or camera open the camera)?
- [ ] Able to open and add pages from "More" button? (may need to turn on "Testing Mode" form Miscellaneous Menu for some pages)
- [ ] Do additional pages (i.e. Orientations, Images, Nesting, etc.) open from Spot's Page and function correctly?
- [ ] Does the input information save when navigating to different pages and back?
- [ ] Does a list of Spots appear in main Spots page?
- [ ] Able to filter spots (pressing the first icon on the top right)?
- [ ] Able to delete or copy a Spot? 
- [ ] Able to add a spot by touching the `+` button?
- [ ] Does the Camera button open the camera on device?
- [ ] Able to set location to your location?
- [ ] Able to delete a spot?
  

***
### Images
- [ ] Able to add an image from a file?
- [ ] Able to add an image from Camera?
- [ ] Able to add image description for each image through image properties button (i)?
- [ ] Able to sketch on image?
- [ ] Able to set an image as a basemap?
- [ ] All buttons on Images Page function correctly?
- [ ] Able to link and un-link images through Images page in the menu?
- [ ] Able to delete/save an image through the image properties button (i)?
 - Images Page (from home menu)
   - [ ] Do photos taken or uploaded in spot appear here?
   - [ ] Able to select image and go to corresponding spot?
      - [ ] Able to add additional images (Take new image or select from file)
   - [ ] Able to filter images based on type (i.g. Photo, Sketch, Thin Section, etc.)

***
### Primary Features
**High priority**, _In testing mode_

- **Geologic Units**
   - [ ] Able to view geologic units? Edit and delete? 
   - [ ] Home Menu > Geologic Units > Able to see all associated spots? 
   - [ ] Home Menu > Geologic Units > Able to change unit colors? 
 - **Notes**
   - [ ] Able to add notes to spots? Able to edit and delete?
   - [ ] Able to create note templates? Able to edit and delete? 
 - **Measurements**
   - [ ] Linear Measurement: add, edit, delete? Input manually or measure on device? 
   - [ ] Planar Measurement: add, edit, delete? Input manually or measure on device? 
   - [ ] Linear and Planar Measurement: add, edit, delete? Input manually or measure on device? 
   - [ ] Ability to create measurement templates? Edit and delete? 
 - **Samples (Home Menu)**
   - [ ] Do samples collected within Spots display?
   - [ ] Does selecting a sample go to the corresponding spot?
   - [ ] Does deleting the sample remove it?
 - **Samples (within Spot)**
   - [ ] Ability to add new sample?
   - [ ] Ability to edit sample metadata?
   - [ ] Ability to delete sample? 
 - **Tags (Home Menu)**
   - [ ] Ability to add tags? Edit and delete tags? 
 - [ ] **3D Structures (add, edit, delete)**
 - [ ] **Other Features (add, edit, delete)**
 - [ ] **Data (add, edit, delete)** 
 - [ ] Site Safety Summary (add, edit, delete)
 - [ ] _Tephra Layers (add, edit, delete)_
 - [ ] _Earthquakes (add, edit, delete)_

 - [ ] Alteration, Ore Rocks (add, edit, delete)
 - [ ] Fault and Shear Zone Rocks (add, edit, delete)
 - [ ] **Igneous Rocks (add, edit, delete)**
 - [ ] **Sedimentary Rocks (add, edit, delete)**
 - [ ] **Metamorphic Rocks (add, edit, delete)**
 - [ ] Minerals (add, edit, delete)
 - [ ] _Reaction Textures (add, edit, delete)_
 - [ ] _Ternary (add, edit, delete)_

 - [ ] **Strat Section (add, edit, delete)**
 - [ ] Lithologies (add, edit, delete)
 - [ ] Bedding (add, edit, delete)
 - [ ] Structures (add, edit, delete)
 - [ ] Diagenesis (add, edit, delete)
 - [ ] Fossils (add, edit, delete)




 