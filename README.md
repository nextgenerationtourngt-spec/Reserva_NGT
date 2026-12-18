# Reserva Next Generation Tour

Página rápida de reserva de experiencias de realidad mixta de **Next Generation Tour (NGT)**, pensada para enlazarse desde Instagram y redes sociales. Es un proyecto aparte de la web principal ([nextgenerationtour.es](https://nextgenerationtour.es/)): carga rápido, sin esperas, y se puede cambiar sin tocar el sitio inmersivo.

> La realidad es el principio, no el límite. Esto no es realidad virtual: sigues viendo tu espacio real, amplificado.

## Especificación aprobada (18 dic 2026)

- **Cuándo:** fines de semana, de 9:00 a 21:00 (huecos cada 30 minutos).
- **Experiencia:** 10–15 minutos.
- **Precio:** ≈ 15 € por persona.
- **Pago:** solo en efectivo.
- **Colores de marca:** azul celeste y morado.
- **Reserva:** un solo botón, «Confirma tu reserva», que abre WhatsApp Business (+34 677 16 46 68) con el mensaje ya escrito (día, hora, personas y total) para coordinar por ahí.
- **Punto de encuentro:** por anunciar; habrá varios puntos dentro de la zona que se decida (geografía aún sin decidir).

## Estructura

- `index.html` — página autocontenida (HTML, CSS y JS en un solo archivo, imagen de fondo incrustada). Sin dependencias de build.

## Despliegue previsto

Servir `index.html` como sitio estático, por ejemplo en un subdominio `reserva.nextgenerationtour.es` (GitHub Pages u otro hosting estático), y enlazarlo desde Instagram y desde la web principal. Aún sin desplegar: requiere la decisión de Steven sobre dominio y hosting.

## Pendientes

1. **Google Calendar real:** la página estática no escribe automáticamente en el calendario de NGT; eso requiere un pequeño backend seguro que cree el evento al confirmar. De momento la reserva llega por WhatsApp y se coordina ahí.
2. **Puntos de encuentro:** añadir el selector de punto cuando se decida la zona.
3. **Dominio y despliegue:** subdominio y hosting por decidir; después, enlace en la bio de Instagram.
4. **Disponibilidad real:** los huecos mostrados son del prototipo; en producción deben reflejar la capacidad real (2 Meta Quest 3) y las reservas ya confirmadas.
