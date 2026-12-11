# Experiencia de uso

## Perfil de usuario

Estudiante universitario de 20 a 25 años que juega juegos 2D y retro en su notebook, en ratos de 15 a 30 minutos. Prefiere control a teclado y quiere enchufar y jugar, sin drivers. Mano adulta de palma completa (18 a 20 cm en la prueba).

| Necesidad | Requisito | Valor | Estado |
|---|---|---|---|
| Agarre cómodo | Sección del grip en la raíz | 41 × 31 mm | ✅ impreso y armado · ✅ 5/5 no sueltan el grip |
| Funcional | Reconocido sin drivers y modo visible en pantalla | Gamepad HID + modo teclado; modo y «CENTRO OK» en pantalla | ✅ 5/5 cambiaron de modo y recalibraron |
| Alcance | Distancia del pulgar a cruceta y A/B | ≤ 44,5 mm (radio cómodo del pulgar) | ✅ 5/5 llegan a todo sin soltar |

El joystick al centro lo fijó la PCB D4.4: queda fuera del radio cómodo del pulgar. En una v2 va en otra PCB.

## Prueba con 5 personas

**Participantes:** 5 personas fuera del grupo, con manos de 18 a 20 cm. Guillermo les pasó el control y anotó los resultados.

| Tarea | Qué se hace | Cómo se mide | Qué esperamos |
|---|---|---|---|
| T1 SuperTux | Jugar 1 minuto en modo gamepad | Si suelta el control o se equivoca de botón | Juega sin soltar los grips |
| T2 Cambio de modo | Pasar a teclado (MENU+B) y recalibrar (MENU+A) | Si lo logra y cuánto se demora | Lo hace en pocos segundos, guiado por la pantalla |
| T3 Dino | Jugar al dinosaurio de Chrome en modo teclado | Metros alcanzados y número de intentos | 300 m o más en máximo 3 intentos |

Datos por persona en [`planilla_prueba_usuarios.csv`](planilla_prueba_usuarios.csv).

## Resultados

| Persona | Mano | Dino (mejor) | Intento | Meta 300 m |
|---|---|---|---|---|
| P1 | 18 cm | 290 m | 3 | ⚠️ no |
| P2 | 20 cm | 521 m | 2 | ✅ |
| P3 | 18 cm | 649 m | 1 | ✅ |
| P4 | 20 cm | 764 m | 3 | ✅ |
| P5 | 19 cm | 362 m | 3 | ✅ |

- **SuperTux:** 5 de 5 jugaron 1 minuto sin soltar el control.
- **Cambio de modo y recalibración:** 5 de 5, en unos 2 segundos.
- **Dino:** 4 de 5 pasaron los 300 m (de 362 a 764 m). P1 llegó a 290 m en el tercer intento.

## Hallazgos (según Norman)

- **Visceral:** «se siente cómodo, no se resbala y es innovador».
- **Conductual:** cambiar de modo fue fácil (5 de 5). Quien no llegó a 300 m dijo que siempre le ha ido mal en ese juego, así que no lo atribuimos al control.
- **Ergonomía:** nadie soltó los grips, pero el joystick cuesta en movimientos rápidos: queda lejos del pulgar. Confirma lo que ya mostraban los requisitos y es la primera mejora para una v2.

Al armar el prototipo, además: el MENU quedó corto, el botón A se suelta a ratos por una soldadura y el stick quedó montado girado (corregido en el firmware v1.3).

## Cambios aplicados (antes → ahora)

| Cambio | Antes | Ahora |
|---|---|---|
| Grips unificados | Patas a otra altura que la cara de botones | Un solo movimiento desde la cara superior |
| Joystick con cúpula | Perilla 22 mm sobre la cara, mecanismo visible | Cúpula que tapa el mecanismo |
| Cierre | M3 con tuerca cautiva | Clips + tornillos M3, sin tuercas |
| BOOT y RESET | Había que abrir la carcasa | Se presionan con una aguja, sin abrir |
| Firmware v1.3 | El stick, montado girado, se movía al revés | Polaridad invertida |

## Versión 2

- **MENU** 1 mm más alto, para que no quede corto.
- **Joystick** dentro del radio del pulgar (requiere una PCB nueva).
- **Conector fijo** en vez de cables Dupont, para evitar el falso contacto.
- **XInput**: que se presente como control de Xbox, sin mapear botones en los juegos.
