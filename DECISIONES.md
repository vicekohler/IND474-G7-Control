# Decisiones de diseño

Registro de las decisiones del Control G7 y de lo que cambió desde la propuesta (presentación de la semana 8). Cada decisión indica por qué se tomó y cómo se va a verificar.

## Plataforma y funcionamiento

| # | Decisión | Antes | Por qué | Verificación |
|---|---|---|---|---|
| D1 | **Gamepad HID estándar + modo teclado** | Teclado para MakeCode Arcade | El profesor pidió que el control sirva para juegos de PC en general. El gamepad HID no necesita drivers; el modo teclado cubre juegos que no aceptan gamepad. | ✅ gamepad-tester, SuperTux 0.7.0, dinosaurio de Chrome |
| D2 | **Pantalla ST7789 1,3"** en vez de LED RGB | LED RGB (amarillo/verde) | Con dos modos y recalibración, un LED no alcanzaba para mostrar el estado. | ✅ muestra modo, stick, botones y "CENTRO OK" |
| D3 | Cambio de modo con **MENU + B 1,5 s**, guardado en EEPROM | — | Evita cambios accidentales y no requiere un botón extra. | ✅ 5 de 5 personas lo hicieron en unos 2 s |
| D4 | Recalibración con **MENU + A 1,5 s** | MENU + clic del stick | Misma lógica que el cambio de modo: dos botones firmes y una confirmación en pantalla. | ✅ 5 de 5 personas recalibraron en unos 2 s |
| D5 | Antirrebote por botón: 20 ms; MENU 40 ms; JOY 30 ms | — | MENU rebotó hasta 31,7 ms al soltarlo (prueba 4). | ✅ `firmware/pruebas/prueba_4_rebote` |
| D6 | Pantalla en el núcleo 1, USB en el núcleo 0 a 1 kHz | — | El dibujo nunca retrasa el envío por USB. | ✅ |

**Limitación conocida:** al ser HID genérico, algunos juegos piden mapear los botones la primera vez. XInput queda como mejora futura.

## Electrónica (PCB D4.4)

| # | Decisión | Por qué |
|---|---|---|
| E1 | Montaje 100 % THT, soldado a mano | Requisito del curso (revisión 2 del profesor). |
| E2 | RP2350-Plus **soldado directo** por la cara trasera, sin zócalos | Más delgado y sin contactos sueltos. Primero se soldó por la cara equivocada y se corrigió (ver `hardware/CAMBIOS_DESDE_D4.4.md`). |
| E3 | Joystick al centro, bajo la pantalla | Lo fijó la PCB rectangular D4.4. Queda fuera del radio cómodo del pulgar (44,5 mm); en la prueba con 5 personas se notó en movimientos rápidos. Primera mejora para una v2. |

## Carcasa v6

| # | Decisión | Propuesta (sem 8) | Por qué | Verificación |
|---|---|---|---|---|
| C1 | **Pared sólida de 2,4 mm** (6 perímetros, sin relleno) | 3,2–3,6 mm | El primer control se deformó en la A1. Hipótesis: el problema eran las caras planas grandes, no el espesor; v6 es redondeada y sin caras planas grandes. | ✅ el control impreso no se deformó |
| C2 | **Partición tipo concha:** la PCB queda apretada entre 4 postes de la tapa y 4 torres de la base; base a presión con 6 clips y un faldón interior (ver C10) | M3 con tuerca cautiva | En el primer control los insertos y tornillos no ajustaron. Los agujeros de la PCB son M3 (Ø3,2). | ✅ impresa y armada |
| C3 | **184 × 137 × 52 mm** con grips tipo DualSense que nacen de la cara superior | 165 × 110 × 43 mm | Agarre de palma completa; un solo movimiento entre grips y cara de botones. Cabe en la cama de 256 mm de la Bambu A1. | ✅ prueba con 5 personas (manos de 18 a 20 cm): ninguna soltó los grips |
| C4 | Perilla del joystick con **cúpula** que tapa el mecanismo | Perilla estándar del KY-023 | La original quedaba 22 mm sobre la cara y dejaba el mecanismo a la vista. Sin choques hasta 30°. | ✅ verificado en CAD |
| C5 | Capuchones impresos **huecos con nervios**; MENU macizo | — | Menos material sin perder rigidez; MENU es chico y se imprime mejor macizo. | ⏳ impresión |
| C6 | Agujeros de aguja para **BOOT y RESET**, con su nombre grabado en la base | — | Reprogramar sin abrir la carcasa. BOOT es el del lado de A/B y RESET el del lado de la cruceta (confirmado en el módulo real). | ✅ grabado 0,4 mm |
| C8 | **Partición que sigue la geometría del grip** (24/11, feedback del profesor) | Plano z = 0 en toda la carcasa | Con el plano, cada grip quedaba como un tubo profundo que necesitaba soporte interior. Ahora la unión baja por la línea media de cada grip hasta la punta; cada mitad es una cáscara abierta. En el cuerpo sigue en z = 0. | ✅ CAD: tapa y base de 1 cuerpo cada una, sin interferencia |
| C9 | **2 pasadores de alineación por grip** (Ø3 × 4 mm en la tapa, agujero Ø3,3 en la base, torres Ø7) | — | En los grips la unión ya no es plana y el faldón no calzaba; sin guía podía quedar un escalón donde va la palma. | ⏳ impresión |
| C10 | **Fijaciones con solo 6 tornillos** (30/11) | Tornillos en todo | No había tornillos M2. La PCB (agujeros Ø3,2) queda apretada entre tapa y base: 2 esquinas con pasador impreso Ø3,0 y 2 esquinas con **M3×10** desde abajo, que además son el respaldo de los clips. Pantalla sin tornillos: apretada entre el zócalo J4 y el rebaje de la tapa, con separadores impresos de 12,5 mm con pasadores Ø1,9 en los agujeros H5–H8. Joystick con **4 × M3** en torres Ø7. En total, **6 tornillos M3**. | ✅ armado |
| C11 | **Pantalla a 12,5 mm** sobre la PCB (medida real 12,4 con pie de metro) | 10,5 mm en el CAD | El zócalo J4 y los pines dejan la placa más alta. Rebaje en la tapa con techo a z 14,0 (piel de 0,8 mm) y ventana del tamaño del vidrio. Separadores 0,1 mm más altos, para lijar si sobra. | ✅ CAD sin interferencias |
| C12 | **Revisión final antes de imprimir** (30/11) | — | Una sola impresión, sin probeta: (1) agujeros de capuchones Ø13,6 → **Ø13,8** y encaje del vástago 3,95 → **4,05**; (2) **3 topes aplastables de 0,35 mm** en cada torre de la base, para que la PCB no quede forzada si la impresión sale alta; (3) **marco de 1,2 mm** alrededor de la ventana: el vidrio queda 0,4 mm bajo el borde; (4) **2 abrazaderas** en el grip derecho (mitad tapa) para guardar el cable del joystick. Clips revisados sin cambios: brazo libre ≈ 11 mm, enganche 0,6 mm → deformación ≈ 0,9 %, dentro de lo que aguanta el PLA. | ✅ CAD sin interferencias |
| C13 | **Bisel de 0,4 mm** en los agujeros de la cara (capuchones y MENU) | — | La primera capa se ensancha (pata de elefante) y achica los agujeros justo en el borde. | ✅ CAD |
| C14 | **Anillo del joystick como pieza aparte** (encaje con labio 0,75 × 1,5 mm en ranura de la tapa, + pegamento) y sin marco en la pantalla | Anillo de 5,5 mm pegado a la tapa | Con el anillo integrado la tapa no apoyaba plana boca abajo y la cara visible necesitaba soportes. Ahora la cara es plana y se imprime lisa; el anillo se ve igual. | ✅ CAD sin interferencias |
| C15 | **Reborde de Ø16,4 en los capuchones**, bajo la tapa, con cara a 45° | Capuchones de Ø13 sin reborde | El capuchón pasaba por su agujero de Ø13,8 y solo lo sujetaba el roce con el vástago: boca abajo se podía caer. Medidas reales confirmadas: pulsador 12×12 a 7,4–7,5 mm sobre la PCB y MENU a 6 mm, iguales al CAD. | ✅ CAD sin interferencias |
| C7 | USB-C arriba al centro, ventana 13,5 × 7,5 con bisel | — | Enchufe medido de 12,1 × 6,4 mm; el cable sale hacia el PC. | ⏳ probeta |

### Holguras finales (las del control impreso, ver C12 y C15)

| Elemento | Pieza real | Agujero / encaje |
|---|---|---|
| Capuchón | Ø13 | Ø13,8, con reborde de Ø16,4 que lo retiene |
| Vástago del pulsador | 3,8 | 4,05 |
| Enchufe USB-C | 12,1 × 6,4 | 13,5 × 7,5 |
| Pantalla | 12,4 de alto (medida real) | separadores de 12,5 |

### CMF

- **Material:** PLA, impreso en la Bambu A1 del laboratorio DEC, pared de 2,4 mm.
- **Color:** blanco y negro.
- **Acabado:** cara de botones contra la cama para que quede lisa, sin soportes.
- **Rams:** útil (solo los controles que el juego usa), comprensible (la pantalla dice el modo) y honesto (sin adornos, dos colores).
- Muestra del material y de los capuchones en la presentación.
