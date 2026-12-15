---
pair: ocultar-precios-shopify-b2b
title: 'Ocultar precios en Shopify a quien no tiene cuenta B2B: por qué el CSS no basta'
seoTitle: 'Ocultar precios en Shopify a visitantes: por qué el CSS no basta'
description: 'Esconder el precio con CSS o Liquid solo lo tapa a la vista. Dónde sigue apareciendo el precio en Shopify y cómo plantear un catálogo B2B que no lo publique.'
keyword: 'ocultar precios shopify'
date: '2026-12-15'
draft: true
tags: ['Shopify B2B', 'Liquid', 'SEO técnico']
related: ['shopify-b2b-sin-plus', 'auditar-javascript-apps-shopify']
faq:
  - q: '¿Se pueden ocultar los precios en Shopify a quien no ha iniciado sesión?'
    a: 'A la vista, sí: con Liquid, comprobando si el cliente es B2B, o con una app. Del todo, solo si el precio que quieres proteger no está en el catálogo público. Lo que Shopify solo enseña a clientes B2B con sesión iniciada son los precios de catálogo B2B, los productos exclusivos y el contenido B2B exclusivo.'
  - q: '¿Ocultar el precio con CSS lo quita del código fuente?'
    a: 'No. `display: none` solo lo esconde en pantalla. El precio sigue en el HTML, en los datos estructurados del tema y en los endpoints que lee el propio tema, y cualquier rastreador o scraper lo ve igual.'
  - q: '¿Qué hace el ajuste "Restrict access to B2B customers only"?'
    a: 'En una tienda B2B dedicada, impide que navegue quien no sea cliente B2B registrado y con sesión. No redirige a todos los visitantes a un inicio de sesión, y con él activado los posibles clientes no pueden solicitar acceso desde las solicitudes de cuenta de empresa. Es una decisión de modelo de negocio, no un parche para el precio.'
  - q: '¿Puede Google mostrar mis precios mayoristas?'
    a: 'Solo si están en una página pública. Si el precio mayorista vive en un catálogo B2B, no es el precio que ve un visitante anónimo. Si lo pusiste como precio de variante, es público y Google puede leerlo en el HTML o en los datos estructurados.'
cta:
  heading: '¿Tus precios mayoristas son de verdad privados?'
  text: 'Reviso qué publica tu tienda a un visitante anónimo, de la ficha al JSON, y te dejo un modelo de catálogo B2B donde el precio mayorista no llegue a quien no debe. Cuéntame cómo tienes montados los precios hoy.'
  label: 'Cuéntame tu caso'
---

Con CSS o con Liquid solo lo tapas a la vista: el precio sigue viajando en el HTML y en los datos que lee el tema, así que cualquier rastreador lo ve. Para que un precio mayorista sea privado de verdad, no tiene que estar en el catálogo público, y eso se decide en cómo modelas los precios, no en cómo maquetas la tarjeta de producto.

Esta pregunta aparece cada pocas semanas en el foro de Shopify. En abril de 2026, [un usuario preguntaba cómo ocultar todos los precios a invitados](https://community.shopify.com/t/how-do-i-hide-prices-of-products-in-my-shopify-shop-so-that-guests-cannot-see-them/607556) y recibió dos veces el mismo fragmento de Liquid. Un mes después, [otro mostraba que sus precios B2B aparecían en el código fuente para visitantes no autenticados](https://community.shopify.com/t/shopify-exposing-gated-b2b-pricing-to-google/622359), dentro de un bloque de analítica de Shopify. Ese segundo hilo sigue sin solución a día de hoy.

## ¿Qué consigue realmente un `display: none`?

Esconder el precio en pantalla y nada más. Es útil para la experiencia (el visitante no ve una cifra que no le corresponde), pero no protege nada, porque el precio ya viajó hasta el navegador.

En el hilo de abril, una de las respuestas lo dice claro: el CSS no basta, porque bots e inspeccionar el código siguen mostrando el precio. Y añade dos cosas que casi todo el mundo olvida: ocultar también el botón de compra (si el invitado puede añadir el producto, verá el precio en el checkout) y quitar el precio de los datos estructurados JSON-LD del tema.

Piensa en cuatro capas, de la más superficial a la más profunda:

1. **Lo que se ve**: la tarjeta de colección, la ficha, el carrito.
2. **El HTML**: el precio dentro de atributos `data-`, de scripts del tema o de bloques que ni siquiera se pintan.
3. **Los datos estructurados**: el JSON-LD de producto que muchos temas generan con precio y disponibilidad. Es precisamente lo que Google lee para los resultados enriquecidos.
4. **Los endpoints**: la Ajax API de producto, que según la [documentación oficial](https://shopify.dev/docs/api/ajax/reference/product) devuelve el producto en JSON (`/products/{handle}.js`) con sus campos `price`, `price_min` y `price_max`.

Ocultar con Liquid, bien hecho, limpia la capa 1 y parte de la 2. Para la 3 hay que editar el tema. La 4 no la tocas desde el tema, y en la documentación de la Ajax API no aparece ninguna mención al contexto B2B: no la des por segura sin probarla.

## ¿Cómo se hace bien la parte de Liquid?

Con la comprobación que recomienda la propia guía de Shopify para temas con B2B: `customer.b2b?`. La [guía oficial](https://shopify.dev/docs/storefronts/themes/pricing-payments/b2b) propone justo este patrón, ocultar precios a quien no esté identificado como B2B y mandarlo al inicio de sesión:

```liquid
{%- if customer.b2b? -%}
  {{ product.price | money }}
{%- else -%}
  <a href="{{ routes.account_login_url }}">Inicia sesión para ver el precio</a>
{%- endif -%}
```

Es un ejemplo de la lógica, no un fragmento probado en tu tema: cada tema pinta el precio en varios sitios (tarjeta, ficha, búsqueda predictiva, carrito, vistas rápidas) y hay que cubrirlos todos. La propia guía añade un consejo práctico: si tu tema viene de la Theme Store y quieres conservar las actualizaciones automáticas, mejor un bloque de Liquid personalizado que editar el código del tema.

Y no te olvides del botón. Si el visitante anónimo puede pulsar "Añadir al carrito", el precio acabará en pantalla un paso después.

## ¿Y si el precio ya está en el catálogo público?

Entonces ya lo has publicado, hagas lo que hagas con la tarjeta. Es el problema del hilo de mayo: el autor tenía los precios mayoristas como precio de variante.

Lo que la ayuda de Shopify sí garantiza es otra cosa: en una tienda B2B, los precios B2B, los productos exclusivos B2B y el contenido B2B exclusivo solo los ven los clientes B2B que han iniciado sesión. Eso apunta al modelo correcto:

- El **precio público** (el de variante) es el que estás dispuesto a que vea todo el mundo, rastreadores incluidos. Puede ser el PVP.
- El **precio mayorista** vive en un [catálogo B2B](/blog/shopify-b2b-sin-plus/) asignado a empresas o ubicaciones, no en el precio de variante.

Si hoy tu precio de variante es el mayorista, el cambio es de fondo: mover ese valor a una lista de precios y poner el PVP como precio base. En una tienda con integración a un ERP, como la del hilo, ese cambio toca sincronizaciones y carrito, y por eso conviene planificarlo y no hacerlo un viernes.

Otra respuesta del hilo sugiere guardar el precio mayorista en un metacampo y mostrarlo solo con `customer.b2b?`. Funciona para mostrarlo, pero te obliga a rehacer carrito y descuentos, porque el checkout no sabe nada de ese metacampo. Yo la reservaría para casos concretos, no como modelo de precios.

## ¿Qué pasa con el bloque de analítica que sale en el código fuente?

Es la queja del hilo de mayo: los precios aparecían en un bloque `web-pixels-manager-setup`. Aviso de alcance: esto lo cuenta el autor del hilo, no lo he reproducido ni lo documenta Shopify, así que trátalo como una pista y no como un hecho. La mitigación que sugirió otro participante, desactivar píxeles para usuarios sin sesión, reconocía que no elimina del todo la exposición.

Lo que sí puedes hacer hoy es comprobarlo tú: abre la tienda en una ventana de incógnito, mira el código fuente de una ficha y busca la cifra del precio con Ctrl+F. Todo lo que encuentres lo ve cualquiera. Es la misma idea de [auditar qué JavaScript corre en tu tienda](/blog/auditar-javascript-apps-shopify/): lo que no revisas desde fuera, no sabes que existe.

## ¿Y el ajuste nativo de acceso restringido?

Existe, y conviene conocer sus límites. En el administrador: Tienda online, Preferencias, Store access, "Restrict access to B2B customers only". En una tienda B2B dedicada, impide navegar a quien no sea cliente B2B registrado y con sesión.

La [ayuda de Shopify](https://help.shopify.com/en/manual/b2b/customer-login-and-accounts) precisa lo que no hace: no redirige a todos los visitantes a un inicio de sesión, y con el acceso restringido los posibles clientes no pueden solicitar acceso mediante las solicitudes de cuenta de empresa. Además, los clientes que compran desde la app Shop podrían empezar el checkout sin sesión, y la propia página recomienda pedir a Soporte que confirme el inicio de sesión en el checkout. En una tienda mixta (B2B y B2C), la restricción puede redirigir a clientes D2C a autenticación: pruébala con ambos perfiles.

La ayuda no menciona requisitos de plan para este ajuste. Si lo necesitas, confírmalo en tu administrador antes de planificar nada.

## Una prueba de cinco minutos

Antes de dar un precio por privado, comprueba esto desde una ventana de incógnito, sin sesión:

1. Ficha y colección: no se ve el precio y no se puede añadir al carrito.
2. Código fuente de la ficha: busca el importe. ¿Aparece en el HTML, en un JSON-LD o en un script?
3. `/products/tu-handle.js`: ¿devuelve precio? Compáralo con el precio que quieres proteger.
4. Búsqueda predictiva y vistas rápidas: ¿enseñan precio?
5. Pregunta clave: ¿el valor que aparece es el público o el mayorista? Si es el mayorista, el problema es el modelo, no la maquetación.

Datos y documentación consultados el 15 de diciembre de 2026. Shopify ajusta sus ayudas con frecuencia: si lees esto meses después, vuelve a mirar la página oficial del ajuste de acceso.

Si montas un portal mayorista y quieres ver cómo se plantea el catálogo privado sobre un tema que ya existe, tienes [el caso de Émolo](/proyectos/#emolo-b2b). Y si quieres saber quién escribe esto, [está en Sobre mí](/sobre-mi/).
