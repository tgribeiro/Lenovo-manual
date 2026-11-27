# Taller Legion 5 Pro

App web interactiva en 3D para desarmar y reparar una **Lenovo Legion 5 Pro 16ACH6H** (Gen 6, MT 82JQ / 82JS / 82JD / 82JF).

Los procedimientos, el orden de los pasos y las medidas de los tornillos vienen del
[Hardware Maintenance Manual oficial de Lenovo](https://download.lenovo.com/Consumer/mobiles_pub/lenovo_legion_5_pro_16_hmm.pdf), capítulo 4.

## Qué incluye

- **Modelo 3D a escala** (356 × 264 × 26,9 mm) que puedes girar y ampliar, con el diseño de la Gen 6: pantalla 16:10 abierta con la pestaña de la cámara, teclado completo con teclado numérico en distribución latinoamericana (con Ñ) y retroiluminación, touchpad de cristal, botón de encendido iluminado y tira trasera de puertos.
- **Por dentro:** tapa con rejillas, placa madre, módulo térmico con dos ventiladores y heatpipes, RAM, SSD con sus placas disipadoras, Wi-Fi, batería, pila CMOS, altavoces, placa de E/S, soporte DC-in y cable del touchpad.
- **Desarme completo hasta el teclado:** tira trasera, módulo de pantalla y placa madre, hasta dejar sola la cubierta superior con el teclado (en Lenovo es una sola pieza). La laptop se voltea sola cuando el manual dice «Turn over the computer».
- **Retiro paso a paso de cada pieza** según el manual. Los tornillos de cada paso parpadean, y al tocarlos se desenroscan mostrando su largo real.
- **Dependencias reales:** por ejemplo, la batería pide retirar antes el conector, la placa y el SSD derecho, igual que el manual.
- **Bandeja de tornillos** agrupada por medida (M2 × L12.5, M2 × L4, M2 × L4.5, M2 × L2.0, M2.5 × L7).
- **Rayos X, etiquetas y vistas de cámara.** Cada pieza se puede volver a instalar.

## Tu laptop real (escaneo 3D)

Puedes escanear tu laptop con el celular (Polycam, Scaniverse o RealityScan) y cargar el `.glb` en el panel «Tu laptop real». La app la muestra tal cual es por fuera, ajustada a 356 mm de ancho, y pasa al modelo de piezas cuando empiezas a desarmarla. Ver [`modelos/README.md`](modelos/README.md).

## Uso

Abre `index.html` en un navegador con WebGL. Necesita conexión para cargar three.js desde un CDN.

> El modelo es una reconstrucción a partir de las figuras del manual. Confirma cada paso con el PDF.
