# Canio Inmobiliaria — web (un solo archivo)

Web de una página para **Canio Inmobiliaria** (Av. San Martín 310, Cinco Saltos, Río Negro).

Todo está dentro de **`index.html`**: el diseño, el JavaScript, el asistente de consultas y las
seis fotos (van incrustadas en el propio archivo, en base64). **No hay carpetas ni archivos
sueltos**: si copiás ese archivo solo, funciona igual.

---

## 1. Lo primero: poner el número de WhatsApp real

Hoy la web tiene un **número de prueba inválido a propósito**. Si tocás cualquier botón verde,
WhatsApp va a decir "el número no existe": **eso no es un error**, es el placeholder.

Para cambiarlo:

1. Abrí `index.html` con el Bloc de notas (o cualquier editor de texto).
2. Buscá (Ctrl+F) la palabra `WHATSAPP`.
3. Vas a encontrar **una sola línea** así:

   ```js
   var WHATSAPP = '5492990000000';
   ```

4. Reemplazá ese número por el real, con este formato: **54 + 9 + característica sin el 0 + número sin el 15**.
   Por ejemplo, para `299 589-0105` queda:

   ```js
   var WHATSAPP = '5492995890105';
   ```

5. Guardá. Listo: los **16 botones y enlaces** de WhatsApp de la web (el flotante, el del
   formulario, los de cada servicio y los del asistente) se actualizan solos. No hay que tocar
   nada más.

El teléfono fijo (`299 498-4016`) sí figura escrito en el texto: si alguna vez cambia, buscá
`4016` y vas a encontrar sus 7 apariciones (los dos enlaces `tel:`, el texto de la tarjeta de
contacto, el pie y las respuestas del asistente).

---

## 2. Subirla a internet

1. Creá un repositorio nuevo en GitHub.
2. Arrastrá **únicamente `index.html`** (este README no hace falta subirlo).
3. Entrá a [vercel.com](https://vercel.com) → *Add New… → Project* → elegí el repositorio → *Deploy*.
4. No hay que configurar nada: ni build, ni framework, ni variables.

Como es un solo archivo, no existe el problema de las subcarpetas que se pierden al subir a mano.

---

## 3. Qué tiene la web

- **Portada** con el nombre, la localidad, la calificación de Google (3,9 · 18 reseñas), la dirección
  y el horario, más botón a WhatsApp y acceso a servicios.
- **Barra de confianza** con los cuatro puntos fuertes.
- **Servicios**: las 8 líneas (venta de casas, venta de departamentos, alquiler, lotes y terrenos,
  locales comerciales, oficinas, tasaciones y asesoramiento). Cada tarjeta abre WhatsApp con un
  mensaje ya escrito para ese servicio.
- **Cómo trabajamos**: los tres pasos para publicar una propiedad.
- **Zona**: Cinco Saltos y alrededores.
- **Reseñas**: el 3,9 de Google con enlace a Maps. *No hay reseñas inventadas*: los tres bloques de
  al lado describen la forma de trabajar, no son citas de clientes.
- **Consulta**: formulario de nombre, teléfono, tipo de consulta y mensaje. Al enviarlo **abre
  WhatsApp con todo el mensaje ya armado**; no guarda ni manda nada por otro lado.
- **Contacto**: teléfono, WhatsApp, dirección, horario (con cartelito de "abierto ahora" / "cerrado"
  que se calcula solo) y el mapa de Google.
- **Botón flotante de WhatsApp** siempre visible.
- **Asistente de consultas** (el botón oscuro de abajo): responde sin internet ni servicios pagos
  sobre horarios, dirección, zonas, tasaciones, alquileres, requisitos, lotes, locales, honorarios,
  escritura y crédito. Lo que no sabe, lo deriva a WhatsApp.

---

## 4. Cosas para revisar con el cliente

- **Número de WhatsApp**: hay que poner el real (punto 1). En el Instagram figuran dos, uno de
  ventas y otro de alquileres; conviene confirmar cuál quiere en la web.
- **Zona de cobertura**: puse Cinco Saltos, Barda del Medio, Contralmirante Cordero, zona del Lago
  Pellegrini y Alto Valle. Si operan en otras localidades (o en menos), se edita esa lista buscando
  `Barda del Medio` en el archivo.
- **Fotos**: las seis son de banco de imágenes (Unsplash, uso libre y sin atribución obligatoria).
  Las publicaciones del Instagram son placas con texto ("EN VENTA", "TERRENO…"), que no sirven como
  fotos de fondo. Si el cliente manda fotos propias de la oficina o de propiedades, se reemplazan.
- **Correo**: en directorios aparece `canio.inmob.2016@gmail.com`, pero como no está confirmado no
  lo puse en la web.
- **Horario**: quedó lunes a viernes de 10 a 17 y fines de semana cerrado, como figura en Google.
  Ojo que en algún directorio viejo aparece otro horario partido (mañana y tarde): conviene
  confirmarlo.

---

## 5. Probado

- Se sirvió el `index.html` **solo, en una carpeta vacía**: no queda ni una ruta relativa, las seis
  fotos cargan desde el propio archivo y los botones apuntan a `wa.me`. También abre bien con doble
  clic (`file://`).
- Lo único que sale a internet es lo que no depende de carpetas: las tipografías de Google, el mapa
  y los enlaces de WhatsApp.
- Asistente probado con 29 consultas reales (incluidas dos fuera de tema, que derivan a WhatsApp).
- Formulario probado vacío, incompleto y completo.
- Probado además rompiendo el JavaScript a propósito: la web se sigue viendo entera y los botones de
  WhatsApp siguen funcionando.
