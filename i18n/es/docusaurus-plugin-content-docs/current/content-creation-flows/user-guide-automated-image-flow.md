---
id: '103000400446'
title: '4.5.1. Guía del usuario: flujo de imagen automatizado'
sidebar_position: 14
slug: /content-creation-flows/user-guide-automated-image-flow
description: >-
  Cree con IA imágenes de producto para muchos productos a la vez. Configure un
  Image Flow en seis pasos, pruébelo con productos reales, láncelo y revise cada
  imagen antes de que llegue a su tienda.
---

**Image Flow** crea con IA imágenes de producto para muchos productos a la vez. Usted configura un Flow una sola vez y lo prueba con algunos productos reales. Después, Fozzels procesa toda su selección. También incluye los productos nuevos que cumplan sus condiciones más adelante.

Un nuevo Image Flow se configura en un asistente de seis pasos:

1. **Tienda**: integración, sitio web y vista de tienda
2. **¿Qué tipo de imagen?**: tipo de imagen, modelo de IA y fondo
3. **Productos**: selección, presets y fotos del producto
4. **Enriquecer la imagen**: estilo, más imágenes, reglas y prompt
5. **Probar**: pruebe el Flow con productos reales
6. **Lanzar**: revise y lance

El panel izquierdo muestra todos los pasos. Así siempre sabe dónde está y qué viene después.

:::note
Nada llega a su tienda sin su aprobación. Cada imagen espera primero su visto bueno.
:::

## Paso 1. Tienda

Vaya a **Flujos de Imagen** y haga clic en **Nuevo Flujo de Imagen**. Se abre el asistente.

En el primer paso, elija para dónde son las imágenes. Todo lo que configure después se aplica a esta combinación.

1. Seleccione la **Integración**: su tienda o PIM.
2. Seleccione el **Sitio web**. Este campo está disponible después de seleccionar una integración.
3. Seleccione la **Vista de tienda (idioma)**. Este campo está disponible después de seleccionar un sitio web.

![Paso 1, Tienda: los campos Integración, Sitio web y Vista de tienda](/img/kb/content-creation-flows/user-guide-automated-image-flow/01-store.jpg)

Una barra de confirmación muestra entonces su selección y el número de productos de esa vista de tienda. Por ejemplo: *Fozzels test website › Netherlands › fr · 16 productos*.

![Paso 1, Tienda: la barra de confirmación con la vista de tienda seleccionada y el número de productos](/img/kb/content-creation-flows/user-guide-automated-image-flow/02-store-selected.jpg)

Haga clic en **Siguiente: ¿qué tipo de imagen?** para continuar. El botón solo está activo cuando ha seleccionado la integración, el sitio web y la vista de tienda.

:::note
¿Su tienda no está en la lista? Conéctela primero en **Integraciones** y vuelva a abrir el asistente.
:::

## Paso 2. ¿Qué tipo de imagen?

En este paso, usted decide qué crea Fozzels: el tipo de imagen, el modelo de IA, el tamaño y el fondo. Arriba ve la vista de tienda del paso 1 y su número de productos.

:::tip
Use un perfil de marca para ahorrar tiempo. Haga clic en **Cargar perfil de marca** para completar el modelo, el tamaño, el fondo, los presets, el estilo y las reglas con un perfil guardado. Haga clic en **Guardar como perfil de marca** para conservar los ajustes actuales para sus próximos Flows.
:::

### Elija el tipo de imagen

Cada tarjeta muestra un ejemplo de antes y después. Su elección determina qué bloques ve en el paso 4 y qué tamaño sugiere Fozzels.

- **Cambiar el fondo**: el producto no cambia. Solo cambia el fondo.
- **Packshot**: una imagen limpia del producto, de frente, sobre un fondo liso.
- **Estilo de vida o ambiente**: el producto en un entorno que encaja con su marca.
- **Packshot a modelo de IA**: de un flat lay, un maniquí invisible o un packshot a un modelo que lleva el producto.
- **Detalle o primer plano**: un acercamiento a la tela, el cierre, el logotipo o el acabado.
- **Variante de color**: la misma imagen en otro color de los atributos de su producto.
- **Redes sociales o banner**: una imagen vertical o panorámica con espacio para texto.
- **Otro**: describa usted mismo lo que quiere, o use una foto de ejemplo en el paso 4.

![Paso 2: las tarjetas con los tipos de imagen](/img/kb/content-creation-flows/user-guide-automated-image-flow/03-kinds-of-image.jpg)

### Elija el modelo de IA

El modelo determina el detalle, la precisión del color y el precio por imagen. Fozzels ya ha seleccionado la opción recomendada. Puede cambiar el modelo más adelante, sin volver a configurar su Flow.

- **Rápido y económico**: adecuado para fondos y packshots en grandes volúmenes.
- **Estándar** (recomendado): fiable para imágenes de estilo de vida y ambiente. Mantiene intactos los logotipos y las etiquetas.
- **Máxima calidad**: para imágenes principales, probadores virtuales y primeros planos en los que cada detalle cuenta. Hasta 4K.
- **Tu elección**: seleccione usted mismo un proveedor (OpenAI, xAI, Alibaba Cloud o Google Gemini) y uno de sus modelos.

Cada tarjeta muestra el modelo, su calidad y velocidad, su precio y cuántas imágenes de referencia acepta.

![Paso 2: las tarjetas de los modelos de IA y la lista de proveedores](/img/kb/content-creation-flows/user-guide-automated-image-flow/04-ai-model.jpg)

### Elija el tamaño

En **¿Dónde vas a usar la imagen?**, seleccione **Página de producto**, **Página de producto, vertical**, **Redes sociales**, **Banner** u **Otro**. Fozzels define entonces una relación de aspecto y una resolución adecuadas.

También puede seleccionarlas usted mismo:

- **Relación de aspecto**: formatos cuadrados, horizontales o verticales, como 1:1, 4:3, 16:9 o 3:4.
- **Resolución**: por ejemplo, 1K o 2K.

Los formatos y las resoluciones disponibles dependen del modelo de IA. La **Vista previa** de la derecha muestra la forma, la resolución en píxeles y el tamaño estimado del archivo.

### Elija el fondo

Active **¿Qué fondo?** para dar a todas las imágenes el mismo color de fondo.

- Seleccione un color estándar, como Blanco puro, Gris claro o Crema, o seleccione un fondo transparente.
- Para usar su propio color, haga clic en el selector de color.
- Para añadir una sombra suave bajo el producto, marque **Mantener una sombra suave bajo el producto**.

Si el fondo está desactivado, lo determinan el tipo de imagen y la escena que elija más adelante.

![Paso 2: tamaño, fondo y nombre del Flow](/img/kb/content-creation-flows/user-guide-automated-image-flow/05-size-background-and-flow-name.jpg)

### Ponga nombre a su Flow

Fozzels sugiere un nombre según sus elecciones, por ejemplo *My Packshot · Main Website · en_US*. Cámbielo por un nombre que reconozca en su lista de Flows. Para recuperar el nombre sugerido, haga clic en **Restaurar sugerencia**.

Haga clic en **Siguiente: elige los productos** para continuar. Haga clic en **Atrás** para volver al paso 1.

## Paso 3. Productos

En este paso, usted elige qué productos reciben imágenes nuevas, qué presets usa la IA y con qué fotos del producto trabaja.

### ¿Para qué productos?

Si no añade condiciones, el Flow incluye todos los productos de la vista de tienda. Añada condiciones para reducir la selección. Por ejemplo, seleccione una categoría, una marca, una lista de SKU o solo los productos con un campo vacío.

- **Añadir condición**: elija un campo, un operador (por ejemplo, *es uno de*) y un valor.
- **Agregar grupo de condiciones**: combine varias condiciones en un grupo.
- **Conjunto de filtros**: use un conjunto de condiciones guardado.
- **Todas las condiciones / Cualquier condición**: incluya un producto si cumple todas las condiciones, o si cumple al menos una de ellas.

Debajo de las condiciones, ve cuántos productos las cumplen. Por ejemplo: *Un producto participa si cumple todas las condiciones. 1 producto cumple*.

![Paso 3: las condiciones y el bloque Ver productos](/img/kb/content-creation-flows/user-guide-automated-image-flow/06-conditions-and-browse-products.jpg)

### Ver productos (opcional)

**Ver productos** muestra los productos que cumplen sus condiciones. Aquí puede hacer lo siguiente:

- **Buscar** un producto por nombre.
- **Marcar productos** para dejarlos fuera, o para usar solo los productos marcados.
- **Seleccionar otra foto de origen para un producto.**

Para seleccionar otra foto de origen:

1. Haga clic en la foto del producto. La ventana **Seleccionar imagen** muestra todas las fotos de ese producto.
2. Seleccione las fotos que debe usar la IA.
3. Haga clic en **Guardar**.

La ventana también muestra cuántas fotos por producto acepta el modelo de IA. Por ejemplo: *El modelo del flujo admite hasta 5 fotos por producto junto a los presets*. Este límite depende del modelo de IA que eligió en el paso 2.

![La ventana Seleccionar imagen con todas las fotos de un producto](/img/kb/content-creation-flows/user-guide-automated-image-flow/07-select-image-per-product.png)

:::tip
Seleccione las fotos por producto solo cuando unos pocos productos necesiten otra foto. Para muchos productos a la vez, use **¿Qué fotos del producto usa la IA?**, más abajo.
:::

### Escena y modelo (de tus presets)

Los presets mantienen la coherencia de sus imágenes en todos los productos. Haga clic en **Añadir predefinido** y elija el tipo de preset:

- **Modelo**: una persona que lleva o sostiene el producto.
- **Escena**: un entorno o un fondo.
- **Producto**: otro producto que se muestra junto al suyo.
- **Imagen**: una imagen de su biblioteca multimedia, por ejemplo su logotipo.
- **Medios generados**: una imagen que creó antes con Fozzels.

![El menú Añadir predefinido con los tipos de preset](/img/kb/content-creation-flows/user-guide-automated-image-flow/08-add-preset.png)

Seleccione un preset guardado de su biblioteca o cree uno nuevo:

1. Escriba un **Nombre**.
2. Seleccione el **Tipo**: lo que muestra la imagen, por ejemplo un modelo, un fondo o una foto de producto.
3. Suba el archivo en **Multimedia**.
4. Haga clic en **Guardar**.

![La ventana Nueva Imagen con los campos Nombre, Tipo y Multimedia](/img/kb/content-creation-flows/user-guide-automated-image-flow/09-new-image-preset.png)

### ¿Qué fotos del producto usa la IA?

La IA siempre usa la **foto principal**. Para dar más detalles a la IA, añada más fotos de la galería del producto. Haga clic en **Foto 2**, **Foto 3**, etc. Una foto seleccionada tiene una marca azul. Haga clic de nuevo en la foto para quitarla de la selección.

Su elección se aplica a **todos los productos del Flow**. Debajo de cada posición, ve cuántos productos tienen una foto ahí, por ejemplo *1 de 1 tienen esta*. Si un producto no tiene foto en esa posición, Fozzels usa sus otras fotos seleccionadas.

![Las fotos del producto que usa la IA, con las fotos 2, 5 y 6 seleccionadas](/img/kb/content-creation-flows/user-guide-automated-image-flow/10-product-photos-the-ai-uses.png)

**Ejemplo:** Su Flow tiene 100 productos, y todas las galerías tienen el mismo orden. La foto 2 siempre es la vista frontal, la foto 3 es la parte trasera y la foto 4 es un primer plano. Seleccione estas posiciones una sola vez, y la IA usa las mismas vistas para los 100 productos.

:::note
Cada modelo de IA tiene su propio número máximo de fotos por producto. Sus presets cuentan para este máximo. Si un producto tiene demasiadas fotos seleccionadas, Fozzels muestra una advertencia y omite las últimas.
:::

Haga clic en **Siguiente: enriquecer la imagen** para continuar.

## Paso 4. Enriquecer la imagen

Fozzels ya sabe qué tipo de imagen quiere y qué fotos del producto debe usar. En este paso, usted crea su prompt con bloques. Indica a la IA qué debe conservar, cómo se ve la imagen y si quiere más imágenes de la misma ejecución.

Cada bloque tiene un interruptor. Active un bloque para añadirlo al prompt. Desactívelo para dejarlo fuera. Todos los bloques son opcionales.

### Lo que tiene que estar bien

El producto en sí siempre sale de la foto de origen. Aquí elige qué más debe acertar la IA.

#### Atributos que la imagen debe cumplir

La IA recibe estos campos del producto como datos. Así, el color, el material y el ajuste coinciden con lo que usted vende. Cada producto recibe sus propios valores.

- Fozzels sugiere campos para este Flow, por ejemplo **Product Name**, **Categories** o **Pattern**.
- Para quitar un campo que no es relevante para la imagen, haga clic en **×**. Un prompt solo con campos relevantes es más claro para la IA.
- Para añadir otros campos del producto, haga clic en **Añadir campos**.
- El porcentaje de cada campo muestra cuántos de los productos seleccionados tienen un valor en él.
- La línea de color muestra lo mismo: azul es completo, amarillo es parcialmente completo y gris es vacío. Fozzels omite un campo vacío para ese producto.

#### Detalles que deben coincidir

Marque los detalles que la IA debe copiar exactamente de la foto de origen: la misma forma, el mismo lugar, el mismo tamaño y el mismo texto. Las sugerencias son **Logotipo**, **Etiqueta**, **Estampado o dibujo**, **Cremallera y botones** y **Costuras y puntadas**.

![Paso 4: los bloques de Lo que tiene que estar bien, con atributos y detalles](/img/kb/content-creation-flows/user-guide-automated-image-flow/11-what-must-be-right.jpg)

Para añadir un detalle que no está en la lista:

1. Haga clic en **Añadir** debajo de las sugerencias.
2. Describa el detalle, por ejemplo *bordado en el pecho*.
3. Haga clic en **Añadir**.

![La ventana Añade tu propio detalle](/img/kb/content-creation-flows/user-guide-automated-image-flow/12-add-your-own-detail.png)

### Cómo se ve la imagen

Estos bloques definen el estilo y la composición. Fozzels recuerda lo que configura aquí para sus próximos Flows.

#### Estilo de tu marca

Este bloque define la luz, los colores y el ambiente. Elija un estilo ya preparado: **Cálido y natural**, **Limpio y luminoso**, **Oscuro y con atmósfera**, **Pastel suave** o **Editorial**. También puede describir el estilo con sus propias palabras, por ejemplo *luz suave de la mañana, verdes apagados*. Configúrelo una sola vez, y sus próximos Flows empiezan con él.

#### Posición y espacio alrededor del producto

Este bloque define dónde está el producto en la imagen. Sin este bloque, lo decide la IA.

- **Centrado, con espacio alrededor**
- **Llena el encuadre**
- **Izquierda, espacio a la derecha para texto**
- **Hero: ángulo bajo, grande**

Active **Espacio exacto alrededor del producto** para dar a todas las imágenes el mismo margen en cada lado:

- **5%**: poco espacio blanco. El producto llena la imagen. Adecuado para productos pequeños.
- **10%**: un margen tranquilo. Adecuado para la mayoría de las tiendas.
- **15%**: más aire alrededor del producto. Adecuado para productos con mucho detalle.
- **20%**: mucho espacio blanco. Adecuado para tiendas de estilo de vida y para productos con formas muy distintas.

**Por qué importa:** la IA crea cada imagen un poco distinta. Después, Fozzels mide cada imagen. Así, la vista frontal, la vista trasera y todos los productos tienen el mismo tamaño en su tienda.

:::note
- Fozzels cobra el espacio exacto como un redimensionado.
- El espacio exacto solo funciona con un color de fondo liso del paso 2. Un fondo degradado no tiene un único color que medir.
:::

![Los bloques de Cómo se ve la imagen, con el estilo de marca, la posición y el espacio exacto](/img/kb/content-creation-flows/user-guide-automated-image-flow/13-what-the-image-looks-like.jpg)

### Más imágenes de la misma ejecución

Por defecto, un Flow crea **una imagen por producto**. Con estos bloques crea más: otros ángulos o poses, y otros fondos.

:::warning
Compruebe el número de imágenes antes de continuar. Cada ángulo, pose o escena adicional es una **imagen independiente**, y Fozzels cobra cada una. **No es un collage** de varias vistas en una sola imagen. También revisa y aprueba cada imagen por separado.
:::

#### Ángulos y poses

Muestre el mismo producto desde más ángulos, o el mismo modelo con el mismo atuendo en más poses:

- **Frontal**: la imagen base
- **Trasera**: también funciona sin una foto trasera
- **Lateral**: perfil, izquierda o derecha
- **Tres cuartos**: frente y lateral a la vez
- **Desde arriba**: vista superior, muestra la forma
- **Detalle en primer plano**: logotipo, cierre, tejido
- **Abierto o desplegado**: donde sea posible
- **Puesto plano**: en plano sobre una superficie
- **Caminando**: un modelo en movimiento
- **Sentado**: un modelo sentado

**El orden de las imágenes es fijo.** Fozzels crea las imágenes y las coloca en su tienda en el orden de los mosaicos, de Frontal a Sentado. El orden en que marca los mosaicos no importa. El primer mosaico marcado de la lista es la imagen base. Cada uno de los demás mosaicos marcados es una imagen adicional en el mismo estilo. Sus propios ángulos y poses van después de estos mosaicos.

![Los mosaicos de Ángulos y poses](/img/kb/content-creation-flows/user-guide-automated-image-flow/14-angles-and-poses.png)

:::note
Si ninguna foto de origen muestra la parte trasera, la IA la deduce a partir de la parte delantera y de los datos del producto. Revise estas imágenes con atención en la prueba.
:::

Para añadir su propio ángulo o pose:

1. Haga clic en **Añade tu propio ángulo o pose**.
2. Escriba un **Nombre**: un nombre corto para el mosaico, de hasta 60 caracteres.
3. Escriba una **Descripción para la IA**, de hasta 200 caracteres. Describa la pose, el ángulo de cámara y el entorno. Por ejemplo: *el modelo apoyado en una pared, mirando por encima del hombro*.
4. Haga clic en **Añadir**.

Su propio ángulo añade una imagen más por producto.

![La ventana Añade tu propio ángulo o pose](/img/kb/content-creation-flows/user-guide-automated-image-flow/15-add-your-own-angle-or-pose.png)

#### Escenas extra

Este bloque crea la misma imagen otra vez con otro fondo. Cada fondo que selecciona es una imagen adicional.

- **Estudio blanco**: limpio, para páginas de producto
- **Estudio gris**: neutro, con un contraste más suave
- **Lifestyle · salón**: hogareño, interior cálido

En **Aplicar a**, elija **Solo la primera imagen** o **Todos los ángulos y poses**. La segunda opción multiplica el número de imágenes. Por ejemplo, 3 ángulos en 2 escenas extra dan 6 imágenes adicionales por producto, es decir, 9 imágenes en total.

![El bloque Escenas extra y el bloque Reglas](/img/kb/content-creation-flows/user-guide-automated-image-flow/16-extra-scenes-and-rules.jpg)

:::note
Un Flow crea como máximo **10 imágenes por producto**. Si selecciona más ángulos y escenas, Fozzels le pide que seleccione menos.
:::

### Reglas

Fozzels comprueba cada imagen con estas reglas antes de que la imagen llegue a su tienda.

Las **reglas estándar de Fozzels** están activadas en cada Flow nuevo:

- Producto, logo y etiquetas exactamente como en la foto original
- Sin texto, marca de agua ni logo extra
- Sin productos ni personas extra, salvo que se pidan
- El color y el material siguen los datos del producto
- El producto completo en la imagen
- Realista: sin manos deformadas ni partes flotando

Si una regla no encaja con sus imágenes, desmárquela. Para añadir una regla, haga clic en **Añade tu propia regla** y escríbala, por ejemplo *muestra siempre el producto de frente*.

### Imágenes por producto

Al final del paso, ve todas las imágenes que el Flow crea para cada producto. Por ejemplo, **Por producto, este flujo crea 4 imágenes**: Frontal, Trasera, Lateral y Detalle en primer plano.

Fozzels crea cada imagen por separado. Usted aprueba cada imagen por separado, y cada una recibe su propio lugar en la tienda. La etiqueta junto a cada imagen muestra su lugar en la galería del producto. Los lugares dependen de sus ajustes del paso 6 y de su vista de tienda.

![La lista de imágenes que el Flow crea por producto, con su lugar en la galería](/img/kb/content-creation-flows/user-guide-automated-image-flow/17-images-per-product.png)

### Tu prompt

Todos los bloques que configura se reúnen en el editor **Prompt**. Cada bloque es una parte independiente con su propia etiqueta, por ejemplo **Fondo**, **Estilo de marca**, **Composición y recorte**, **Ángulos y poses** y **Reglas de imagen**. Para cambiar los ajustes de un bloque, haga clic en su icono de engranaje. Para quitar un bloque, haga clic en **×**.

Debajo de los bloques, puede añadir su propio texto con instrucciones adicionales para la IA. Fozzels completa las palabras entre dobles llaves para cada producto.

Cerca del editor, encuentra lo siguiente:

- **Atributos**: todos los campos de producto de su tienda. Ordénelos (por ejemplo, por *Más completados*) o búsquelos, y añada los campos que necesite.
- **Snippets**: fragmentos de prompt guardados que puede volver a usar.
- **Vista previa**: el prompt con los datos de un producto real.
- **Plantillas**: haga clic en **Guardar como plantilla** para conservar este prompt para otros Flows. Haga clic en **Cargar** para empezar con un prompt guardado.

#### Escríbalo usted mismo o pídaselo al Asistente IA

Puede escribir el prompt usted mismo: escriba sus propias instrucciones, añada atributos e inserte sus snippets. Así controla cada palabra.

También puede pedírselo al **Asistente IA**. El asistente sabe lo que configuró en los pasos anteriores: el Flow, los bloques de su prompt, las reglas, los ángulos y el fondo. El texto que escribe se ajusta a su configuración. Basta con una petición corta con sus propias palabras, por ejemplo:

> *Necesito un prompt general para un packshot de vaqueros, sin modelo. Ten en cuenta las poses y las reglas que ya están en el prompt.*

El asistente deja sus bloques como están y escribe el texto que va después de ellos. Luego, elija uno de estos botones:

- **Añadir**: añade el texto al final de su prompt.
- **En el cursor**: inserta el texto donde está el cursor.
- **Reemplazar todo**: reemplaza todo su prompt por el texto.
- **Copiar**: copia el texto en el portapapeles.

En **Notes**, el asistente explica qué ha tenido en cuenta, por ejemplo sus reglas.

![El editor del prompt con el Asistente IA](/img/kb/content-creation-flows/user-guide-automated-image-flow/18-prompt-editor-with-ai-assistant.jpg)

:::tip
Lea el prompt antes de continuar. Verá el resultado en el siguiente paso, cuando pruebe el prompt con productos reales.
:::

Haga clic en **Siguiente: prueba con productos reales** para continuar.

## Paso 5. Probar

Antes de lanzar, pruebe su Flow con productos reales de su selección. Para cada producto, ve la foto de origen junto a las nuevas imágenes, una por cada ángulo o escena. Así conoce el resultado antes de que el Flow procese todo su catálogo.

### Elija los productos de prueba

En **Productos de prueba**, ve los productos que puede probar. Los productos que probó antes aparecen primero. Para añadir otro producto, busque en su selección por nombre o SKU. Puede probar hasta **10 productos**.

:::note
- **Una prueba cuesta tokens.** Cuando Fozzels conoce el precio, lo muestra, por ejemplo *Probar un producto cuesta unos 0,32 €*.
- **Usted conserva las imágenes de prueba.** Fozzels añade cada imagen de prueba a la lista de lotes del Flow. Puede aprobarla y usarla en su tienda, así que no paga dos veces por el mismo producto.
:::

![Paso 5: la lista de productos de prueba](/img/kb/content-creation-flows/user-guide-automated-image-flow/19-test-products.jpg)

### Haga la prueba

- Para probar un producto, haga clic en **Probar** junto a él.
- Para probar todos los productos de la lista, haga clic en **Probar todo**.
- Para quitar un producto de la lista, haga clic en **×**.

Mientras Fozzels crea las imágenes, cada mosaico muestra *Creando imagen…*. Cada mosaico tiene el nombre de su ángulo o pose, por ejemplo **Frontal**, **Trasera**, **Lateral** y **Detalle en primer plano**. El orden es el mismo que en el paso 4.

Un contador en la parte superior de la ventana muestra su progreso, por ejemplo *1 de 1 probados*.

![Paso 5: Fozzels crea las imágenes de prueba](/img/kb/content-creation-flows/user-guide-automated-image-flow/20-creating-images.jpg)

### Revise los resultados

Cuando las imágenes estén listas, compare cada una con la foto de origen.

![Los resultados de la prueba: la foto de origen junto a las nuevas imágenes](/img/kb/content-creation-flows/user-guide-automated-image-flow/21-test-results.jpg)

Debajo de cada imagen, encuentra tres botones:

- **Volver a crear** (flecha circular): crea esta imagen de nuevo.
- **Aprobar** (✓): la imagen está bien.
- **Rechazar** (✗): la imagen no está bien.

![Los botones Volver a crear, Aprobar y Rechazar debajo de una imagen](/img/kb/content-creation-flows/user-guide-automated-image-flow/23-test-image-buttons.png)

Para volver a crear una imagen:

1. Haga clic en la flecha circular debajo de la imagen.
2. Describa lo que debe cambiar, por ejemplo *menos sombra, el logo más grande, una luz más cálida*. Para usar el Flow tal como está ahora, deje el campo vacío.
3. Haga clic en **Volver a crear**.

Fozzels añade su nota solo al prompt de esta imagen.

![La ventana Vuelve a crear esta imagen](/img/kb/content-creation-flows/user-guide-automated-image-flow/22-create-this-image-again.png)

Para volver a probar el producto completo, haga clic en **Otra vez**. Para ocultar sus imágenes, haga clic en **Plegar**.

:::tip
Una nota es una forma rápida de mejorar una imagen. Si la misma nota sirve para varias imágenes, añádala al prompt en el paso 4. Así la reciben todos los productos.
:::

### Vea una imagen en detalle

Haga clic en una imagen para abrirla en grande. Arriba ve el ángulo y el producto, por ejemplo *Frontal · 5-pocket wide leg jeans | Cellma · 1 de 4*.

- **Solo la imagen / Junto a la foto original**: vea la nueva imagen sola o junto a la foto de origen. Después de volver a crear una imagen, también puede compararla con la versión anterior.
- **Flechas y miniaturas**: vaya a las otras imágenes de este producto.
- **Aprobar / Rechazar**: decida aquí sobre la imagen.
- **¿Qué debería cambiar? (opcional)** y **Volver a crear**: indique a la IA qué debe cambiar y vuelva a crear la imagen.
- **Prompt de [ángulo]**: el prompt exacto que recibió la IA para esta imagen, con los datos del producto completados. Para cambiar el prompt de todos los productos, vaya al paso 4.

![La vista grande de una imagen con los botones y el prompt](/img/kb/content-creation-flows/user-guide-automated-image-flow/24-image-viewer.jpg)

:::tip
¿Una imagen no es como esperaba? Lea primero su prompt. Ahí ve exactamente qué instrucciones recibió la IA.
:::

### Después de la prueba

Al final, ve un resumen, por ejemplo *1 de 1 productos probados*.

- **¿Está contento con las imágenes?** Apruebe las imágenes que quiere en su tienda, o continúe con el lanzamiento. Las imágenes que no aprobó esperan en la revisión del Flow.
- **¿No está contento con las imágenes?** Vuelva al **paso 4**, cambie el prompt y pruebe de nuevo.

Haga clic en **Siguiente: lanzar** para continuar. Para lanzar sin una prueba, haga clic en **Omitir la prueba**. Le recomendamos que pruebe primero algunos productos, sobre todo si crea muchas imágenes por producto.

## Paso 6. Lanzar

El último paso muestra lo que hará su Flow. Revíselo todo, decida cómo funciona el Flow y láncelo. Puede cambiar todos los ajustes más adelante.

### Resumen

El **Resumen** muestra sus elecciones de los pasos anteriores:

- El nombre del Flow y la tienda
- El tipo de imagen y el número de imágenes por producto
- Las fotos de origen y los productos
- Los bloques y el modelo de IA
- El número de imágenes que ha probado

Para cambiar algo, haga clic en **cambiar** junto a la fila. Va directamente a ese paso. Para volver a ver sus imágenes de prueba, haga clic en **ver** junto a *Prueba*.

![Paso 6: el Resumen y el bloque Qué pasará](/img/kb/content-creation-flows/user-guide-automated-image-flow/25-summary-and-what-will-happen.jpg)

### Qué pasará

A la derecha, Fozzels explica qué pasa después del lanzamiento, por ejemplo:

1. A partir de la próxima ejecución, Fozzels procesa 1 producto al día, hasta completar todos los productos.
2. Cada imagen espera su aprobación en la página del flujo, con la foto de origen junto a la nueva.
3. Las imágenes aprobadas se añaden a la galería, después de sus propias fotos.

Debajo, ve una **estimación** del coste: el número de imágenes y el precio previsto. Si probó el Flow, el precio por imagen se basa en el coste de sus imágenes de prueba. Fozzels muestra por separado los costes adicionales, como el espacio exacto alrededor del producto.

### Cómo funciona el flujo

#### ¿Cuántos productos al día?

Elija **10**, **25** o **50 al día**, o escriba su propio número. Fozzels muestra cuántos días necesita para todos los productos del Flow. Añade automáticamente los productos nuevos que cumplen sus condiciones.

:::tip
Elija un número que pueda revisar. Cada producto recibe todas las imágenes del Flow. Con 4 imágenes por producto y 25 productos al día, tiene 100 imágenes nuevas que revisar al día.
:::

#### ¿Quién aprueba las imágenes?

Cada imagen espera su visto bueno en la página del Flow antes de ir a su tienda.

### Ajustes avanzados

Abra **Ajustes avanzados (nombre de archivo, tamaño, roles, visibilidad, destinos)** para tener más control. Fozzels ya los ha configurado, así que solo los necesita para deseos especiales.

#### Nombre de archivo para las imágenes enviadas y descargadas

Defina el nombre del archivo sin su extensión. El valor predeterminado es `{name}_{generation_id}`:

- `{name}`: el nombre del producto.
- `{generation_id}`: el ID de Fozzels de la imagen.
- El código de un atributo, por ejemplo `{color}`. Seleccione un atributo en **Añadir un atributo al nombre de archivo** para insertarlo.

Puede usar letras, números, espacios, `_` y `-`. Fozzels convierte el nombre a minúsculas y cambia los espacios por `-`.

:::note
El nombre de una imagen que va a su tienda siempre termina en `_{generation_id}`, porque así Fozzels reconoce sus propias imágenes. En las descargas ZIP, Fozzels usa el nombre tal como está. Los archivos con el mismo nombre reciben `_01`, `_02`, etc.
:::

#### Destinos

Los destinos son los lugares a los que van las imágenes aprobadas: su tienda, otras tiendas suyas, servidores FTP o varios de ellos a la vez. Su tienda del paso 1 está activada por defecto. Para añadir otro destino, haga clic en **Añadir destino**.

![Los Ajustes avanzados con el nombre de archivo, los destinos y la posición de la imagen](/img/kb/content-creation-flows/user-guide-automated-image-flow/26-advanced-settings.png)

:::note
No todas las plataformas admiten todas las opciones siguientes. Fozzels solo muestra las opciones que admite su plataforma.
:::

#### Posición de la imagen en la tienda

Esta es la posición de las imágenes en la galería del producto. Un número más bajo aparece antes: **1** es la primera imagen (destacada). El valor predeterminado, **101**, coloca las imágenes después de las imágenes que gestiona su propia tienda.

Esta opción funciona con **Magento 2, Shopify, WooCommerce, VTEX, KatanaPIM y NextChapter**.

- En **Shopify**, elige un lugar: el primero, del 2 al 10 o el último. Shopify tiene una sola galería por producto, así que no puede definir la posición por variante.
- En otras plataformas, la plataforma decide dónde coloca las imágenes nuevas.

#### Roles de imagen en la tienda

Elija qué roles reciben las imágenes en su tienda, por ejemplo **Base**, **Thumbnail**, **Small** o **Swatch**. Esta opción solo funciona con **Magento 2**.

#### Más opciones

- **Ocultar las imágenes enviadas en la página de producto**: Fozzels añade las imágenes al producto, pero sus clientes no las ven. *Solo Magento 2.*
- **Guardar también las imágenes como predeterminadas para todas las vistas de tienda**: Fozzels guarda las imágenes para todo el producto, no solo para la vista de tienda de este Flow. *Solo Magento 2.*
- **Reemplazar la imagen de origen en lugar de añadir una nueva**: la nueva imagen ocupa el lugar de la foto de origen. Fozzels **elimina entonces la foto de origen de su tienda**. *Magento 2 y NextChapter.* Vea los detalles más abajo.
- **Volver a procesar el producto cuando cambie su imagen de origen**: cuando cambia la foto original en su tienda, Fozzels crea imágenes nuevas para ese producto. *Magento 2 y NextChapter.*

![La posición de la imagen, los roles de imagen y las demás opciones](/img/kb/content-creation-flows/user-guide-automated-image-flow/27-position-roles-and-options.png)

#### Reemplazar la imagen de origen

Con **Reemplazar la imagen de origen en lugar de añadir una nueva**, la nueva imagen ocupa el lugar de la foto de origen:

- En **Magento 2**, recibe la misma posición, la misma etiqueta, los mismos roles y la misma visibilidad que la foto de origen.
- En **NextChapter**, recibe la misma posición y los textos ALT de todos los idiomas.

Solo puede usar esta opción cuando está claro qué foto reemplaza la nueva imagen. El Flow debe usar **solo la foto principal** como origen y crear **una imagen por producto**. En los demás casos, Fozzels añade las imágenes nuevas.

:::warning
Haga una copia de sus fotos originales antes de usar esta opción. Fozzels elimina de su tienda la foto de origen reemplazada.
:::

#### Etiqueta de IA en el archivo

Cada imagen generada recibe una etiqueta "generado por IA" en sus metadatos, como exige la Ley de IA de la UE.

- **Automático (recomendado)**: Fozzels selecciona *Foto real editada con IA* cuando creó la imagen a partir de una foto (producto, modelo o escena). En los demás casos, selecciona *Creado por IA*.
- **Creado por IA** o **Foto real editada con IA**: Fozzels siempre usa esta etiqueta.

![La lista Etiqueta de IA en el archivo con sus opciones](/img/kb/content-creation-flows/user-guide-automated-image-flow/28-ai-label-in-the-file.png)

#### Tamaño y formato de imagen

Active esta opción para dar a cada imagen generada un ancho y un alto exactos. También puede cambiar el formato y la calidad. Fozzels lo cobra por imagen y muestra el precio junto al título. Conserva la imagen original.

1. Seleccione un **Ajuste guardado** o haga clic en **Nuevo ajuste**.
2. Escriba un nombre para el ajuste.
3. Escriba el **Ancho** y el **Alto** en píxeles. Para cambiar solo el formato, marque **Mantener el tamaño original**.
4. Para llenar todo el tamaño y cortar los bordes que sobresalen, marque **Recortar para rellenar**. Sin esta opción, la imagen completa cabe dentro del tamaño.
5. Seleccione el **Formato** (por ejemplo, JPEG) y la **Calidad** en %.
6. Haga clic en **Guardar ajuste**.

La **Vista previa del redimensionado** muestra el resultado: tamaño, escala, recorte y formato. Para cambiar un ajuste guardado, haga clic en **Editar**. Fozzels muestra si otros Flows usan el ajuste.

:::note
JPEG no admite transparencia, así que las zonas transparentes pasan a ser blancas.
:::

![El bloque Tamaño y formato de imagen con un ajuste guardado](/img/kb/content-creation-flows/user-guide-automated-image-flow/29-image-size-and-format.png)

![La ventana Nuevo ajuste con el tamaño, el formato y la calidad](/img/kb/content-creation-flows/user-guide-automated-image-flow/30-new-size-setting.png)

### Lance su Flow

Cuando todo esté bien, haga clic en **Lanzar flujo**. Fozzels empieza con la próxima ejecución. Encuentra las imágenes en la página del Flow cuando están listas para revisar.

Si todavía no está listo, haga clic en **Guardar como borrador**. Para continuar más tarde, abra la página del Flow y haga clic en **Continuar configuración**.

## La página del Flow

Después del lanzamiento, va a la página del Flow. Aquí sigue el progreso, revisa las nuevas imágenes y cambia los ajustes.

### En la parte superior

- El **Nombre del flujo** y su estado, por ejemplo **Activo**. Para cambiar el nombre, haga clic en el lápiz.
- Un breve resumen: tienda, tipo de imagen, número de imágenes por producto y modelo de IA.
- **Ejecutar ahora**: inicie el Flow ahora. No tiene que esperar a la próxima ejecución.
- **Probar**: vuelva a probar el Flow con productos, como en el paso 5.

Debajo, ve tres tarjetas:

- **Pendiente ahora**: cuántas imágenes esperan su aprobación, por ejemplo *4 imágenes esperan tu aprobación*. Solo van a su tienda después de su visto bueno. Haga clic en **Revisar imágenes** para empezar.
- **Próxima ejecución**: cuándo se ejecuta el Flow la próxima vez (por ejemplo, *Mañana*) y cuántos productos procesa al día.
- **Creadas hasta ahora**: el número de imágenes y productos que están listos.

La barra **Progreso** muestra cuántas imágenes están aprobadas, esperan aprobación, están rechazadas o sin crear, y cuántas quedan por crear.

![La página del Flow con las tres tarjetas, la barra Progreso y la pestaña Configuración](/img/kb/content-creation-flows/user-guide-automated-image-flow/31-flow-page.jpg)

### Pestaña Imágenes: revise sus imágenes

Aquí decide qué imágenes van a su tienda. Use los filtros **Esperan tu aprobación**, **Aprobadas** y **Todas**.

Cada tarjeta muestra el producto, su SKU y el ángulo (por ejemplo, *000001 · Detalle en primer plano*). También muestra el estado (por ejemplo, **Por revisar**), la foto de origen y la nueva imagen. Debajo de cada imagen, encuentra lo siguiente:

- **Aprobar**: la imagen va a su tienda, al lugar que definió en el Flow.
- **Volver a crear**: crea la imagen de nuevo. Puede añadir una nota sobre lo que debe cambiar.
- **Rechazar**: la imagen no va a su tienda.
- **Ver grande**: abre la imagen en grande, junto a la foto de origen y con su prompt.

![La pestaña Imágenes con imágenes que esperan la revisión](/img/kb/content-creation-flows/user-guide-automated-image-flow/32-images-tab.jpg)

:::note
Las imágenes aprobadas van a su tienda automáticamente. Para quitar una imagen que ya está en su tienda, elimínela en la propia tienda. Si la rechaza en Fozzels, se queda en su tienda.
:::

### Pestaña Configuración: revise y cambie el Flow

La pestaña **Configuración** muestra todo lo que hace el Flow, en el mismo orden que el asistente. Para editar una sección, haga clic en **Cambiar** junto a ella.

- **Más imágenes de la misma ejecución** muestra las imágenes por producto y su lugar en la galería. Si definió una posición en el paso 6, las imágenes ocupan los lugares siguientes, uno tras otro. Por ejemplo, con la posición 7, cuatro imágenes van a los lugares 7, 8, 9 y 10.
- **Lo que lee la IA** muestra el prompt completo que Fozzels envía para cada producto: todos los bloques y su propio texto. En **Después, para cada imagen**, ve la instrucción adicional para cada ángulo.

A la derecha, ve lo siguiente:

- **Estado**: active o desactive el Flow. Cuando está desactivado, no crea nada.
- **Progreso** y la **estimación** del coste.
- **Modelo de IA**: el modelo, su uso y el tamaño de la imagen. Para usar otro modelo, haga clic en **Cambiar**.
- Cómo funciona el Flow: los productos al día, el nombre de archivo y si el Flow se ejecuta de nuevo cuando cambia la foto de origen.
- **Dónde van las imágenes**: el lugar en su tienda, los roles de imagen, el tamaño y el formato, y la etiqueta de IA.

![La pestaña Configuración con las secciones del Flow](/img/kb/content-creation-flows/user-guide-automated-image-flow/33-settings-tab.jpg)

![La sección Lo que lee la IA con el prompt completo](/img/kb/content-creation-flows/user-guide-automated-image-flow/34-what-the-ai-reads.jpg)

### Pestaña Historial

La pestaña **Historial** muestra cada ejecución del Flow. Para cada ejecución, ve cuántas imágenes creó Fozzels, cuántas aprobó y rechazó usted, y si la ejecución ha terminado.

## Medios creados (lista de lotes)

Haga clic en **Medios creados** en la página del Flow para abrir la lista de lotes. Muestra todas las imágenes del Flow en un solo lugar, con su estado.

### Estado de sus imágenes

Cuatro tarjetas en la parte superior muestran cuántas imágenes tienen cada estado:

- **Por revisar**: debe revisarlas.
- **Aprobadas**: listas, pero aún no están en su tienda.
- **En la tienda**: publicadas en su tienda.
- **Fallidas**: requieren su atención.

En **Lista de Generaciones de Imagen**, puede filtrar las imágenes por estado: **Todas**, **Por revisar**, **Aprobadas**, **En la tienda**, **Fallidas** o **Generándose**. Cada imagen tiene un punto de color para su estado. La leyenda debajo de la lista explica los colores.

Puede ver la lista de tres formas: **Revisar**, **Productos** y **Galería**.

### Vista Productos

Esta vista tiene una fila por producto y una columna para cada imagen del Flow, por ejemplo *Frontal*, *Trasera*, *Lateral* y *Detalle en primer plano*. También ve lo siguiente:

- El nombre del producto y el SKU. Para abrir el producto en su tienda, haga clic en la flecha junto al SKU.
- El proveedor de IA.
- **Revisión**: cuántas imágenes del producto están aprobadas y cuántas esperan todavía, por ejemplo *0/4 aprobadas · 4 por revisar*.
- **Ejecutado el**: cuándo creó Fozzels las imágenes.
- **Sincronizado el**: cuántas imágenes están en su tienda, por ejemplo *0 de 4*.
- El botón **Revisar**: revise las imágenes de ese producto.

Use los filtros encima de las columnas para buscar por nombre, SKU o fecha. Use **Acciones** para hacer algo con varios productos seleccionados a la vez. Use **Visibilidad de columnas** para ocultar columnas.

![Medios creados: la vista Productos](/img/kb/content-creation-flows/user-guide-automated-image-flow/35-created-media-products-view.jpg)

### Vista Galería

Esta vista muestra todas las imágenes como tarjetas, con el producto, el ángulo y el estado.

![Medios creados: la vista Galería](/img/kb/content-creation-flows/user-guide-automated-image-flow/36-created-media-gallery-view.jpg)

El icono de la nube muestra adónde envió Fozzels una imagen. El número del icono muestra cuántos destinos tienen la imagen, por ejemplo *1* o *0/1*. Pase el ratón por encima del icono para ver el destino y el estado de la entrega:

- *entregado*, con la fecha y la hora.
- *en espera*, cuando la imagen se envía en la siguiente ejecución programada.

![Una imagen que Fozzels entregó a la tienda](/img/kb/content-creation-flows/user-guide-automated-image-flow/37-delivered-to-the-shop.png)

![Una imagen que espera la siguiente ejecución programada](/img/kb/content-creation-flows/user-guide-automated-image-flow/38-waiting-for-the-next-run.png)

### Vista Revisar

Esta es la forma más rápida de revisar. Ve un producto cada vez, imagen por imagen.

- A la izquierda, la **Cola de revisión** muestra los productos con su progreso, por ejemplo *0/4*.
- En el centro, ve la nueva imagen con su estado, su ángulo y su fondo, por ejemplo *Frontal · Fondo original*.
- A la derecha, **Original** muestra las fotos de origen que usó la IA.
- Para recorrer las imágenes del producto, use las flechas (**Imagen 1 de 4**) o las miniaturas de la parte inferior.

![La vista Revisar con la nueva imagen, las fotos originales y los botones](/img/kb/content-creation-flows/user-guide-automated-image-flow/39-review-view.jpg)

Para cada imagen, ve lo siguiente:

- **Versiones**: los pasos por los que pasó la imagen, por ejemplo *Original → Espacio uniforme alrededor del producto → Marcada como generada por IA*.
- **Destinos**: adónde va la imagen y su estado, por ejemplo *en espera*.
- **Posición**, **Roles** y **Ocultar en la página de producto**: cambie el lugar en la galería, los roles de imagen y la visibilidad solo para esta imagen. **Roles** y **Ocultar en la página de producto** están disponibles para Magento 2.

Después, decida:

- **Aprobar**: la imagen va a su tienda. Para aprobar todas las demás imágenes del producto que todavía esperan, haga clic en **Aprobar las restantes**.
- **Rechazar**: la imagen no va a su tienda. También puede rechazar una imagen aprobada si todavía no está en su tienda.
- **Regenerar**: vuelva a crear una imagen rechazada. Vea la siguiente sección.

![Imágenes aprobadas en la vista Revisar](/img/kb/content-creation-flows/user-guide-automated-image-flow/40-approved-images.png)

![Una imagen rechazada con el botón Regenerar](/img/kb/content-creation-flows/user-guide-automated-image-flow/41-rejected-image-regenerate.png)

Cuando lo ha revisado todo, ve *No queda nada por revisar en este lote*. Para volver a ver la lista completa, haga clic en **Mostrar todos los productos**.

![El mensaje No queda nada por revisar en este lote](/img/kb/content-creation-flows/user-guide-automated-image-flow/42-nothing-left-to-review.jpg)

:::note
Fozzels envía las imágenes aprobadas a su tienda en la siguiente ejecución programada, en unos 10 minutos. Hasta entonces, el estado es *Aprobada* y el icono de la nube muestra *0/1*. Después de la entrega, el estado cambia a *En la tienda*.
:::

### Regenere una imagen con otros ajustes

En la lista de lotes, **Regenerar** hace más que *Volver a crear* en la prueba. Puede cambiar todos los ajustes solo para esta imagen. Se abre una ventana con estos pasos:

1. **¿Qué modelo de IA?**
2. **¿Qué fondo?**
3. **Escena y modelo**
4. **¿Qué fotos del producto usa la IA?**
5. **Tu prompt**

La ventana empieza con los ajustes que Fozzels usó la última vez para la imagen. Cambie lo que necesite, por ejemplo el modelo de IA, las fotos de origen, los presets o el prompt. Después, haga clic en **Volver a crear**.

:::note
Sus cambios solo se aplican a esta imagen. El Flow mantiene sus propios ajustes. Si quiere el cambio para todos los productos, cámbielo también en la configuración del Flow.
:::

![Regenerar: el paso del modelo de IA](/img/kb/content-creation-flows/user-guide-automated-image-flow/43-regenerate-ai-model.jpg)

![Regenerar: las fotos del producto y el prompt](/img/kb/content-creation-flows/user-guide-automated-image-flow/44-regenerate-photos-and-prompt.jpg)
