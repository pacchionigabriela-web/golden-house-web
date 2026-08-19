# Golden House — Eventos & Espectáculos

Landing page de Golden House, empresa de organización y producción de eventos
en Arequipa, Perú.

## Qué es

Un sitio estático de un solo archivo (`index.html`) con todo el CSS y el
JavaScript incluidos. No necesita compilación ni dependencias: se publica tal
cual está.

## Estructura

```
index.html              La página completa
imagenes/
  logo.jpg              Logo de la marca
  banner.jpg            Banner horizontal
  salon-1.jpg           Fotos del local
  salon-2.jpg
  servicios/            Fotos de cada tipo de evento
```

## Cómo cambiar las fotos de los servicios

Al final de `index.html`, en el bloque `GALERIAS`, cada servicio tiene su lista
de fotos. El orden de la lista es el orden en que aparecen:

```js
bodas: { titulo: 'Bodas', fotos: ['boda-7.jpg', 'boda-2.jpg'] },
```

Los archivos van en `imagenes/servicios/`, con nombres sin espacios ni tildes.

## Ver el sitio en la computadora

Basta con abrir `index.html` con doble clic.

## Publicación

Desplegado en Vercel. Cada cambio que se suba a la rama `main` se publica
automáticamente.

## Datos de contacto publicados

- WhatsApp: +51 980 706 043
- Dirección: Calle Sabandía, Majes, Arequipa (frente a la empresa Laive)
- Instagram / TikTok: @goldenhouse_eventos
