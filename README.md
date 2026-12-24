# El Viajero Inteligente

Página que armé para pedirle a una IA un itinerario de viaje: cargás destino, cantidad de días, presupuesto e intereses, y te devuelve el plan día por día, listo para exportar a PDF.

## Cómo se usa

1. Abrí `index.html` en el navegador.
2. Completá destino, días (de 1 a 30), presupuesto (bajo, medio o alto) e intereses separados por comas.
3. Elegí el idioma del itinerario: español, inglés, francés, alemán o portugués.
4. Tocá "Generar Itinerario" y, cuando termine, "Exportar a PDF" si querés guardarlo.

## Cómo está hecho

- `index.html` con HTML, Tailwind por CDN y JavaScript.
- La página no llama directo al modelo: manda los datos a un servidor proxy mío en Render (`/api/viajes`), que es quien habla con la IA. Así la clave no queda en el navegador.
- El PDF se genera en el cliente con jsPDF, convirtiendo el itinerario a imagen.

## Estado

Depende de que mi proxy en Render esté despierto; en el plan gratuito puede tardar en responder la primera vez o directamente no estar. Sin ese servidor, la página carga pero no genera itinerarios. El resultado es una propuesta de la IA, no una reserva: precios, horarios y aperturas hay que confirmarlos aparte.
