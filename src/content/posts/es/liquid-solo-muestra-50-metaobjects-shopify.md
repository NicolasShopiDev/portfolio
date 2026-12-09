---
pair: liquid-solo-muestra-50-metaobjects-shopify
title: 'Liquid solo muestra 50 elementos de tu lista de metaobjects: por qué y cómo arreglarlo'
seoTitle: 'Liquid solo muestra 50 metaobjects en Shopify: solución'
description: 'Tu lista de metafields tiene 120 entradas y el bucle for pinta 50. Es un límite de Liquid, no un fallo. Cómo usar paginate y qué hacer si no funciona.'
keyword: shopify liquid solo muestra 50 metaobjects
date: '2026-12-09'
draft: true
tags: ['Liquid', 'Metaobjects', 'Metafields', 'Temas']
faq:
  - q: '¿Por qué mi bucle for solo recorre 50 elementos de una lista de metaobjects?'
    a: 'Porque Liquid devuelve como máximo 50 entradas cuando recorres una lista de referencias o los valores de una definición de metaobject sin la etiqueta paginate. La lista guarda todos los elementos; el bucle solo ve los primeros 50.'
  - q: '¿Cuántos metaobjects puede referenciar un metafield de lista?'
    a: 'Hasta 1.024 en las listas de referencias a metaobjects, frente a 128 elementos en el resto de tipos de lista, según la documentación de límites de metafields de Shopify comprobada el 9 de diciembre de 2026.'
  - q: '¿Cómo recorro más de 50 entradas en Liquid?'
    a: 'Envuelve el bucle en paginate con un tamaño de hasta 250 por página. Si la lista puede superar los 250, añade navegación entre páginas o reduce la lista antes de pintarla.'
  - q: '¿Y si paginate sigue devolviendo 50?'
    a: 'Hay un informe público de pruebas de octubre de 2026 en el que paginate no funcionaba con una lista del espacio de nombres de una app ($app), pero sí con el espacio custom. Si te pasa con una app, divide las referencias en varios metafields de 50 o menos, o consulta los datos con JavaScript.'
cta:
  heading: '¿Tu catálogo cabe en Liquid o ya necesita otra arquitectura?'
  text: 'Cuéntame qué lista estás pintando, cuántos elementos tiene y desde dónde se rellena. Vemos si compensa paginar, dividir los datos o moverlos fuera del tema.'
  label: 'Cuéntame qué datos pintas'
---

Tu lista de metaobjects tiene 120 entradas y el `for` de Liquid solo pinta 50 porque ese es el máximo que Liquid devuelve en un bucle sin la etiqueta `paginate`. No has roto nada y los datos no se han perdido: están guardados, solo que el bucle no los ve.

La salida oficial es envolver el bucle en `paginate` y pedir hasta 250 por página. Y aquí viene la parte que casi nadie cuenta... hay un caso en el que eso no funciona.

Vamos por orden.

## ¿De dónde sale el límite de 50?

De Liquid, no de tu lista. Shopify distingue entre lo que puedes guardar y lo que una página puede cargar al renderizarse.

Guardar, puedes mucho. Un metafield de lista de referencias a metaobjects admite hasta 1.024 elementos, y el resto de tipos de lista, 128. Una definición de metaobject llega a un millón de entradas. Lo dice la documentación de [límites de metafields](https://shopify.dev/docs/apps/build/metafields/metafield-limits) y la de [límites de metaobjects](https://shopify.dev/docs/apps/build/metaobjects/metaobject-limits).

Renderizar es otra cosa. Cuando un tema recorre `metaobject_definition.values` o una lista `list.metaobject_reference` o `list.mixed_reference` sin `paginate`, Liquid devuelve 50 entradas. En el caso de listas de productos, archivos u otras referencias, la documentación de metafields indica el mismo tope de 50.

Por eso el síntoma es tan desconcertante. En el admin ves tus 120 swatches, colores, sedes o testimonios. En la tienda salen 50 y no hay ni un error.

## ¿Cómo compruebo que es este límite y no otro fallo?

Con una prueba de dos líneas. Imprime el tamaño de la lista y cuenta las vueltas del bucle:

```liquid
{%- assign lista = product.metafields.custom.swatches.value -%}
{%- assign vueltas = 0 -%}
{%- for item in lista -%}
  {%- assign vueltas = vueltas | plus: 1 -%}
{%- endfor -%}
<!-- tamaño: {{ lista.size }} · vueltas: {{ vueltas }} -->
```

Aquí `custom.swatches` es un nombre inventado: cámbialo por el tuyo. Según la documentación, `size` devuelve el total de entradas referenciadas aunque el bucle sin `paginate` solo recorra las primeras 50.

Si ves `tamaño: 120 · vueltas: 50`, es este límite. Si el tamaño ya es 50, el problema está antes, en cómo se rellena la lista. Si la lista sale vacía, mira primero si la definición tiene acceso al escaparate activado y si las entradas están publicadas y no en borrador.

## ¿Cómo recorro más de 50 entradas?

Con `paginate`. Es el método que documenta Shopify y funciona con listas, no solo con colecciones:

```liquid
{% paginate product.metafields.custom.swatches.value by 250 %}
  {% for swatch in product.metafields.custom.swatches.value %}
    {{ swatch.name.value }}
  {% endfor %}
{% endpaginate %}
```

Cada página devuelve hasta 250 entradas. Si tu lista puede pasar de 250, necesitas una de dos cosas: navegación entre páginas (con el objeto `paginate` o el filtro `default_pagination`) o reducir la lista antes de pintarla. Es decir, preguntarte si de verdad quieres 400 elementos en una sola ficha.

Me quedo con esa pregunta, porque suele ser la buena. Una ficha con 300 muestras de color en pantalla rara vez es una buena ficha. Antes de pelearte con el límite, piensa si quien compra necesita verlas todas a la vez o si le sirve más un filtro, un buscador o una selección de las más habituales.

## ¿Y si paginate sigue devolviendo 50?

Puede pasar, y hay un informe público que lo documenta. El 10 de octubre de 2026, un desarrollador publicó en el foro de desarrolladores de Shopify una [prueba en una tienda de desarrollo](https://community.shopify.dev/t/paginate-on-a-list-metaobject-reference-metafield-works-for-the-custom-namespace-but-returns-only-the-first-50-for-app/38496). Comparaba dos metafields de lista con los mismos 120 metaobjects:

- Con un metafield del espacio de nombres `custom`, `paginate by 250` recorría los 120.
- Con un metafield del espacio `$app` (el que crea una app mediante su configuración), el bucle seguía en 50 y, con `paginate by 50`, repetía las mismas 50 entradas en cada página.

Un miembro del equipo de Shopify respondió el 15 de octubre que habían anotado el comportamiento y el comentario sobre la documentación, y que avisarían si había novedades. No he podido reproducirlo en una tienda mía ni sé si sigue igual hoy: trátalo como un caso reportado, no como un hecho cerrado.

La consecuencia práctica es sencilla. Si la lista es tuya (espacio `custom` o uno propio de la tienda), prueba `paginate` primero. Si pertenece a una app, no des por hecho que funcione: mídelo con el contador de arriba.

## Plan B: partir la lista o sacarla de Liquid

Cuando `paginate` no llega, hay dos salidas razonables.

**Dividir los datos.** Es la propuesta que dio una persona de Shopify en un [hilo de mayo de 2026](https://community.shopify.dev/t/liquid-how-can-i-access-more-than-50-metaobjects-referenced-to-a-product-metafield/34188): repartir las referencias en varios metafields de 50 o menos y recorrer cada uno. Funciona y no depende de nada raro. Cuesta una definición más por cada bloque y obliga a que quien edita sepa en cuál va cada elemento, así que solo compensa si el número de bloques es pequeño.

**Pedirlos con JavaScript.** Consultar el metafield desde la API de Storefront en el navegador. Quita el tope de Liquid, pero añade una petición, estado de carga y un hueco en el HTML inicial que los buscadores no ven. No es mi primera opción para contenido que quieras indexar.

## Un detalle de rendimiento que importa más que el límite

Pintar muchos metaobjects no sale gratis. La [guía de rendimiento de Shopify](https://shopify.dev/docs/storefronts/themes/best-practices/performance/move-metafield-access-outside-loops) avisa de que los bucles sobre entradas de metaobjects son especialmente caros, porque cada entrada consulta el backend, y de que `paginate` permite avanzar pero multiplica el trabajo en lugar de eliminarlo. Su recomendación es usar estos bucles solo cuando la página los necesita y limitarlos con `limit` si basta una muestra.

Dicho de otro modo: tener un límite de 50 no es solo una molestia, también te protege de una página lenta. Si lo subes a 250, comprueba el tiempo de carga antes y después. Lo explico con más detalle en [qué apps ralentizan tu Shopify y cómo medirlo](/blog/apps-ralentizan-shopify/).

Y hay un segundo límite que muerde cuando por fin consigues pintarlo todo: Liquid solo carga 1.000 entradas únicas de un mismo tipo de metaobject por página, y superarlo muestra un error de Liquid en lugar de las entradas. La documentación lo detalla en su tabla de límites.

## Resumen para decidir

- **Tu bucle pinta 50 y la lista tiene más:** es el límite de Liquid. Confírmalo comparando `size` con las vueltas.
- **Lista propia, hasta 250 elementos:** `paginate by 250` alrededor del bucle.
- **Más de 250:** navegación entre páginas, o reducir la lista antes de pintarla.
- **Lista de una app que sigue en 50:** divide en varios metafields o consúltala con JavaScript.
- **Siempre:** mide el tiempo de carga y pregúntate si el comprador necesita ver todo a la vez.

Datos de límites comprobados el 9 de diciembre de 2026 en la documentación oficial de Shopify. Si se actualiza la tabla, manda la documentación, no este artículo. Todo lo anterior sale de esa documentación y de los hilos citados; los fragmentos de código son ilustrativos y no los he ejecutado en una tienda para este artículo.

Si quieres ver cómo trabajo con temas y datos a medida, puedes leer [sobre mí](/sobre-mi/) o mirar los [proyectos publicados](/proyectos/).
