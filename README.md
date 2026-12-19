# Reserva Next Generation Tour (captación de interés)

Página rápida de captación de interés para las experiencias de realidad mixta de **Next Generation Tour (NGT)**, pensada para enlazarse desde Instagram y redes sociales. Es un proyecto aparte de la web principal ([nextgenerationtour.es](https://nextgenerationtour.es/)): carga rápido, sin esperas, y se puede cambiar sin tocar el sitio inmersivo.

> La realidad es el principio, no el límite. Esto no es realidad virtual: sigues viendo tu espacio real, amplificado.

## Estado temporal (19 dic 2026): «Avísame cuando abra»

La geografía de lanzamiento sigue sin decidir y el punto de encuentro está por anunciar, así que la página **no promete reservas**: el botón principal es «Avísame cuando abra» y abre WhatsApp Business (+34 677 16 46 68) con un mensaje de interés ya escrito (incluye día, hora y personas preferidos, sin compromiso). El panel dice «Abrimos pronto» y matiza horario, precio y pago como «cuando abramos».

**Cómo revertir a reserva** cuando se decida la geografía: restaurar la versión de reserva desde la rama `respaldo-antes-avisar-apertura-19dic` (commit `980811d`), o reaplicar sus textos: botón «Confirma tu reserva», mensaje «Hola, he reservado… ¿Me confirmas la reserva?» y panel «Reserva en menos de un minuto».

## Especificación aprobada (18 dic 2026)

- **Cuándo:** fines de semana, de 9:00 a 21:00 (huecos cada 30 minutos).
- **Experiencia:** 10–15 minutos.
- **Precio:** ≈ 15 € por persona.
- **Pago:** solo en efectivo.
- **Colores de marca:** azul celeste y morado.
- **Reserva (cuando abra):** un solo botón, «Confirma tu reserva», que abre WhatsApp Business (+34 677 16 46 68) con el mensaje ya escrito (día, hora, personas y total) para coordinar por ahí. Hasta entonces rige el estado temporal de arriba.
- **Punto de encuentro:** por anunciar; habrá varios puntos dentro de la zona que se decida (geografía aún sin decidir).

## Estructura

- `index.html` — página autocontenida (HTML, CSS y JS en un solo archivo, imagen de fondo incrustada). Sin dependencias de build.

## Despliegue previsto

Publicado en GitHub Pages: https://nextgenerationtourngt-spec.github.io/Reserva_NGT/ (rama `main`, raíz). Subdominio `reserva.nextgenerationtour.es` pendiente de DNS cuando Steven quiera.

## Pendientes

1. **Google Calendar real:** la página estática no escribe automáticamente en el calendario de NGT; eso requiere un pequeño backend seguro que cree el evento al confirmar. De momento la reserva llega por WhatsApp y se coordina ahí.
2. **Puntos de encuentro:** añadir el selector de punto cuando se decida la zona.
3. **Dominio y despliegue:** subdominio y hosting por decidir; después, enlace en la bio de Instagram.
4. **Disponibilidad real:** los huecos mostrados son del prototipo; en producción deben reflejar la capacidad real (2 Meta Quest 3) y las reservas ya confirmadas.
