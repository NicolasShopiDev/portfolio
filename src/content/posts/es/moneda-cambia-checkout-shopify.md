---
pair: moneda-cambia-checkout-shopify
title: "El carrito estaba en euros… ¿por qué cambió la moneda?"
seoTitle: "Por qué cambia la moneda en el checkout de Shopify"
description: "Reproduce el cambio de moneda en Shopify Markets y localiza si ocurre al introducir el destino de envío o al elegir cómo pagar."
keyword: moneda cambia checkout shopify
date: '2026-12-17'
tags: ['Shopify', 'Markets']
faq:
  - q: "¿Puede cambiar la moneda al escribir la dirección?"
    a: "Sí. Shopify documenta ese ajuste para productos físicos cuando aplican las restricciones de moneda local."
  - q: "¿Basta con cambiar el símbolo que muestra el tema?"
    a: "Comprueba la moneda del total final y la admitida por el método de pago. El símbolo de la ficha solo describe lo que muestra esa pantalla."
  - q: "¿Qué datos guardo para reproducirlo?"
    a: "País seleccionado, destino de envío, método de pago y moneda e importes antes y después del cambio."
cta:
  heading: "Revisar mis mercados"
  text: "Envíame el recorrido y la primera pantalla donde cambia el resultado."
  label: "Revisar mis mercados"
---

Si el checkout cambia de moneda, apunta el momento exacto. Si ocurre al introducir el destino de envío, revisa el mercado de ese país. Si coincide con la elección del método de pago, comprueba las condiciones de esa pasarela. Con «pasó de 45 a 60» todavía falta saber qué cambió.

## Sigue la moneda desde la ficha hasta el total

Usa un producto físico y una cesta pequeña. Registra el país seleccionado, el importe del producto y el código de moneda. Escribe EUR, USD o CAD. Un símbolo de dólar suelto da para una magnífica discusión y para muy poco diagnóstico.

A continuación, apunta el total antes y después de escribir la dirección. Guarda el importe de los artículos y el transporte por separado. Si cambia el total, compara primero la moneda de ambos importes y después localiza la línea que se movió.

## Cambia solo el destino

En un ejemplo hipotético, un comprador navega por el mercado de España en EUR y envía un regalo a Estados Unidos. Supón que la tienda vende en USD en ese mercado y que se aplican las restricciones de moneda local. Shopify documenta que, con Shopify Payments o Adyen y acceso al checkout de una página, el destino puede hacer que el pedido pase a las condiciones de su mercado. Un precio fijo configurado allí también puede entrar en juego. La restricción descrita requiere productos físicos con dirección de envío. [Restricciones de moneda local en el checkout](https://help.shopify.com/en/manual/international/pricing/checkout-restrictions).

Prueba primero un destino que coincida con el país mostrado en la tienda. Repite con otro destino admitido y conserva producto y cantidad. Si solo cambia al entrar en el segundo país, ya tienes una hipótesis comprobable. Revisa si el mercado aplica una moneda propia y qué precio tiene configurado para esa referencia.

## Repite con el método de pago real

Conserva el destino y el mercado, y comprueba el importe final al seleccionar el método que utilizó el cliente. Shopify distingue entre la moneda que se muestra y la que admite el procesador. Su documentación indica que una pasarela distinta de Shopify Payments o Adyen cobra en la moneda predeterminada de la tienda. Revisa también las condiciones del método específico dentro de la configuración que usas. [Pagos para mercados internacionales](https://help.shopify.com/en/manual/international/payments).

Haz la primera comparación antes de confirmar un pago. Si necesitas verificar un cargo, prepara una prueba controlada. Para reproducir la incidencia suele bastar con guardar las pantallas anteriores.

## Deja una comparación que otro pueda repetir

- **Contexto** — País seleccionado, destino y método de pago.
- **Importes** — Precio de producto y transporte con código de moneda.
- **Cambio** — Primera pantalla donde difieren las dos pruebas.
- **Expectativa** — Mercado y moneda que el comprador debía ver al enviar a ese destino.

Si cambia el transporte con la misma moneda, investiga la tarifa y la zona de envío como problema propio. Si cambian moneda y precio de los artículos, revisa el mercado antes de retocar el selector del tema. Con esas dos capturas podrás explicar al cliente qué cambió y dónde se decidió.

Si gestionas varios países y el comprador llega al pago con otra moneda de la esperada, tráeme una comparación de dos destinos. Podemos revisar el recorrido desde el selector hasta el método de pago. [Shopify Markets e internacionalización](/servicios/shopify-markets/).

Fuentes revisadas en diciembre de 2026. Ejemplo y pruebas hipotéticos.
