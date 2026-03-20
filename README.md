# alerta-urbano
<!DOCTYPE html>
<html>
<head>
  <title>Alerta Urbano</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <link rel="stylesheet" href="https://unpkg.com/leaflet/dist/leaflet.css" />
  <style>
    body { margin:0; font-family: Arial; }
    #map { height: 90vh; }
    button {
      width: 100%;
      height: 10vh;
      font-size: 18px;
      background: red;
      color: white;
      border: none;
    }
  </style>
</head>
<body>

<div id="map"></div>
<button onclick="reportar()">⚠️ REPORTAR PERIGO</button>

<script src="https://unpkg.com/leaflet/dist/leaflet.js"></script>
<script>

let map = L.map('map').setView([-23.31, -51.16], 13);

// mapa base
L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
  maxZoom: 19,
}).addTo(map);

// lista de alertas
let alertas = [];

// função de reportar
function reportar() {
  navigator.geolocation.getCurrentPosition(function(pos) {
    let lat = pos.coords.latitude;
    let lon = pos.coords.longitude;

    let alerta = {
      lat: lat,
      lon: lon,
      tempo: new Date()
    };

    alertas.push(alerta);

    L.marker([lat, lon]).addTo(map)
      .bindPopup("⚠️ Perigo reportado")
      .openPopup();

    alert("Alerta enviado!");
  });
}

</script>

</body>
</html>