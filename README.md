# Formulario GET con PHP — Captura de Nombre y Edad - Clase-13-10-2026

Ejemplo básico de integración entre un formulario **HTML5** y un script **PHP** utilizando el método `GET` (`$_GET`) para recibir y mostrar los datos enviados por el usuario a través de la URL.

---

## Características Principales

* **Envío de datos por `GET`:** El formulario envía los valores de los campos `nombre` y `edad` mediante la cadena de consulta (`query string`) hacia `enviar.php`.
* **Valores por defecto:** Si alguno de los parámetros no llega en `$_GET`, se asigna un texto predeterminado (`Nombre no proporcionado` o `Edad no proporcionada`).
* **Salida en pantalla:** Renderiza el nombre dentro de una etiqueta `<h1>` y la edad dentro de un párrafo `<p>`.

---

## Contenido del Proyecto

* `enviar.php` — Script PHP que lee `$_GET['nombre']` y `$_GET['edad']` y muestra el resultado en HTML.
* Formulario HTML (`index.html` o archivo equivalente) — Contiene los campos `nombre` (`type="text"`) y `edad` (`type="number"`) con `action="enviar.php"` y `method="get"`.

---

## Instalación Local

- Clonar o descargar los archivos en el servidor local:
   Guarda ambos archivos en el mismo directorio dentro de tu servidor local (por ejemplo, en `htdocs/ejemplo-get/` si usas XAMPP).
- Iniciar Apache:
   Abre el panel de control de XAMPP o tu entorno local y asegúrate de que el servicio **Apache** esté activo.
- Probar en el navegador:
   * Accede a `http://localhost/ejemplo-get/` (o al nombre del archivo HTML donde esté el formulario).
   * Escribe un nombre y una edad, haz clic en **Enviar** y observa cómo los parámetros aparecen en la barra de direcciones y se muestran en `enviar.php`.

---

## Autor
Angel Kenneth Sánchez Sandoval 
