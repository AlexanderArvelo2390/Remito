# Remito

## Configurar Supabase

La aplicación comparte los remitos y el catálogo mediante Supabase. Crea automáticamente una sesión anónima persistente en cada navegador; no se pide correo ni contraseña.

1. En el proyecto de Supabase, habilitá **Anonymous Sign-Ins** en **Authentication → Sign In / Providers**.
2. Abrí **SQL Editor** y ejecutá [`supabase/setup.sql`](./supabase/setup.sql). Si ya lo habías ejecutado, volvé a correrlo para aplicar la retención de 30 días.
3. Publicá los cambios de este repositorio en GitHub Pages.

La URL del proyecto y la clave `sb_publishable` usadas por la página son credenciales públicas. **Con el acceso anónimo, cualquiera que tenga el enlace puede ver, crear, editar y borrar remitos y modificar el catálogo.** No guardes información sensible. Las políticas de Row Level Security solo aseguran que las operaciones pasen por una sesión anónima; no identifican al personal.

La sesión se conserva en cada navegador para no tener que iniciar sesión cada vez. Los remitos aparecen en un historial temporal: se pueden abrir, duplicar, eliminar individualmente o borrar todos juntos. Se eliminan automáticamente mediante una tarea programada una vez por hora, 30 días después del último guardado. La importación de remitos admite únicamente archivos PDF. Los equipos se pueden agregar o eliminar desde el panel del catálogo, y descargar como JSON actualizado; el catálogo compartido no vence.
