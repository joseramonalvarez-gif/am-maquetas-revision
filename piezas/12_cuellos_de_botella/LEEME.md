# Masterclass de Cuellos de Botella

Todo lo de la masterclass grabada de Antonio Molina: las páginas, el correo de confirmación y el material.

## Para verlo

- Landing: https://joseramonalvarez-gif.github.io/am-maquetas-revision/piezas/12_cuellos_de_botella/landing_cuellos-de-botella_AMURAI_v1.0.html
- Pedido: https://joseramonalvarez-gif.github.io/am-maquetas-revision/piezas/12_cuellos_de_botella/pedido_cuellos-de-botella_AMURAI_v1.0.html
- Gracias: https://joseramonalvarez-gif.github.io/am-maquetas-revision/piezas/12_cuellos_de_botella/gracias_cuellos-de-botella_AMURAI_v1.0.html

El botón del pedido lleva al pago real de Stripe, de 100 €.

## Qué hay en la carpeta

| Carpeta o fichero | Qué es |
|---|---|
| `produccion/` | Las tres páginas listas para publicar, con las rutas de amurai.es |
| `correo-de-confirmacion.md` | El texto del correo que recibe el comprador |
| `material/masterclass-cuellos-de-botella_documento.pdf` | El documento en PDF. Lo recibe el comprador |
| `material/audio-extra_dani-marin_el-cerebro-y-el-miedo.mp3` | El audio extra. Lo recibe el comprador. No se anuncia en la landing ni en el pedido |
| `material/diapositivas/` | Las diapositivas, solo para vosotros |

El vídeo va aparte, en Bunny.

## Al publicar

1. Las tres páginas se publican a la vez: `/masterclass-cuellos-de-botella/`, `/masterclass-cuellos-de-botella/pedido/` y `/masterclass-cuellos-de-botella/gracias/`. Stripe devuelve a la de gracias.
2. La landing se indexa. El pedido y la de gracias, no: ya llevan su «noindex».
3. El pedido se registra con el código F18 y usa `/assets/js/amurai-formularios.js`, como el de la Masterclass de Precios.
4. Las cookies y la analítica, como en el resto de amurai.es.
