# ANDES PERÚ – Avance de desarrollo

Última actualización: 28/12/2026 (madrugada). Fuente en `/home/claude/rush` (copia en `fuente.zip` del repositorio `gamechill0002-stack/rush`).

## Estado actual
- **Fase 1 (auditoría): hecha.** **Fase 2 (prototipo vertical, Cordillera Blanca): en curso**, primera versión jugable publicada.
- Respaldo previo a los cambios: `respaldo/2026-12-27_antes-realismo.zip`; versiones anteriores de archivos: `src/ciclista_v1.js`, `src/mundo_v1.js`, `src/pistas_v1.js`.

## Arquitectura (auditoría)
- Motor: three.js 0.160 (WebGL), JavaScript sin framework, empaquetado con esbuild (`build.sh` → `site/`). Se mantiene: alcanza para materiales físicos, sombras, glTF y texturas comprimidas. No se migra de motor.
- `pistas.js` trazado y relieve por funciones; `carrera.js` simulación a paso fijo de 60 Hz (8 corredores, tráfico, trucos, golpes); `mundo.js` terreno, vegetación, cielo, luces; `urbe.js` ciudad y vehículos; `ciclista.js` piloto y bici; `tv.js` anfitrión, cámaras, pantalla dividida, HUD; `control.js` mando en el celular; `red.js` Supabase Realtime + WebRTC; `sonido.js` audio.
- Cuellos de botella: GPU integrada (Intel UHD) y televisores; cada vista se dibuja completa (y su mapa de sombras).

## Decisiones técnicas
- Cuatro calidades (`?q=bajo|medio|alto|ultra`, tecla G en la sala, se guarda): automática según la gráfica (móvil/TV → bajo, Intel → medio, resto → alto). Bajo conserva el camino liviano (sin sombras ni materiales físicos).
- Materiales del piloto y la bici: un solo `MeshStandardMaterial` con color, rugosidad y metalicidad por vértice (atributo `rm`).
- Terreno: color por vértice × detalle fotográfico normalizado (Poly Haven, CC0) a dos escalas para que no se note la repetición.
- Montañas: malla continua de altura (ruido de crestas, mesetas en el cañón) unida al valle del circuito; laguna en la Cordillera Blanca. Reemplaza los conos.
- Sombras: una luz direccional que sigue a cada vista. ACES + mapa de entorno generado del cielo.
- En Netlify la música se carga desde GitHub Pages (límite de 3.8 MB por subida).

## Cambios realizados (28/12)
- `ciclista.js` v2: anatomía proporcionada, casco integral con visera y antiparras, rodilleras, coderas, guantes, zapatillas, dorsal; bici con doble corona, amortiguador con resorte, basculante, frenos de disco, transmisión, rayos, tacos, pedales a nivel. Suspensión con resorte, peso atrás en bajadas y frenadas, bielas a nivel al no pedalear, puño en alto en la meta.
- `tv.js`: calidades, cámara nueva (3.7–5 m, sigue el trazado, anticipa curvas, campo de visión según velocidad), cuenta regresiva dentro de cada vista, entorno y sombras.
- `mundo.js`: relieve lejano, texturas, sombras, arco de salida más alto y delgado.

## Recursos incorporados
Ver `CREDITOS.md` (texturas Poly Haven CC0; música de 1917 en dominio público).

## Avance 28/12, 00:40
- Integrado un cuerpo humano con esqueleto (Quaternius, CC0, `modelos/ciclista.glb`, 6 300 triángulos): se posa cada cuadro con cinemática inversa (pelvis, columna, cuello, brazos, piernas, pies) y la ropa se colorea por zonas según el hueso dominante. Casco, zapatillas y dorsal van sujetos a los huesos. En calidad baja se usa el ciclista hecho por código.
- Límites: la ropa es ceñida (pintada sobre el cuerpo), no hay animaciones grabadas (todo es procedural), los dedos quedan semiabiertos.

## Avance 28/12, 01:00
- Polvo de las llantas (partículas según velocidad, frenada, turbo, aterrizaje y caída; menos en asfalto) en `tv.js`.
- Pinos nuevos de seis faldones dentados en `mundo.js`.

## Recursos pendientes (no conseguidos todavía)
- **Ciclista humano con esqueleto (glTF/GLB, 8–15 mil triángulos, rig humanoide, texturas 1K–2K)** y **bici de descenso detallada (GLB)** con licencia para uso comercial. El modelo actual está hecho por código: es un paso intermedio, no el resultado final. Opciones a evaluar: Quaternius Universal Base Characters (CC0), Mixamo (requiere cuenta de Adobe del usuario), Sketchfab CC-BY (requiere cuenta).
- Árboles y rocas con más detalle (Poly Haven tiene modelos CC0), mapas de normales en el terreno (ya descargado `senda_n.webp`, sin usar), HDRI de cielo.

## Errores y límites detectados
- La cámara puede quedar dentro de otro corredor en la parrilla de salida.
- Textura estirada en paredes muy empinadas del relieve lejano (falta proyección triplanar).
- Pinos, cactus y rocas siguen siendo de baja resolución.
- No hay menú de opciones en el mando (la calidad se cambia con la tecla G o `?q=`).
- Conflicto de diseño por resolver con el dueño: tráfico imprudente en Lima (pedido el 27/12) frente a "rutas cerradas con barreras y público" (documento del 28/12). Por ahora se conserva el tráfico.

## Próximas tareas
1. Medir en el televisor real y en pantalla dividida; ajustar calidades.
2. Conseguir e integrar el ciclista con esqueleto y animaciones mezcladas; partículas de polvo; derrape.
3. Árboles, rocas y público; puentes de madera en la Cordillera Blanca; atajos.
4. Perfiles de IA (agresivo, técnico, etc.), superficies con agarre distinto, sonido por superficie.
5. Aplicar el estándar al resto: Costa Verde, Barranco, SJL, Cusco, Huacachina, Arequipa.
