# Créditos

## Datos del mapa

- **Calles, costa, playas, zonas verdes, muelles, murallas, iglesias y algunos edificios:**
  © OpenStreetMap contributors, con licencia ODbL 1.0.
  <https://www.openstreetmap.org/copyright>
  Los datos derivados de OpenStreetMap en `public/mapa/` se ofrecen bajo esa misma licencia.
- **Forma y número de plantas de la mayoría de los edificios:** elaboración propia a partir de
  datos INSPIRE de la Dirección General del Catastro (descarga de diciembre de 2026).
  <https://www.catastro.hacienda.gob.es/webinspire/index.html>
  Los datos están transformados para un videojuego: no son cartografía catastral ni tienen validez oficial.
  La licencia no permite publicar los datos originales, por eso `datos-originales/` no se sube al repositorio.

- **Árboles, zonas verdes y color aproximado de los tejados:** obra derivada de PNOA y LiDAR-PNOA,
  CC BY 4.0 scne.es (Instituto Geográfico Nacional). <https://www.scne.es>

Los colores de las fachadas, las ventanas, las puertas y los comercios son inventados: no reflejan edificios
ni negocios reales. Los monumentos están modelados a mano mirando fotografías públicas (sobre todo de
Wikimedia Commons), que solo sirvieron de referencia: el juego no contiene ninguna.

## Programas

- [Three.js](https://threejs.org) (MIT)
- [PeerJS](https://peerjs.com) (MIT), para conectar a los jugadores
- [Vite](https://vite.dev) (MIT)
- [polygon-clipping](https://github.com/mfogel/polygon-clipping) (MIT), solo para preparar el mapa
