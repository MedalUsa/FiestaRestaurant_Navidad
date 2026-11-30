# Fiesta · La mesa de Navidad

Landing y carta responsive en React, Vite y TypeScript. El botón de la portada abre el book de Canva. El enlace Book navideño de la navegación lleva a la carta interactiva. Los 15 platos del menú y los cuatro congelados incluyen fotografías extraídas del diseño de Fiesta. Manrope y Pinyon Script se sirven desde el sitio. Para los titulares se usa Kepler Std Bold Semicondensed Display cuando está instalada. Los demás dispositivos muestran los rótulos vectoriales de Figma con el nombre accesible en HTML. Los SVG de cada formato están en public/book/titulares. Al editar un nombre hay que actualizar también sus rótulos.

## Publicación

Extraer el ZIP en la raíz de la rama main del repositorio conectado a Cloudflare. El archivo contiene el código fuente, la configuración y los recursos que se publican. Publicar-Fiesta.ps1 toma la lista de archivos del ZIP, crea el commit de esos archivos y ejecuta git push origin main. Si el commit ya existe, reintenta el push. Los cambios preparados en otras rutas quedan fuera del commit. No hace falta instalar dependencias en el equipo que realiza el push.

Para compilar en Cloudflare, utilizar Node 22.12 o posterior, el comando npm run build y el directorio de salida dist. El sitio está preparado para la raíz del dominio. El manifiesto npm y el lockfile permiten reproducir la instalación. Las fuentes y fotos se sirven desde el propio despliegue.

## Alcance de la selección

Mis pedidos guarda las selecciones en la sesión de la pestaña y permite abrir WhatsApp con la lista. La persona revisa el mensaje antes de enviarlo. Los importes se muestran como S/ — según el prototipo. La disponibilidad y el pago se coordinan con el restaurante. Los rótulos legales del pie siguen el diseño y quedan pendientes de sus destinos oficiales.

## Edición

Los nombres, categorías, contactos de asesoría, enlace al book y respuestas de entrega están en src/book.ts y src/main.tsx. Las fotografías y tipografías están en public/book. El catálogo usa una grilla en escritorio y un carrusel con controles en celular. Al ampliar una foto se puede cerrar con Escape, el botón de cierre o Volver a la carta.

Para publicar desde Windows, guarda Actualizar-Fiesta.ps1 y Fiesta-Navidad-Actualizacion.zip en Descargas. Ejecuta Actualizar-Fiesta.ps1. Extrae los archivos en la raíz indicada, invoca Publicar-Fiesta.ps1 y sube main. Admite los parámetros -Repositorio y -Zip para otras ubicaciones.
