<template>
  <!doctype html>
  <html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>OpenRoure Services</title>
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
    <style>
      #map { height: 400px; margin-top: 20px; }
      #instructions { margin-top: 20px; padding: 10px;  }
      .step { margin-bottom: 8px; }
    </style>



  </head>
  <body>
  <header class="logo">

    <meta name="viewport" content="width=device-width, initial-scale=1">

    <a href="https://api.openrouteservice.org/">
      <img src="https://openrouteservice.org/wp-content/themes/pursuit/assets/images/logo_white@2x.png." alt="OpenRouteService logo" width="344"
           height="90"> <br><br>
      <A HREF="index.html" style= "color:white;"> Direction  </A> &nbsp;&nbsp;
      <A HREF="elevation.html" style= "color:white;"> Elevation   </A>&nbsp;&nbsp;
      <A HREF="POI.html" style= "color:white;"> POI  </A>&nbsp;&nbsp;

    </a>
  </header>


  <h1>These are my 3 Hiking APIs<br> From OpenRouteService</h1>
  <h1>Directions: Foot-hiking</h1>

  <fieldset>
    <legend>Coordinates (lon,lat)</legend>
    <label>Start (lon,lat):</label><br>
    <input type="text" id="start" placeholder="-0.1276,51.5074"><br>

    <label>End (lon,lat):</label><br>
    <input type="text" id="end" placeholder="-0.1425,51.5155"><br>
    <button onclick="getRoute()">Get Route</button>
  </fieldset>

  <h2>Result</h2>

  <div id="map"></div>
  <div id="instructions"></div>

  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>

  <script>
    let map = L.map('map').setView([51.505, -0.09], 13);
    let routeLayer = null;

    // Add OpenStreetMap tiles
    L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
      maxZoom: 19
    }).addTo(map);

    async function getRoute() {
      const start = document.getElementById("start").value.trim();
      const end = document.getElementById("end").value.trim();
      const apiKey = "eyJvcmciOiI1YjNjZTM1OTc4NTExMTAwMDFjZjYyNDgiLCJpZCI6IjNiMTFjNTU0MzIzODQ0N2NiNDk1ZDE3YTg2YzhmN2M0IiwiaCI6Im11cm11cjY0In0=";
      const profile = "foot-hiking";
      // api call
      const url = `https://api.openrouteservice.org/v2/directions/${profile}?start=${start}&end=${end}`;

      const resp = await fetch(url, {
        headers: {
          "Authorization": apiKey,
          "Accept": "application/json, application/geo+json"
        }
      });

      const data = await resp.json();

      // --- Parse geometry ---
      const coords = data.features[0].geometry.coordinates; // [lon, lat]

      // Convert to Leaflet format [lat, lon]
      const latlngs = coords.map(c => [c[1], c[0]]);

      // Remove old route from map
      if (routeLayer) {
        map.removeLayer(routeLayer);
      }

      // Draw new route
      routeLayer = L.polyline(latlngs, { color: "blue", weight: 5 }).addTo(map);

      // Fit map to route
      map.fitBounds(routeLayer.getBounds());

      // Add markers
      const [slon, slat] = start.split(',').map(Number);
      const [elon, elat] = end.split(',').map(Number);

      L.marker([slat, slon]).addTo(map).bindPopup("Start").openPopup();
      L.marker([elat, elon]).addTo(map).bindPopup("End");

      // --- Turn-by-turn instructions ---
      const steps = data.features[0].properties.segments[0].steps;

      let html = "<h3>Turn-by-Turn Instructions</h3>";
      steps.forEach((step, i) => {
        html += `<div class="step"><strong>${i + 1}.</strong> ${step.instruction} (${step.distance.toFixed(0)} m)</div>`;
      });

      document.getElementById("instructions").innerHTML = html;
    }
  </script>


  </body>

  </html>
</template>

<style scoped>
@font-face {
  font-family: "JetBrains Sans";
  src: url("public/fonts/JetBrainsSans-Regular.woff2");
}

@font-face {
  font-family: "JetBrains Mono";
  src: url("public/fonts/JetBrainsMono-Regular.woff2");
}

:root {
  font-family: "JetBrains Sans", Inter, system-ui, Avenir, Helvetica, Arial, sans-serif;
  font-weight: 300;
  color: rgba(255, 255, 255, 0.87);
  background-color: black;
  text-align: center;
}

input { width: 280px; padding: 6px; margin: 5px 0; }
button { padding: 8px 14px; margin-top: 10px; }

.step { margin-bottom: 8px; }




body {
  margin: 0;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  min-width: 320px;
  min-height: 100vh;


  background-image: url("public/background.svg");
  background-repeat: no-repeat;
  background-size: contain;
}

h1 {
  font-size: 29px;
  line-height: 39px;
  font-weight: 300;
}

.logo {
  margin-top: 45px;
  margin-left: 20%;
  align-self: flex-start;
}

img {
  max-width: 100%;
  height: auto;
}

.counter-interaction button {
  width: 48%;
  height: 47%;
  align-content: space-between;
  border: 1px solid rgba(255, 255, 255, 0.3);
  border-radius: 120px;
  font-size: 68px;
  text-align: center;
}

.counter-interaction button:nth-child(2n+1) {
  margin-right: 14px;
}

.counter-interaction button:disabled {
  color: rgba(255, 255, 255, 0.5);
  background-image: none;
  border-color: inherit;
}

button {
  font-family: "JetBrains Mono", Inter, system-ui, sans-serif;
  background-color: rgba(25, 25, 28, 0.5);
  cursor: pointer;
  color: rgba(255, 255, 255, 1);
}

button:hover {
  background-image: radial-gradient(
      farthest-corner at 77% 83%,
      rgba(1, 197, 245, 0.5) 2%,
      rgba(1, 126, 254, 0.5) 28%,
      rgba(25, 25, 28, 0) 70%
  );
  border: 1px solid rgba(76, 166, 255, 0.2);
  background-clip: padding-box;
}

.technologies img {
  max-width: fit-content;
}


@media (max-width: 875px) {

  .logo {
    margin-top: 10px;
  }
  .counter-interaction button {
    width: 47%;
    height: 100px;
    margin-right: 0;
    margin-bottom: 15px;
  }
}

</style>
