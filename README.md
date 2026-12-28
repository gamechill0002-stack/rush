# ANDES PERÚ – Descenso extremo

Juego de descenso en bicicleta de montaña para el navegador del televisor. El celular (o una computadora) es el control: se escanea el código QR que sale en pantalla. Hasta 4 jugadores por televisor, más rivales automáticos.

- Jugar: https://andesperu.netlify.app/ (también en https://gamechill0002-stack.github.io/rush/)
- `index.html` + `tv.js`: pantalla del televisor. `c.html` + `control.js`: control.
- `fuente.zip`: código fuente (se arma con `./build.sh`; usa three.js, qrcode-generator y supabase-js).

Juego, nombre, personajes, bicicletas, pistas y gráficos son diseño propio. © 2026. Todos los derechos reservados.
Bibliotecas de terceros: three.js (MIT), qrcode-generator (MIT), supabase-js (MIT).


## Pistas de Lima (28/12)

Miraflores, Costa Verde, Barrios Altos (de noche) y Comas · Collique, con tráfico imprudente (carros, taxis, combis, mototaxis y motos: en su carril, en contra y saliendo de las bocacalles). Código en `src/urbe.js` (ciudad y vehículos), `src/pistas.js` (trazados) y `src/carrera.js` (tráfico). Música de la sala: grabaciones de 1917 en dominio público, ver `CREDITOS.md`.
