---
title: INGENIERÍA INVERSA · 1.º DAM
"markdown-pdf":
  displayHeaderFooter: true
  headerTemplate: '<div style="width:100%; text-align:center; font-family:Arial,sans-serif; font-size:8pt; font-weight:700; letter-spacing:1px; color:#17345F; border-bottom:1px solid #CBD5E1; padding:0 0 5px 0;">INGENIERÍA INVERSA · 1.º DAM</div>'
  footerTemplate: '<div style="width:100%; text-align:center; font-family:Arial,sans-serif; font-size:8pt; color:#526078; border-top:1px solid #CBD5E1; padding:5px 0 0 0;">IES SALVADOR GADEA · TONI MACIÁN &nbsp; | &nbsp; Página <span class="pageNumber"></span> de <span class="totalPages"></span></div>'
  printBackground: true
  format: A4
  margin:
    top: 20mm
    bottom: 20mm
    left: 17mm
    right: 17mm
---

**INGENIERÍA INVERSA · 1.º DAM · PRÁCTICA 01**

# Del problema al MVP
*Analizamos una aplicación y decidimos qué debe incluir su primera versión.*

**SESIÓN 1** · **TRABAJO EN EQUIPO** · **ENTREGA 01**

## Antes de empezar: cómo realizar y entregar la práctica
**El PDF es el enunciado; no se rellena directamente.** Para responder, cread un documento de texto con LibreOffice Writer (o una herramienta equivalente).

En vuestro documento de trabajo:

1. Escribid el título y el número de la práctica.
2. Copiad los enunciados y las preguntas que vais a responder, o cread las tablas que aparecen en el PDF para completarlas.
3. Escribid vuestras respuestas debajo de cada pregunta y rellenad las tablas.
4. Cuando se pida un esquema, diagrama o wireframe, creadlo con la herramienta indicada o dibujadlo y añadidlo al documento como imagen.
5. Revisad que el documento incluya todos los apartados solicitados.
6. Guardad el documento editable y exportad una copia a PDF para entregarla en Aules.

**Importante:** no entreguéis únicamente este PDF de instrucciones. Tenéis que entregar vuestro propio documento con las respuestas y los materiales elaborados por el equipo.

## Objetivo
Analizar una aplicación existente, identificar la necesidad que resuelve y definir una primera versión con un alcance reducido y realista.

## El reto
Vais a trabajar como un equipo de desarrollo que recibe el encargo de crear una aplicación similar a una que ya existe. No debéis copiar todas sus funciones: tenéis que decidir qué problema vais a resolver y qué funciones son imprescindibles.

## 1. Elegid una aplicación

| Dato | Respuesta |
|---|---|
| Aplicación elegida (reservada en Teams) | Steam |
| Integrantes (máximo 2) | Izan y Nicolás |
| Enlace o fuentes consultadas para analizarla | http://store.steampowered.com/ · https://es.wikipedia.org/wiki/Steam |

## 2. Entended el problema
**1. ¿Qué problema o necesidad intenta resolver?**
Facilita la distribución digital de videojuegos y software, permitiendo comprarlos, descargarlos y gestionarlos desde una misma plataforma.

**2. ¿Quiénes son sus usuarios principales?**
Principalmente, jugadores de videojuegos y usuarios interesados en adquirir software. También participan desarrolladores y distribuidores que publican sus productos en la plataforma.

**3. ¿Qué beneficio obtiene el usuario?**
Una plataforma centralizada que permite comprar, descargar, actualizar y gestionar videojuegos y otros programas, además de acceder a una comunidad de jugadores.

**4. ¿Cuál es la acción más importante que permite realizar?**
Comprar y descargar videojuegos y software digitalmente, pudiendo acceder a ellos posteriormente desde la biblioteca personal.

## 3. Inventario de funcionalidades

| Nº | Funcionalidad | ¿Para qué sirve? |
|:--:|---|---|
| 1 | Registro e inicio de sesión | Permite crear una cuenta y acceder a la plataforma. |
| 2 | Tienda digital | Permite consultar los videojuegos y programas disponibles. |
| 3 | Buscador y filtros | Facilita encontrar juegos según su nombre, categoría o precio. |
| 4 | Ficha de producto | Muestra información, imágenes, requisitos y características de cada juego. |
| 5 | Sistema de compra | Permite adquirir videojuegos mediante diferentes métodos de pago. |
| 6 | Biblioteca personal | Guarda los juegos comprados por el usuario. |
| 7 | Descarga e instalación | Permite descargar e instalar los juegos adquiridos. |
| 8 | Lista de deseados | Permite guardar juegos que el usuario quiere comprar más adelante. |
| 9 | Valoraciones y reseñas | Permite consultar y publicar opiniones sobre los videojuegos. |
| 10 | Amigos y chat | Permite agregar amigos y comunicarse con otros jugadores. |

## 4. Definid vuestro MVP

| Funcionalidad | Clasificación | Justificación |
|---|---|---|
| Registro e inicio de sesión | Imprescindible | Es necesario identificar a cada usuario y asociar sus compras a una cuenta. |
| Tienda digital y buscador | Imprescindible | Permite encontrar los productos disponibles para su adquisición. |
| Ficha de producto | Imprescindible | El usuario necesita consultar la información del juego antes de comprarlo. |
| Sistema de compra | Imprescindible | Es necesario para adquirir los videojuegos digitalmente. |
| Biblioteca personal y descargas | Imprescindible | Permite acceder a los juegos comprados y descargarlos. |
| Lista de deseados | Interesante | Facilita guardar productos que se quieren comprar posteriormente. |
| Valoraciones y reseñas | Interesante | Ayuda a los usuarios a decidir qué videojuegos comprar. |
| Amigos y chat | Futuro | No es necesario para realizar compras ni descargar videojuegos. |
| Sistema de logros | Futuro | Añade entretenimiento, pero no es fundamental para el funcionamiento de la plataforma. |
| Mercado de intercambio | Futuro | Es una función avanzada que aumentaría la complejidad del desarrollo. |

### Funciones seleccionadas para nuestro MVP
1. Registro e inicio de sesión.
2. Tienda digital con buscador.
3. Fichas informativas de los videojuegos.
4. Sistema de compra.
5. Biblioteca personal con descarga e instalación.

## 5. Describid la primera versión
Nuestro MVP será una plataforma de distribución digital de videojuegos dirigida a jugadores que quieran adquirir y gestionar sus juegos desde un mismo lugar. Permitirá registrarse, iniciar sesión, consultar un catálogo, buscar videojuegos y ver sus características. También permitirá realizar compras y guardar los juegos adquiridos en una biblioteca personal para descargarlos e instalarlos. El objetivo es ofrecer las funciones esenciales de Steam sin incorporar inicialmente sus características sociales y avanzadas.

## 6. Decisiones y reflexión
**1. ¿Qué funcionalidad os habría gustado incluir, pero habéis dejado fuera?**
Nos habría gustado incluir el sistema de amigos y chat para que los usuarios pudieran comunicarse entre ellos y compartir su actividad.

**2. ¿Por qué la habéis descartado?**
Porque no es necesaria para el objetivo principal de la aplicación, que es comprar, descargar y gestionar videojuegos. Además, desarrollarla supondría dedicar más tiempo y recursos.

**3. ¿Qué pasaría si intentaseis incluir todas las funcionalidades desde el principio?**
El desarrollo sería mucho más largo y complejo, habría más posibilidades de cometer errores y sería más difícil comprobar que todas las funciones funcionan correctamente.

**4. ¿Qué duda os queda sobre la aplicación?**
Nos queda la duda de cómo implementar correctamente un sistema de pagos seguro y gestionar las licencias para que los usuarios puedan acceder únicamente a los videojuegos que han adquirido.

## Entrega

**Nombre del archivo:** `P01_Analisis_MVP.pdf`

Debe incluir:
- Nombre de la aplicación y miembros.
- Problema, usuarios y valor.
- Inventario de al menos 10 funcionalidades.
- Clasificación y selección del MVP.
- Justificación de las decisiones.

## Comprobación antes de entregar

- [x] Hemos descrito una necesidad concreta.
- [x] Hemos identificado a los usuarios.
- [x] Hemos listado al menos 10 funciones.
- [x] Hemos seleccionado un MVP de 3–5 funciones.
- [x] Hemos justificado qué dejamos fuera.
- [x] Todos los integrantes pueden explicar las decisiones.

> **Recuerda:** un MVP pequeño y coherente suele ser mejor que una lista enorme de funcionalidades sin priorizar.