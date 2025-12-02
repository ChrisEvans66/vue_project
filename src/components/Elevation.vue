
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

  <div class="container">
    <h1>Find Points of Interest (POI)</h1>

    <fieldset>
      <legend>Search Settings</legend>

      <label>Center Point (longitude, latitude)</label>
      <input type="text" id="coords" placeholder="Example: 11.5755, 48.1372 (Munich)" value="11.5755, 48.1372">

      <label>Search Radius (meters)</label>
      <input type="number" id="radius" value="1000" min="100" max="5000" step="100">

      <label>Category (OSM Tag)</label>
      <select id="category">
        <option value="amenity">All Amenities</option>
        <option value="restaurant">Restaurants (amenity=restaurant)</option>
        <option value="cafe">Cafes (amenity=cafe)</option>
        <option value="pub">Pubs/Bars (amenity=pub)</option>
        <option value="bank">Banks (amenity=bank)</option>
        <option value="atm">ATMs (amenity=atm)</option>
        <option value="hospital">Hospitals (amenity=hospital)</option>
        <option value="pharmacy">Pharmacies (amenity=pharmacy)</option>
        <option value="fuel">Gas Stations (amenity=fuel)</option>
        <option value="parking">Parking (amenity=parking)</option>
        <option value="shop">Shops (shop=*)</option>
        <option value="supermarket">Supermarkets (shop=supermarket)</option>
        <option value="tourism">Tourist Attractions (tourism=*)</option>
      </select>

      <button id="searchBtn" onclick="searchPOIs()">Search POIs</button>
    </fieldset>

    <div id="results">Enter details and click Search to find POIs nearby</div>
    <div id="map"></div>
  </div>

  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
  <script>
    // Initialize map
    const map = L.map('map').setView([48.1372, 11.5755], 13);
    L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
      attribution: '&copy; OpenStreetMap contributors'
    }).addTo(map);

    let markers = L.layerGroup().addTo(map);
    let centerMarker = null;
    let radiusCircle = null;

    // REPLACE WITH YOUR NEW API KEY → https://openrouteservice.org/dev/#/signup
    const API_KEY = "eyJvcmciOiI1YjNjZTM1OTc4NTExMTAwMDFjZjYyNDgiLCJpZCI6IjNiMTFjNTU0MzIzODQ0N2NiNDk1ZDE3YTg2YzhmN2M0IiwiaCI6Im11cm11cjY0In0=";

    // Haversine distance function (for fallback distance calc)
    function haversineDistance(lon1, lat1, lon2, lat2) {
      const R = 6371e3; // Earth radius in meters
      const φ1 = lat1 * Math.PI / 180;
      const φ2 = lat2 * Math.PI / 180;
      const Δφ = (lat2 - lat1) * Math.PI / 180;
      const Δλ = (lon2 - lon1) * Math.PI / 180;
      const a = Math.sin(Δφ/2) * Math.sin(Δφ/2) + Math.cos(φ1) * Math.cos(φ2) * Math.sin(Δλ/2) * Math.sin(Δλ/2);
      const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1-a));
      return R * c;
    }

    async function searchPOIs() {
      const coordsInput = document.getElementById("coords").value.trim();
      const radius = parseInt(document.getElementById("radius").value);
      const category = document.getElementById("category").value;
      const resultsDiv = document.getElementById("results");
      const searchBtn = document.getElementById("searchBtn");

      // Validate
      if (!/^[-.\d]+\s*,\s*[-.\d]+$/.test(coordsInput)) {
        resultsDiv.innerHTML = '<span style="color:red;">Invalid coordinates. Use: longitude, latitude</span>';
        return;
      }
      if (radius < 100 || radius > 10000) {
        resultsDiv.innerHTML = '<span style="color:red;">Radius must be 100-10000m</span>';
        return;
      }

      const [lon, lat] = coordsInput.split(',').map(s => parseFloat(s.trim()));
      resultsDiv.innerHTML = '<div class="loading">🔍 Searching for POIs... (this may take 5-10s)</div>';
      searchBtn.disabled = true;
      searchBtn.textContent = 'Searching...';

      // Clear previous
      markers.clearLayers();
      if (centerMarker) centerMarker.remove();
      if (radiusCircle) radiusCircle.remove();

      // Add center & radius visuals
      centerMarker = L.marker([lat, lon]).addTo(map)
          .bindPopup('<b>Search Center</b>').openPopup();
      radiusCircle = L.circle([lat, lon], { radius: radius, color: '#005a87', weight: 2, fillOpacity: 0.1 }).addTo(map);
      map.setView([lat, lon], 14);

      // Dynamic bbox (slight padding based on radius)
      const padding = radius / 111000; // ~degrees per meter
      const bbox = `${lon - padding},${lat - padding},${lon + padding},${lat + padding}`;

      // POI request body (GeoJSON point)
      const requestBody = {
        "request": "pois",
        "geometry": {
          "type": "Point",
          "coordinates": [lon, lat]
        },
        "geometry_bbox": bbox,  // Bounding box filter
        "buffer_dist": radius,  // Search radius
        "categories": [category],  // Single category as array
        "limit": 50,
        "filter": {}  // Optional: add more filters like {"osm_tags": {"highway": "bus_stop"}}
      };

      const url = `https://api.openrouteservice.org/v2/pois`;
      const options = {
        method: 'POST',
        headers: {
          'Authorization': API_KEY,
          'Content-Type': 'application/json'
        },
        body: JSON.stringify(requestBody)
      };

      try {
        const resp = await fetch(url, options);
        if (!resp.ok) {
          let errorMsg = `HTTP ${resp.status}`;
          try {
            const errData = await resp.json();
            errorMsg += `: ${errData.error?.code || errData.message || 'Unknown error'}`;
          } catch {}  // Fallback if not JSON
          throw new Error(errorMsg);
        }

        const data = await resp.json();
        const pois = data.features || [];

        if (pois.length === 0) {
          resultsDiv.innerHTML = `<strong>No POIs found</strong> within ${radius}m for "${category}". Try a larger radius or different category!`;
          return;
        }

        // Build results list & markers
        let listHTML = `<strong>Found ${pois.length} POI(s) within ${radius}m:</strong><br><br>`;
        pois.slice(0, 20).forEach((poi, i) => {  // Limit display to 20
          const p = poi.properties;
          const coords = poi.geometry.coordinates;
          const name = p.name || p.osm_tags?.name || `Unnamed ${p.category || 'POI'}`;
          const type = p.osm_tags?.amenity || p.osm_tags?.shop || p.category || 'POI';
          const dist = p.distance ? Math.round(p.distance) : Math.round(haversineDistance(lon, lat, coords[0], coords[1]));

          listHTML += `
                    <div class="poi-item">
                        <div class="poi-name">${i+1}. ${name}</div>
                        <div><small>${type} • ${dist}m away</small></div>
                        <div><small>${coords[0].toFixed(4)}, ${coords[1].toFixed(4)}</small></div>
                    </div>`;

          // Marker with popup
          L.marker([coords[1], coords[0]])
              .bindPopup(`<b>${name}</b><br><i>${type}</i><br>📏 ${dist}m from center<br>🗺️ ${coords[0].toFixed(6)}, ${coords[1].toFixed(6)}`)
              .addTo(markers);
        });
        if (pois.length > 20) listHTML += `<p><em>...and ${pois.length - 20} more (zoom map to see all)</em></p>`;

        resultsDiv.innerHTML = listHTML;

      } catch (err) {
        console.error(err);
        let tips = '';
        if (err.message.includes('401') || err.message.includes('403')) tips = '• Invalid/expired API key. Get a new one.<br>';
        if (err.message.includes('405')) tips = '• Wrong method—fixed to POST.<br>';
        if (err.message.includes('429')) tips = '• Rate limit hit (free tier: ~40/min). Wait and retry.<br>';
        resultsDiv.innerHTML = `<span style="color:red;">
                ❌ Error: ${err.message}<br><br>
                ${tips}
                • Enable "POIs" in your ORS dashboard (free tier limits: 2,500/day).<br>
                • Test your key at: https://api.openrouteservice.org/v2/pois (with Postman/Thunder Client).
            </span>`;
      } finally {
        searchBtn.disabled = false;
        searchBtn.textContent = 'Search POIs';
      }
    }

    // Enter key support
    document.querySelectorAll('input, select').forEach(el => {
      el.addEventListener('keypress', e => { if (e.key === 'Enter') searchPOIs(); });
    });

    // Demo: Auto-search on load (uncomment if desired)
    // window.onload = searchPOIs;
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

.title {
  margin-bottom: 40px;
}

#app {
  max-width: 1280px;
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

.counter {
  font-family: "JetBrains Mono", Inter, system-ui, sans-serif;
  font-weight: 400;
  display: flex;
  flex-direction: row;
  justify-content: center;
  padding: 60px;
  color: rgba(255, 255, 255, 1);
}

.counter-interaction {
  display: flex;
  flex-direction: row;
  flex-wrap: wrap;
  gap: 20px 0;
  width: 470px;
  justify-content: space-between;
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

.counter-info {
  width: 360px;
  height: 345px;
  margin-right: 27px;
  border: 1px solid rgba(255, 255, 255, 0.3);
  background-color: rgba(25, 25, 28, 0.5);
  border-radius: 29px;
}

.counter-text {
  text-transform: uppercase;
  font-weight: 500;
  font-size: 24px;
  margin-top: 60px;
  margin-bottom: 28px;

}

.counter-value {
  font-weight: 200;
  font-size: 170px;
  margin: 0;
  padding: 0;
  line-height: 1;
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

.technologies {
  margin-bottom: 36px;
  align-self: center;
}

.technologies img {
  max-width: fit-content;
}


@media (max-width: 875px) {

  .logo {
    margin-top: 10px;
  }

  .title {
    margin-bottom: 30px;
  }

  .counter {
    flex-direction: column;
    padding: 0;
    margin-bottom: 0;
  }

  .counter-info {
    width: 100%;
    height: 300px;
    margin-right: 0;
    margin-bottom: 15px;
  }

  .counter-interaction {
    display: flex;
    flex-direction: row;
    height: auto;
    width: auto;
  }

  .counter-interaction button {
    width: 47%;
    height: 100px;
    margin-right: 0;
    margin-bottom: 15px;
  }
}

</style>
