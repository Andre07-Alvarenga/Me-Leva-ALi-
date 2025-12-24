<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Me Leva Ali</title>

<link rel="stylesheet" href="https://unpkg.com/leaflet/dist/leaflet.css"/>

<style>
body {
  font-family: Arial, sans-serif;
  margin: 0;
}
#map {
  height: 60vh;
}
.container {
  padding: 15px;
}
input, button {
  width: 100%;
  padding: 12px;
  margin-top: 10px;
  font-size: 16px;
}
button {
  background: #25D366;
  color: white;
  border: none;
  border-radius: 5px;
}
.info {
  margin-top: 10px;
  font-size: 18px;
}
</style>
</head>

<body>

<div id="map"></div>

<div class="container">
  <input type="text" id="destino" placeholder="Digite o destino final">
  <div class="info" id="resultado"></div>
  <button onclick="chamarWhatsApp()">Chamar no WhatsApp</button>
</div>

<script src="https://unpkg.com/leaflet/dist/leaflet.js"></script>

<script>
const VALOR_POR_KM = 4.00;
const WHATSAPP_MOTORISTA = "5522997911728";

let map = L.map('map').setView([-22.9, -43.2], 13);
let origemMarker, destinoMarker, rotaLayer;
let origemCoords, destinoCoords;
let distanciaKm = 0;
let valorCorrida = 0;

L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
  attribution: '© OpenStreetMap'
}).addTo(map);

// Localização atual
navigator.geolocation.getCurrentPosition(pos => {
  origemCoords = [pos.coords.latitude, pos.coords.longitude];
  map.setView(origemCoords, 15);
  origemMarker = L.marker(origemCoords).addTo(map).bindPopup("Você está aqui").openPopup();
});

// Buscar destino
document.getElementById("destino").addEventListener("change", async () => {
  const destino = document.getElementById("destino").value;
  const res = await fetch(`https://nominatim.openstreetmap.org/search?format=json&q=${destino}`);
  const data = await res.json();

  destinoCoords = [data[0].lat, data[0].lon];

  if (destinoMarker) map.removeLayer(destinoMarker);
  destinoMarker = L.marker(destinoCoords).addTo(map).bindPopup("Destino").openPopup();

  calcularRota();
});

async function calcularRota() {
  const url = `https://router.project-osrm.org/route/v1/driving/${origemCoords[1]},${origemCoords[0]};${destinoCoords[1]},${destinoCoords[0]}?overview=full&geometries=geojson`;
  const res = await fetch(url);
  const data = await res.json();

  distanciaKm = (data.routes[0].distance / 1000).toFixed(2);
  valorCorrida = (distanciaKm * VALOR_POR_KM).toFixed(2);

  if (rotaLayer) map.removeLayer(rotaLayer);
  rotaLayer = L.geoJSON(data.routes[0].geometry).addTo(map);

  document.getElementById("resultado").innerHTML =
    `Distância: <b>${distanciaKm} km</b><br>
     Valor da corrida: <b>R$ ${valorCorrida}</b>`;
}

function chamarWhatsApp() {
  const msg = `
🚗 *Me Leva Ali*

📍 Origem: Local atual
🏁 Destino: ${document.getElementById("destino").value}
📏 Distância: ${distanciaKm} km
💰 Valor: R$ ${valorCorrida}
`;

  const link = `https://wa.me/${WHATSAPP_MOTORISTA}?text=${encodeURIComponent(msg)}`;
  window.open(link, "_blank");
}
</script>

</body>
</html>
