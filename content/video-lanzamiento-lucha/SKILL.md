---
name: "video-lanzamiento-lucha"
description: "Crear o iterar un video corto de lanzamiento de un producto o agente de Lucha (como el de Chief) en Motion: estructura, estilo, chats de Slack y WhatsApp, mascota, sonido y textos editables."
---

# Video de lanzamiento de Lucha

Guía para hacer videos de lanzamiento de 60 a 90 segundos, 1920x1080, para presentar un producto o agente de Lucha a su propio equipo. Nace del video de Chief. El objetivo de estos videos es que el equipo entienda qué hace el producto y empiece a usarlo, no impresionar a clientes.

## Antes de empezar

1. Hacer el video como artifact de tipo Motion (listar los tipos, leer las instrucciones del tipo y seguirlas). El MP4 sale del botón Export de la página; no se arma un proyecto HTML ni Remotion aparte.
2. Cargar el skill `identidad-lucha` para logos y voz. Los logos auténticos de Lucha (azul y blanco) están en sus assets; subirlos como assets del video.
3. Si el producto tiene repo en `luchasomostodos` o datos en Supabase, leerlos para contexto. No hace falta preguntar por estilo, colores ni duración si el pedido ya los trae.
4. Si hay mascota o imagen del producto, quitarle el fondo, recortarla y subirla como sprite. Revisar el recorte sobre un fondo oscuro antes de subirlo.

## Estructura que funcionó

1. El problema (7 s): mensajes sueltos de varias apps y un texto que cambia a mitad de escena.
2. Presentación (8 s): logo de Lucha con "presenta a", que sube y se desvanece; luego halo, anillos, la mascota entra de un salto y el nombre llega grande.
3. Funcionalidades, una escena cada una (6 a 9 s): cada una es un chat real en uso, no una tarjeta abstracta.
4. La escena más rica al final de las funcionalidades (por ejemplo, varias fuentes que alimentan un reporte).
5. Cierre (6 s): nombre, frase y llamada a la acción.
6. Slide final (5 s): solo la mascota y el logo de Lucha.

Una escena de cifras solo va si el usuario da los números. No inventar cifras. Si se consultan en Supabase, decir de qué tabla y periodo salen y qué no se comprobó.

## Estilo

- Fondo blanco en casi todo, con dos luces suaves (azul y verde) que derivan. Un fondo cálido claro sirve para cambiar el ritmo en una escena.
- Tipografía: Inter para títulos y texto, JetBrains Mono para etiquetas, Fredoka solo para el nombre del producto junto a la mascota.
- Paleta: azul `#2b7de9`, verde lima `#b4e280`, tinta `#0b1220`, blanco. El verde nunca como texto sobre blanco.
- Ventanas blancas que flotan en 3D suave: leve perspectiva, sombra suave, entrada con escala y desenfoque que se aclara.
- Fundido de entrada y salida en cada escena. La capa del fundido necesita un `z-index` alto, o las ventanas con `z-index` quedan por encima.
- Movimiento lento y con ease-out. Nada de rebotes en la interfaz.
- Nunca palabras completas en mayúsculas. Nunca rayas largas. Todo en español, tono cercano.

## Cómo se ve cada app

No se copian interfaces ni logos de otras empresas. Se sugiere cada app con un diseño propio y su nombre en texto:

- **Slack:** franja oscura angosta a la izquierda (44 px), "#" antes del nombre en canales, punto verde en mensajes directos, mensajes con avatar cuadrado, nombre y hora, y abajo una caja de mensaje con el círculo de la inicial de quien respondería y un botón de enviar. Aplicar la misma franja a todos los chats de Slack del video.
- **WhatsApp:** fondo verdoso, burbujas con cola, nombre de cada persona sobre su burbuja, foto de grupo redonda y caja de mensaje en píldora. En los grupos conversan personas; el agente no escribe ahí, solo registra.
- **Notion:** página con portada, título, propiedades y lista de acuerdos.
- **Gmail:** bandeja con buscador y correos con remitente, asunto, vista previa y hora.

Si el usuario pide los logos de esas apps, decir una vez que no se incluyen y que puede superponerlos sobre el MP4 en un editor.

## Lo que envía el agente

- Todo lo que el agente dice va como mensaje de Slack de solo texto, con su foto de perfil (la mascota entera, sobre fondo blanco, sin recortar). Sin tarjetas grises ni píldoras de color dentro del mensaje.
- Los reportes son un mensaje compacto: título en negrita, una línea que dice de dónde sale, y puntos del tipo "Avance:", "Pendiente:", "Próximo paso:", con etiquetas pequeñas de las fuentes.
- El texto entra primero, palabra por palabra; los botones llegan después, en blanco, y se ponen verdes con un check al pulsarlos.
- Decir "reporte", no "informe". Las misiones viven en Huascarán, no en Notion.

## La mascota

- Protagonista en la presentación y en el slide final: entra de un salto desde abajo, squash leve al aterrizar, saluda con una rotación pequeña de todo el cuerpo.
- En las funcionalidades no flota en las esquinas: aparece solo como foto de perfil en los chats.

## Varias fuentes que se vuelven una

Cuando hay que mostrar que varias fuentes alimentan un resultado:

1. Mostrar cada fuente completa, con contexto real, una por una, unos 3 segundos cada una.
2. Al salir, la ventana se vacía, se encoge en arco hasta el tamaño exacto de un cuadrado y se funde con él. El efecto de genio no convenció.
3. Los cuadrados se reúnen en una zona libre, lejos de la ventana abierta, para que nada se superponga. Lo que entra va por encima de lo que sale.
4. Al final los cuadrados se deslizan a un lado y de ellos salen líneas hacia un paso con nombre ("Analiza y contrasta"), y de ahí al resultado.

## Sonido

- El reproductor solo admite sonido sintetizado dentro del video; no carga archivos de audio, tampoco de ElevenLabs. Decirlo si lo piden y ofrecer generar el archivo aparte.
- Música electrónica minimalista: casi silencio en el problema, redoble y golpe cuando aparece el producto, pulso en las funcionalidades, golpe en el cierre.
- Anclar el compás entre la primera funcionalidad y el cierre, calculando el tempo desde esas dos marcas, para que el golpe caiga bien aunque cambien las duraciones.
- Cada entrada y salida importante lleva su efecto. Atar los efectos al inicio de cada escena por su id, no a tiempos absolutos.
- El video abre en silencio; avisar que el botón del altavoz activa el sonido.

## Textos

- Todos los textos en pantalla viven en `modules/textos.json`, una sección por escena. Las escenas los leen de ahí; nada escrito a mano en el código.
- Los nombres de personas del equipo se usan solo si el usuario los pide. Los ejemplos de startups y de personas externas son ficticios y deben contar una misma historia en todas las escenas.

## Cómo iterar

- El usuario manda capturas con cambios. Aplicarlos de inmediato, sin pedir confirmación, y responder corto: qué cambió, qué se interpretó y qué texto se inventó.
- Hacer cambios chicos con reemplazos puntuales en el módulo afectado; reescribir una escena entera solo cuando cambia su diseño.
- Si cambia el orden o la duración, actualizar la lista de escenas y revisar que el sonido no quede atado a una escena borrada.
- Avisar si el total pasa de 90 segundos.
- No se reproduce el video desde aquí: decir siempre que no fue revisado y pedir al usuario que lo mire.