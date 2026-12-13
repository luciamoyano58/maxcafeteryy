MAX CAFÉ — Sitio web para mesa de examen de Diseño Web

PÁGINAS
- index.html: inicio
- menu.html: menú y personalizador interactivo
- nosotros.html: historia de MAX CAFÉ
- galeria.html: galería de imágenes y video
- contacto.html: contacto y ubicación
- wireframe.html: wireframe de las cinco páginas

ESTRUCTURA
- assets/css/styles.css: hoja de estilos externa
- assets/js/personalizador.js: JavaScript del personalizador (solo menú)
- assets/fonts/Lato-Medium.ttf: fuente local
- assets/img/favicon.svg: favicon

PERSONALIZADOR
En menu.html se puede elegir leche, intensidad, estilo y sabor; agregar acompañamientos y seleccionar cantidades. El total se actualiza automáticamente. Al presionar “Quiero probarlo” se abre la selección “Para llevar a casa” o “Consumir en el local”, y luego aparece la confirmación.

IMPORTANTE SOBRE EL FUNCIONAMIENTO
- Los precios son importes ilustrativos en pesos argentinos. Para modificarlos, editar los atributos data-price y data-extra de los inputs en menu.html.
- Las fotografías de las tarjetas y la imagen de confirmación se cargan desde URLs de imágenes de Unsplash; hace falta conexión a Internet para verlas.
- La confirmación es una demostración front-end para el trabajo escolar. No envía el pedido a un comercio ni procesa pagos.
- JavaScript se utiliza únicamente para el personalizador, el cálculo y las ventanas de confirmación.

PUBLICACIÓN EN GITHUB PAGES
1. Crear un repositorio en GitHub.
2. Subir el contenido de esta carpeta (no la carpeta ZIP).
3. Ir a Settings → Pages.
4. En Build and deployment, elegir Deploy from a branch.
5. Seleccionar la rama main y la carpeta /(root), guardar y esperar la publicación.

REQUISITOS DE LA CONSIGNA
Incluye cinco páginas y wireframe, HTML semántico, imágenes y video, CSS externo, nomenclatura BEM, fuente local, favicon, gradientes, transformaciones y reglas responsive.


FOTOGRAFÍAS
Las fotografías proporcionadas para MAX CAFÉ están guardadas localmente en assets/img y se utilizan en Inicio, Nosotros, Galería y Contacto. Las imágenes de ingredientes del personalizador (incluidas almendras, coco y avena) conservan sus referencias visuales existentes.
