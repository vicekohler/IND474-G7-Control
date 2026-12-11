# Presupuesto estimado (CLP)

Costo de materiales de **un control** a precio de mercado, **sin envío** y sin mano de obra.
Parte de los componentes los facilitó la UAI; aquí se valoran igual a precio de mercado.
Dólar de referencia: ≈ $1.025 CLP (diciembre 2026).

| Componente | Para qué | Cantidad | Precio | Referencia |
|---|---|---|---|---|
| Waveshare RP2350-Plus (con pines) | Microcontrolador | 1 | $7.200 | Waveshare, US$6,99 |
| Pantalla TFT 1,3" ST7789 240×240 | Muestra el modo | 1 | $4.300 | eBay, US$4,17 |
| PCB D4.4 (JLCPCB) | Conecta todo | 1 | $1.700 | Cotización JLCPCB: 5 placas (mínimo) por US$8,30 ≈ $8.500; 125×70 mm, 2 capas, FR-4 1,6 mm, HASL |
| Joystick KY-023 | Movimiento | 1 | $2.490 | Mercado Libre Chile |
| Pulsadores 12×12 + capuchones, MENU 6×6 | Cruceta, A, B y MENU | 7 | $2.490 | Mechatronicstore, kit de 25 a $2.090 + MENU |
| Zócalos, condensadores y tornillos M3 | Montaje | kit | $3.500 | Tornillos M3 a $1.290; resto estimado |
| PLA blanco y negro | Carcasa | ~250 g | $3.500 | Rollo de 1 kg a ~$13.000 |
| **Total materiales** | | | **$25.180** | |
| **Con 20 % de reserva** | | | **≈ $30.200** | |

Notas:
- Sin envío. Como referencia, el envío de la PCB a Chile por DHL Express cotizó US$41,58, más que las 5 placas.
- JLCPCB vende un mínimo de 5 placas (≈ $8.500); el control usa una, así que se cuenta ≈ $1.700 por control.
- Desglose por componente en [`BOM_D4.4.csv`](BOM_D4.4.csv).
