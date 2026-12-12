# GMQ722 – TP3 : carte web du relevé GNSS

Ndèye Khady Thiam – GMQ722, Université de Sherbrooke, automne 2026.

**Carte en ligne : https://xadyjaaa-jpg.github.io/gmq722-tp3/**

Carte web interactive (Leaflet 1.9.4) des données relevées au téléphone avec QField sur le campus principal (données de la Partie 1, collectées en groupe) :

- `index.html` : la carte (fond Esri / OpenStreetMap, 3 couches, mesures répétées sur le repère 71K5261, fenêtres contextuelles avec la précision horizontale, légende, échelle) ;
- `data/` : couches exportées de QGIS en GeoJSON, WGS84 (EPSG:4326) ;
- `manifest.json`, `sw.js`, `icon.svg` : application web progressive (installable, cache hors ligne).
