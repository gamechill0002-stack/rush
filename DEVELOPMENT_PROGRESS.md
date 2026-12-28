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

## Actualización gráfica 2.0 (28/12, mañana) – respaldo `respaldo/2026-12-28_antes-grafica-2.zip`
- Fase A (parcial): cuerpos hombre y mujer de Quaternius a resolución completa (12 300 triángulos), adelgazados a proporción atlética; **prendas con volumen** generadas al cargar (camiseta corta, jersey largo, casaca, short, pantalón, cargo, protecciones) como mallas propias sobre el esqueleto; el cuerpo tapado no se dibuja. **Casco integral nuevo** (carcasa con abertura, mentonera, visera, antiparras, correa, ventilaciones). Ocho atuendos distintos (`OUTFITS` en `ciclista.js`): Urban Rider, Perú Extremo, Street Downhill, Freeride, Rider femenina y tres más.
- Fase D (parcial): los rivales a menos de 2.7 m de la cámara se ocultan solo en esa vista; etiqueta del jugador se apaga a los 7 s; mensajes más pequeños y breves.
- Costa Verde (parcial): océano con sombreador propio (normales animadas, Fresnel, brillo del sol, bruma), palmeras de hojas arqueadas, acantilado con textura de roca y estratos, colores menos saturados.
- Cámara de inspección para pruebas: `rush.S.dbgCam = [giro, distancia, altura]`; hoja de capturas con `test/t11.py`.
- Límites reales: el cuerpo base es estilizado (no llega a un humano tipo GTA V); sin rostro ni cabello visibles; la ropa no tiene arrugas ni simulación; los edificios y la ciudad nocturna siguen sin rehacer; los bordes de las prendas siguen la malla.

## Avance 28/12, 06:50
- Costa Verde y Miraflores: torres sobre el acantilado (`th.skyline`), vallas de carrera con colores de patrocinio ficticio por tramos (`geos.valla`).
- Barrios Altos: sin círculos de luz en el piso; halo pequeño por farol; más luz ambiental para que se vean las fachadas.
- Netlify: quedan ~15 créditos (una publicación). Si se agotan, usar el respaldo de GitHub Pages hasta que se renueven.

## Avance 28/12, 07:00 (bloques ciudad nocturna + Costa Verde, elegidos por el dueño)
- `urbe.js`: carteles de negocios ficticios y vitrinas iluminadas (una textura atlas, una sola malla), señales "META 500 m / 250 m", banderines rojos y blancos de lado a lado, cables entre postes, bancas, papeleras y rocas en la orilla.
- Sin hacer: público (no hay modelos de personas vestidas), fachadas con relieve real, veredas detalladas, vehículos estacionados.
- Netlify quedó sin créditos tras esta publicación: usar GitHub Pages hasta que se renueven.

## Armas como premio (28/12, 07:20) – pedido del dueño, con balas realistas
- `carrera.js`: `GUNS` (balas y alcance), premios `race.guns` cada ~300 m, `aimTarget` (rival más cercano adelante), `shoot` (el botón GOLPE dispara si hay balas; el blanco cae como en una caída), los rivales automáticos también disparan.
- `tv.js`: modelos de PIUM (`a_*.glb`, CC0) como premio con resplandor rojo, arma en el manubrio, trazadora, mira sobre el objetivo, contador de balas, mensajes y sonido.
- `control.js` / `c.html`: modo disparo automático (el mando se pone rojo y GOLPE pasa a DISPARAR ×N) con el mensaje `fx: gunN`.
- Publicado solo en GitHub Pages (Netlify sin créditos).

## Enlaces cortos (28/12, 07:30)
- Netlify en pausa para publicar hasta el 13/01/2027 (créditos del plan gratis). `andesperu.netlify.app` sigue en línea con la versión 12281148 (sin armas).
- Enlaces cortos gratis (is.gd, sin cuenta, no se pueden editar): `is.gd/andesperu` → juego en GitHub Pages; `is.gd/andesmando` → `c.html`. La sala muestra `is.gd/andesmando` cuando el juego se sirve desde github.io.

## Modo mira y rendimiento en televisor (28/12, 08:30)
Pedido del dueño tras probar en su televisor LG (video: ~10 cuadros por segundo, imagen pixelada, juego en cámara lenta).
- **Modo mira** (`carrera.js`: `aimOn/aimOff/aimStep/fire`, `eye`): con balas, el botón APUNTAR hace que el ciclista se pare sobre la bici (pose de surf en `ciclista.js`, parámetro `aim`), la bici sigue sola (usa `botInput` como piloto automático), la cámara pasa a primera persona con aumento según el arma (`GUNS[k].fov`) y el celular muestra un panel para mover la mira (`ax`, `ay` en el mensaje `in`), DISPARAR y VOLVER A SENTARSE. El impacto se calcula por ángulo entre la mira y cada rival. El turbo se carga mientras apunta. Los rivales automáticos también se paran, apuntan y disparan con error.
- **Televisor (gráficos bajo)**: de ~380 a ~140 dibujos por cuadro en Costa Verde: rivales a más de 9 m como una sola malla fija (`addLod`), piezas fijas sin recalcular posición y ocultas por distancia (`lowPrep/lowCullStep`), árboles a menor distancia, carros y armas lejanos ocultos, distancia de dibujo adaptable (`S.dk`). El reloj del juego ya no se frena a 20 cuadros/s (tope de `dt` 0.1 s). La resolución ya no baja si bajarla no mejora (límite del procesador). La sala muestra «Última carrera: N cuadros/s · dibujos · escala · tarjeta» para diagnosticar.
- Sin medir todavía en el televisor real.

## Sonido, pantalla despierta y gráficos desde el celular (28/12, 08:40)
- Sonido en el televisor: el navegador exige una pulsación en el propio televisor. Ahora se intenta activar solo al cargar y cada medio segundo; si sigue bloqueado sale un aviso amarillo grande («presiona OK en el control remoto») y el celular también lo dice. Cualquier tecla o clic en el televisor lo activa.
- Pantalla despierta: `keepAwake()` pide el bloqueo de pantalla del navegador (`navigator.wakeLock`) y reproduce `despierta.mp4` (video mudo de 9 KB en bucle, casi invisible) para que el televisor no active el protector. Sin confirmar en el LG del dueño.
- Calidad gráfica desde el celular del Jugador 1 (botón «Gráficos» en la sala; orden `q`): bajo → medio → alto; el televisor recarga y conserva el código de sala.
- Toques cortos: los botones del mando se mantienen 140 ms como mínimo y el teclado 90 ms.

## Bocina, pedaleo con X, cámara alta y fachadas con fotos (28/12, 09:15)
- Botón de bocina en el televisor junto al QR (`#b-snd`): enciende o silencia (`sfx.mute`); reemplaza al aviso amarillo.
- Mando: el botón TURBO se dividió; abajo está «✕»: la fuerza de pedaleo (`inp.pw`, 0–1) sale de los toques por segundo (5–6 por segundo = máximo). Sin tocar se avanza lento (42 % de fuerza, 52 % de velocidad máxima). Teclado: tecla C.
- Cámara: más alta (2.95 m) y un poco más atrás, mirando más adelante, para ver el camino.
- Optimización de distancia y piezas fijas activada en todos los niveles gráficos (antes solo en bajo).
- Realismo de ciudad: fachadas con fotos reales (atlas `tex/ciudad.webp` de ambientCG, CC0) en Miraflores, Barrios Altos, Comas y laderas (`wallBox`, `withWall`, material `matF`); asfalto con foto (`tex/asfalto.webp`) en pistas de ciudad.
- 09:30: árbol de ciudad nuevo (copa irregular de 8 macizos deformados, ramas) y autos estacionados junto a la vereda en zonas urbanas (`auto_p`, fuera de la pista, sin choque).
- 10:15: veredas con foto de adoquín (`tex/vereda.webp`, peso `wt` en zonas calle/avenida/cerro), rocas nuevas (bloque irregular con grietas), copas de árbol más claras, autos con cabina inclinada.
- 10:40: sedán con silueta real (perfil lateral extruido, lunas oscuras, aros) para tráfico y estacionados; luz de atardecer en Miraflores y Cañón Rojo (sol bajo naranja `light`/`lightI`, relleno frío `amb`/`ambI`, sombras largas).
- 11:00: torres de Miraflores como edificios de concreto pintado con balcones corridos (celda 0 del atlas reprocesada + losas por piso); ladrillo de Comas en tono arcilla; arbustos con follaje; luz propia por pista (Costa Verde, Comas, Cordillera, Selva: sol más fuerte, relleno más frío); rivales a más de 9 m animan cada dos cuadros y a más de 26 m no proyectan sombra.
- Pendiente de realismo: modelos 3D reales de autos, palmeras, vegetación y rocas de montaña, luz; fachadas de estilo limeño.

## Recursos pendientes (no conseguidos todavía)
- **Ciclista humano con esqueleto (glTF/GLB, 8–15 mil triángulos, rig humanoide, texturas 1K–2K)** y **bici de descenso detallada (GLB)** con licencia para uso comercial. El modelo actual está hecho por código: es un paso intermedio, no el resultado final. Opciones a evaluar: Quaternius Universal Base Characters (CC0), Mixamo (requiere cuenta de Adobe del usuario), Sketchfab CC-BY (requiere cuenta).
- Árboles y rocas con más detalle (Poly Haven tiene modelos CC0), mapas de normales en el terreno (ya descargado `senda_n.webp`, sin usar), HDRI de cielo.

## Errores y límites detectados
- La cámara puede quedar dentro de otro corredor en la parrilla de salida.
- Textura estirada en paredes muy empinadas del relieve lejano (falta proyección triplanar).
- Pinos, cactus y rocas siguen siendo de baja resolución.
- No hay menú de opciones en el mando (la calidad se cambia con la tecla G o `?q=`).
- Decidido por el dueño (28/12): el tráfico imprudente de las pistas de Lima se mantiene.

## Próximas tareas
1. Medir en el televisor real y en pantalla dividida; ajustar calidades.
2. Conseguir e integrar el ciclista con esqueleto y animaciones mezcladas; partículas de polvo; derrape.
3. Árboles, rocas y público; puentes de madera en la Cordillera Blanca; atajos.
4. Perfiles de IA (agresivo, técnico, etc.), superficies con agarre distinto, sonido por superficie.
5. Aplicar el estándar al resto: Costa Verde, Barranco, SJL, Cusco, Huacachina, Arequipa.
