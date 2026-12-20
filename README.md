# Nutrierk · Landing page

Landing page para **Nutrierk** (Healthy Nutrition & Vitality), un emprendimiento peruano de bolsitas de fruta y verdura listas para licuar y shots 100% naturales.

🔗 **Sitio en vivo:** https://nutrierk.netlify.app

![Vista previa](img/og.jpg)

## Qué incluye

- **Packs** de 7, 15, 21 y 28 unidades, con armador de **pack combinado**: el cliente elige tamaño y sabores, y el pedido se envía ya redactado por **WhatsApp**.
- **7 sabores** de bebidas funcionales y **3 shots**, con flyers ampliables.
- **Sección de videos** tipo reels: se reproducen sin sonido al aparecer en pantalla, con botón para activar el audio.
- Botón flotante de WhatsApp, preguntas frecuentes y vista previa para compartir en redes (Open Graph).
- Preparado para links de pago **Izipay** (se activan desde `CONFIG.izipay`).
- Diseño responsive, animaciones suaves y respeto a `prefers-reduced-motion`.

## Tecnología

HTML, CSS y JavaScript sin frameworks ni dependencias. Tipografías Clash Grotesk (Fontshare) y Jost (Google Fonts). Desplegado en Netlify.

## Configuración

Al inicio del `<script>` en `index.html`:

```js
const CONFIG = {
  whatsapp: "51916404695",
  instagram: "nutri_erk",
  izipay: { 7: "", 15: "", 21: "", 28: "" } // links de pago por pack
};
```

Los sabores, colores e imágenes se editan en las listas `BAGS`, `SHOTS` y `PACKS`.

## Créditos

Diseño y desarrollo: [Shirley Ortiz](https://github.com/KimShirley33). Marca, fotos y videos: Nutrierk.
