# Diaz ARCO

Sitio web corporativo. HTML, CSS y JavaScript.

Producción: https://diaz-arco-preview.vercel.app


## Migración prevista a Odoo Website
- Banner: snippet de carrusel con textos y fotografías editables.
- Inicio: secciones de imagen/texto, proyectos en dos columnas, servicios y equipo; usar bloques Website y estilos SCSS del módulo.
- Nosotros, Servicios, Proyectos, Contacto: plantillas QWeb con website.layout; conservar rutas y navegación.
- Portafolio: convertir los datos de app.js en registros de un modelo de proyectos y filtros de un controlador Website.
- Cotización: reemplazar el prototipo mailto por formulario Website/CRM, con validación y gestión de solicitudes.
- Fotografías de referencia deben sustituirse por fotografías autorizadas de la empresa y sus proyectos; fotos de fundadores pendientes.
- Odoo no está desplegado todavía; esta es una versión estática de revisión.


## Segunda propuesta visual
Inicio reconstruido con banner exclusivamente fotográfico, presentación editorial, galería horizontal y servicios desplegables mediante HTML details/summary. El carrusel y las secciones se pueden implementar con snippets Website de Odoo; la galería y los filtros pueden vincularse a un modelo de proyectos.


## Tercera propuesta visual
Nueva composición con tipografía serif, cabecera editorial, carrusel a ancho completo, selector de proyectos y servicios agrupados visualmente. Las páginas mantienen rutas y funcionalidades existentes y están preparadas para su traslado a QWeb/Website de Odoo.
