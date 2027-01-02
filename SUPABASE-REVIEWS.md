# Opiniones compartidas

La sección de opiniones usa Supabase para guardar reseñas de forma compartida. Para activarla:

1. Creá un proyecto en Supabase y ejecutá `supabase-reviews-setup.sql` desde su SQL Editor.
2. En `index.html`, completá `SUPABASE_CONFIG.url` con el Project URL y `SUPABASE_CONFIG.anonKey` con la clave pública anon del proyecto. No uses la clave `service_role`.
3. Las reseñas nuevas se publican automáticamente al enviarse y aparecen en el sitio. Como cualquiera puede enviarlas, también pueden publicarse mensajes no deseados.

Hasta que se complete la configuración, el formulario permanece desactivado y la página indica que las opiniones compartidas aún no están disponibles. La clave anon es pública; la seguridad depende de las políticas de Row Level Security del SQL y nunca debe reemplazarse por la clave `service_role`.
