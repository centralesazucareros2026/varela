# Instalación y publicación

1. Crear repositorio público blog-varela. Descomprimir ZIP y subir su contenido (no la carpeta contenedora) a la raíz de main, conservando subcarpetas y nombres.
2. Settings > Pages > Deploy from a branch > main > / (root). Guardar.
3. En DNS crear CNAME blogvarela apuntando a TU-USUARIO.github.io (sustituir por usuario real, sin https ni ruta). Configurar Custom domain en Pages: blogvarela.cubanosexitosos.com. Activar Enforce HTTPS cuando esté disponible. Si se cambia el dominio, actualizar CNAME y url en _config.yml.
4. En el sitio principal agregar enlace al blog: https://blogvarela.cubanosexitosos.com/.
5. En Google Search Console verificar el dominio o propiedad URL y enviar sitemap.xml. La indexación no está garantizada.

## Cada artículo nuevo
Copiar plantillas/NUEVO-POST.md a _posts/AAAA-MM-DD-titulo-sin-acentos.md. Cambiar título, descripción, categoría y texto. La fecha se toma del nombre. Para imágenes subir a assets/ y activar image e image_alt. Para video copiar solamente el ID de YouTube (11 caracteres) en youtube_id. Si está vacío no se muestra reproductor. No modificar index.html ni los archivos de categorías, archivo, RSS o sitemap: se generan al publicar. Los posts con fecha futura no se publican hasta una compilación posterior a su fecha.

Categorías sugeridas: Pensamiento político; Filosofía y educación; Religión y moral; Historia y curiosidades; Análisis documental; Efemérides. Usar siempre la misma ortografía.

Primer artículo incluido. Falta su ID de YouTube. El buscador local filtra títulos, categorías y texto sin servicios externos. No requiere instalar Jekyll en tu PC. Para editar un artículo existente, modificar su Markdown sin renombrarlo para conservar la URL.
