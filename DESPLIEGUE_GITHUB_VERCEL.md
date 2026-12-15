# Despliegue: GitHub + Vercel

Orden recomendado: **Supabase primero** (ver `CONFIGURACION_SUPABASE_AUTH.md`), luego GitHub, luego Vercel.

## 1. Subir a GitHub
1. github.com → *New repository* → nombre `gestion-empresarial-mfa` → **Private** → sin README ni .gitignore (ya vienen).
2. En tu computadora, descomprime el proyecto y, dentro de la carpeta:
   ```bash
   git init -b main          # omítelo si la carpeta ya trae .git
   git add .
   git commit -m "Fases 2 y 3: modelo de datos, RLS, autenticación y usuarios"
   git remote add origin https://github.com/TU_USUARIO/gestion-empresarial-mfa.git
   git push -u origin main
   ```
3. En la pestaña *Actions* verás el flujo **CI** (tipos, pruebas, build y las pruebas de aislamiento RLS). Debe quedar en verde.
4. Recomendado: Settings → Branches → proteger `main` (requerir que CI pase antes de fusionar).

## 2. Desplegar en Vercel
1. vercel.com → *Add New… → Project* → importa el repositorio de GitHub.
2. **Root Directory:** `web`. Framework: Vite (se detecta solo; `vercel.json` ya define build, rewrites y cabeceras de seguridad).
3. *Environment Variables* (Production y Preview):
   - `VITE_SUPABASE_URL` = URL del proyecto Supabase
   - `VITE_SUPABASE_ANON_KEY` = clave **anon** (pública). Nunca la `service_role`.
4. *Deploy*. Obtendrás una URL como `https://gestion-empresarial-mfa.vercel.app`.

## 3. Conectar Vercel con Supabase
1. Supabase → Authentication → URL Configuration:
   - **Site URL** = tu URL de Vercel
   - **Redirect URLs** = `https://TU-APP.vercel.app/nueva-contrasena`
2. Supabase CLI: `supabase secrets set SITE_URL=https://TU-APP.vercel.app` y `supabase functions deploy admin-users`.
3. Cada vez que hagas `git push` a `main`, Vercel publica automáticamente; las ramas y *pull requests* generan URLs de vista previa
   (si las usas con Supabase, agrégalas también a *Redirect URLs*, p. ej. `https://*-tu-equipo.vercel.app/**`).

## 4. Verificación después de desplegar
- Abre la URL: debe mostrar el inicio de sesión (si ves "Falta configurar VITE_SUPABASE_URL", revisa las variables y vuelve a desplegar).
- Entra con tu usuario administrador, ve a *Usuarios* e invita a una segunda cuenta de prueba.
- Prueba recuperar contraseña y activar MFA desde *Mi seguridad*.
- En el celular (Android/Chrome): menú → *Instalar app*.

## Notas
- Las variables `VITE_*` quedan visibles en el navegador por diseño: solo van datos públicos (URL y clave anon). La seguridad real está en RLS.
- La política de seguridad de contenido (CSP) de `web/vercel.json` solo permite conectarse a `*.supabase.co`. Si más adelante agregas otros servicios (por ejemplo, un SMTP no cambia nada, pero un dominio personalizado de Supabase sí), actualiza `connect-src`.
