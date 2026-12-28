# ANDES PERÚ – Créditos y licencias

## Música

| Pieza | Intérpretes | Grabación | Compositor | Fuente |
|---|---|---|---|---|
| El cóndor pasa | Orquesta del Zoológico (Lima) | Victor 69903, matriz G-2295, 27/08/1917, Lima | Daniel Alomía Robles (1871–1942) | Discography of American Historical Recordings, UC Santa Barbara Library: https://adp.library.ucsb.edu/index.php/objects/detail/43983/Victor_69903 |
| Huayno peruano | Victor Orchestra | Victor 69903, matriz B-21076, 12/11/1917 | No identificado (tema tradicional) | La misma ficha |

- **Grabaciones:** en Estados Unidos, las grabaciones publicadas antes de 1923 están en dominio público desde el 1/1/2022 (Music Modernization Act). La Biblioteca de la UCSB declara que sus digitalizaciones anteriores a 1923 pueden descargarse y usarse libremente: https://adp.library.ucsb.edu/index.php/resources/detail/460 . En el Perú, los fonogramas se protegen 70 años desde su publicación (D. Leg. 822).
- **Composición de "El cóndor pasa":** en el Perú está en dominio público desde el 1/1/2013 (70 años tras la muerte del autor, D. Leg. 822). Además es Patrimonio Cultural de la Nación (2004); hay que respetar el derecho moral: nombrar siempre al autor y no deformar la obra.
- **Pendiente si el juego se publica fuera del Perú:** en Estados Unidos hubo una edición registrada en 1933 (Edward B. Marks Music Corp.), que allí podría seguir protegida hasta fines de 2028. Conviene confirmarlo con un abogado antes de publicar en tiendas de otros países.
- Los archivos se limpiaron (ruido de aguja, volumen) y se convirtieron a MP3 mono de 64 kbps. Los originales están en `Descargas` con los nombres `andesperu_condor_pasa_1917.mp3` y `andesperu_huayno_peruano_1917.mp3`.
- La base rítmica de las carreras y todos los efectos se generan por código (obra propia).

## Texturas de terreno

| Archivo | Recurso original | Autor | Licencia |
|---|---|---|---|
| `tex/senda.webp` | rocky_trail | Poly Haven | CC0 |
| `tex/pasto.webp` | aerial_grass_rock | Poly Haven | CC0 |
| `tex/nieve.webp` | snow_02 | Poly Haven | CC0 |
| `tex/roca.webp` | cliff_side | Poly Haven | CC0 |

Fuente y licencia: https://polyhaven.com/license (todo el catálogo es CC0, uso comercial libre). Se redujeron a 1024 px y se convirtieron a mapas de detalle en WebP.

## Modelo del ciclista

| Archivo | Recurso original | Autor | Licencia |
|---|---|---|---|
| `modelos/ciclista.glb` | Universal Base Characters (versión Standard), modelo Superhero_Male_FullBody | Quaternius | CC0 |

Fuente: https://quaternius.itch.io/universal-base-characters ("Free to use in personal, educational and commercial projects. CC0 License"). Se quitaron texturas y mallas de cara, y se simplificó a unos 6 300 triángulos. La ropa se pinta por zonas del esqueleto; casco, zapatillas, dorsal y bicicleta son obra propia.

## Armas (premios en la pista)

| Archivos | Recurso original | Autor | Licencia |
|---|---|---|---|
| `a_subfusil.glb`, `a_franco.glb`, `a_pistola.glb` | Free Classic Weapons Pack | Stein Games (stein-indie.itch.io) | CC0 |
| `a_fusil.glb`, `a_escopeta.glb` | Free CC0 Guns & Explosives Pack | 3dmodelscc0 (itch.io) | CC0 |

Son los mismos modelos convertidos para PIUM.

## Código y gráficos

- Juego, pistas, personajes, vehículos y edificios: obra propia, generados por código.
- Bibliotecas: three.js (MIT), qrcode-generator (MIT), @supabase/supabase-js (MIT).

Esto es información general, no asesoría legal.

## Texturas de ciudad (fachadas, ladrillo, tarrajeo y asfalto)
- Fuente: ambientCG (https://ambientcg.com), licencia **CC0 1.0** (dominio público, uso comercial permitido, sin atribución obligatoria).
- Materiales usados: `Facade018A`, `Facade019A`, `Bricks097`, `PaintedPlaster017` (atlas `tex/ciudad.webp`) `Asphalt031` (`tex/asfalto.webp`) y `PavingStones152` (`tex/vereda.webp`). Descargados el 28/12/2026 en 1K-JPG y reducidos.
