# Opiniones compartidas

La sección de opiniones usa Supabase para guardar reseñas de forma compartida. Para activarla:

1. Creá un proyecto en Supabase y ejecutá `supabase-reviews-setup.sql` desde su SQL Editor.
2. En `index.html`, completá `SUPABASE_CONFIG.url` con el Project URL y `SUPABASE_CONFIG.anonKey` con la clave pública anon del proyecto. No uses la clave `service_role`.
3. En Supabase, revisá las nuevas filas de `public.reviews` y cambiá `status` de `pending` a `approved` para publicarlas. Solo las reseñas aprobadas se muestran en el sitio.

Hasta que se complete la configuración, el formulario permanece desactivado y la página indica que las opiniones compartidas aún no están disponibles.
