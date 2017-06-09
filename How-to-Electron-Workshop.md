# Welcome to the How to Electron Workshop

The goal of the workshop is to familiarize the participants with the Electron framework and walk through creating a very simple Electron app with a map and Mapzen developer authentication.

## Before we start
You'll need to have a few things installed on your machine in order to follow along in this workshop. They don't take much time to install, so don't worry.
* [Git](https://git-scm.com)
* [Node.js](https://nodejs.org/en/download/) (which comes with [npm](http://npmjs.com))

Now, let's get started...

## Create and run an empty Electron app
We'll begin by making the simplest app possible using a template and highlighting all the key components that make the app work.

1. Clone and install the [mapzen/electron-quick-start](github.com/mapzen-electron-quick-start) repository to your machine as follows:

```bash
# Clone the repository
git clone https://github.com/mapzen/electron-quick-start
# Go into the repository
cd electron-quick-start
# Install dependencies
npm install
```

2. Run the app like so.

```bash
# Run the app
npm start
```

Congratulations! You have yourself an electron app. You should see something like this:

[[images/preview1.png]]

## What makes an Electron app
Now, let's examine all the things we get out of the box. There are a few key files that we need to examine closely.

* [package.json](mapzen/electron-quick-start/package.json) - indicates which file is the entrypoint of the application and lists all the necessary dependencies
* [main.js](mapzen/electron-quick-start/main.js) - **main process** and entrypoint of the application, responsible for creating all browser windows that render HTML 
* [index.html](mapzen/electron-quick-start/index.html) - an HTML webpage to render in a browser window, runs as a **renderer process**
* [index_renderer.js](mapzen/electron-quick-start/index_renderer.js) - JavaScript code to accompany the `index.html` page, also runs in the **renderer process** of `index.html`

Look through these files in detail and get to know some of the important parts by reading the comments that describe them.

## Let's add a map!
We all know we want to put a map front-and-center so why wait. Mapzen.js makes it easy to add a map to anything that supports HTML and JS. Here goes.
It's easiest to follow along with any one of the awesome tutorials in Mapzen.js or Search documentations, such as [add-search-to-a-map](https://mapzen.com/documentation/search/add-search-to-a-map/) or [create-a-basic-web-map-using-mapzenjs](https://mapzen.com/documentation/mapzen-js/get-started/#create-a-basic-web-map-using-mapzenjs).

The gist of it is as follows.

1. Add the map `<div>` and `<style>` boilerplate to the HTML page on which the map will be displayed. So our index.html will look something like:

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8">
    <title>My Awesome Electron App</title>

    <!-- Stylesheets -->
    <link rel="stylesheet" href="https://mapzen.com/common/styleguide/styles/styleguide.css">
    
     <!-- Mapzen.js -->
    <link rel="stylesheet" href="https://mapzen.com/js/mapzen.css">
    <script src="https://mapzen.com/js/mapzen.min.js"></script>
    <style>
      html,body{margin: 0; padding: 0;}
      #map-container {
        height: 100%;
        position: relative;
      }
      #map {
        height: 100%;
        width: 100%;
        position: absolute;
      }
    </style>
  </head>
  <body id="body">

    <!-- THE MAP -->
    <div id="map-container">
      <div id="map"></div>
    </div>

  </body>

  <!-- Javascript -->
  <script src="https://mapzen.com/common/styleguide/scripts/mapzen-styleguide.min.js"></script>
  <script src="./index_renderer.js" charset="utf-8"></script>

</html>
```

Now we'll need to add the JS code that initializes the map with an `api_key` and initial center and zoom level. So `index_renderer.js` should now look more like the following. *NOTE: replace `mapzen-xxxxxx` with your API key.*

```javascript
const { ipcRenderer } = require('electron');
const settings = require('electron-settings');
const config = require('./config.json');

let map;

// handle window loading event
document.getElementById('body').onload = function () {
  console.log('good news: index window is loading!');  

  initMap();
};

function initMap() {
  // Add a Mapzen API key
  L.Mapzen.apiKey = 'mapzen-xxxxxxx';
  map = L.Mapzen.map('map', { maxZoom: 18, minZoom: 2 });
  
  // Set the center of the map to be the San Francisco Bay Area at zoom level 12
  map.setView([0, 0], 2);

  var geocoder = L.Mapzen.geocoder();
  geocoder.addTo(map);
}
```

Now save all your files and start the application back up again by running `npm start`. If all went smoothly you should be looking at a beautiful map of the world that takes up the entire browser window of your Electron app.

[[images/preview2.png]]
