# 🇻🇪 MapTap Venezuela

Clon de [maptap.gg](https://maptap.gg/) limitado al territorio venezolano: un juego diario de geografía donde tocas el mapa donde crees que queda cada lugar.

## Cómo jugar

- Cada día hay un reto de **5 rondas** (mismo reto para todos, generado a partir de la fecha).
- Toca el mapa donde creas que está el lugar; arrastra para mover y usa la rueda o el pellizco para hacer zoom.
- Confirma tu respuesta: mientras más cerca, más puntos (máx. 1000 por ronda; ≤5 km es pleno).
- Al final puedes copiar tu resultado en formato emoji para compartirlo, o seguir en **modo práctica** con lugares al azar.

## Correr localmente

Es un sitio estático, sin dependencias de terceros — el gestor de paquetes es [`uv`](https://docs.astral.sh/uv/), que provisiona el Python del servidor de desarrollo:

```sh
uv run python -m http.server 8642
# abrir http://localhost:8642
```

(`uv sync` no es necesario: el proyecto no tiene dependencias, solo usa `pyproject.toml` + `uv.lock` para fijar la versión de Python.)

## Archivos

- `index.html` — todo el juego (UI, pan/zoom del mapa, lógica y puntaje).
- `places.js` — 117 lugares venezolanos de todos los estados (ciudades, pueblos, playas, tepuyes, parques, hitos históricos), cada uno con un dato y una trivia curiosa.
- `earth.jpg` — vista satelital Blue Marble (NASA GIBS, dominio público), recorte lon −74,5…−58,5 / lat 0…13,4, georreferenciada bajo el mapa; el territorio fuera de Venezuela se atenúa con una máscara SVG.
- `venezuela-map.js` — límites de los 23 estados + Distrito Capital + Dependencias Federales como paths SVG, generados desde el GeoJSON admin-1 de [datamaps](https://github.com/markmarkoh/datamaps) con proyección equirectangular (se recorta Isla de Aves para no estirar el mapa).

## Detalles técnicos

- El reto diario se sortea con un PRNG (mulberry32) sembrado con el número del reto, así todos ven los mismos 5 lugares.
- Puntaje: `1000 · e^-((km-5)/90)` con piso en 0 y tope en 1000.
- El resultado del día se guarda en `localStorage`.

## Todo

- [ ] Crear un modo de competición, donde hay que sincronizar que cada día aparezcan los mismos lugares.
- [ ] Añadir instrucciones de deployment en Vercel.
- [ ] Ampliar la lista de lugares y fun facts.
