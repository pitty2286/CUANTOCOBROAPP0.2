# Activar registro, cobros y panel de administración

La app sigue siendo estática (GitHub Pages). Los usuarios, pagos y vencimientos viven en **Supabase** (gratis para empezar) y el cobro lo hace **Mercado Pago**. Hasta que completes `config.js`, la app funciona en "modo abierto" como hasta ahora (sin registro).

## 1. Supabase (base de datos y usuarios)
1. Creá una cuenta en https://supabase.com y un proyecto nuevo.
2. **SQL Editor → New query**: pegá todo `supabase/schema.sql` y ejecutalo. Los precios de los planes se cargan ahí (`plans`); cambialos cuando quieras con un `update`.
3. **Project Settings → API**: copiá *Project URL* y *anon public key* y pegalos en `config.js`.
4. **Authentication → URL Configuration**: en *Site URL* poné la dirección donde publicás la app (ej. `https://tuusuario.github.io/cuanto-cobro-app`) y agregala también en *Redirect URLs*.
5. (Opcional) **Authentication → Providers → Email**: si querés que se registren sin confirmar el email, desactivá *Confirm email*. Dejarlo activado es más seguro.

## 2. Mercado Pago (cobros)
1. Entrá a https://www.mercadopago.com.ar/developers → **Tus integraciones → Crear aplicación** (Checkout Pro).
2. Copiá el **Access Token de producción** (para probar, usá primero el de pruebas).
3. En **Webhooks** de la aplicación, agregá la URL `https://TU-PROYECTO.supabase.co/functions/v1/mp-webhook` con el evento **Pagos**. Copiá la *clave secreta* que te da.

## 3. Publicar las funciones del servidor
Con la [CLI de Supabase](https://supabase.com/docs/guides/cli) instalada, en la carpeta del proyecto:

```bash
supabase login
supabase link --project-ref TU-PROYECTO
supabase secrets set MP_ACCESS_TOKEN=APP_USR-xxxxxxxx
supabase secrets set MP_WEBHOOK_SECRET=la_clave_secreta_del_webhook
supabase secrets set SITE_URL=https://tuusuario.github.io/cuanto-cobro-app
supabase functions deploy create-checkout
supabase functions deploy mp-webhook --no-verify-jwt
```
`--no-verify-jwt` en el webhook es necesario: Mercado Pago no envía sesión de usuario (la seguridad la dan la firma y la consulta directa a la API de MP).

## 4. Hacerte administrador
1. Publicá la app, abrí la web y **registrate con tu email** (creá tu cuenta normal).
2. En Supabase → SQL Editor ejecutá (con tu email):
   ```sql
   update public.profiles set is_admin = true where email = 'TU_EMAIL';
   ```
3. Entrá a `https://tu-sitio/admin.html` con ese email: ves usuarios, quién está activo, **cuántos días le quedan a cada uno**, pagos, ingresos, y podés sumar días a mano (cortesías o correcciones) o exportar a CSV.

## 5. Probarlo antes de cobrar de verdad
1. Con credenciales de **prueba** de Mercado Pago, registrá un usuario, elegí un plan y pagá con una tarjeta de prueba.
2. Verificá que en `admin.html` aparezca el pago y los días restantes.
3. Recién después cargá el Access Token de producción (`supabase secrets set MP_ACCESS_TOKEN=...`).

## Cómo funciona
- Registro e ingreso: email + contraseña (Supabase Auth). Recuperación de contraseña por email.
- Sin suscripción activa, la app muestra la pantalla de planes. Pagar abre Mercado Pago; al aprobarse, el webhook verifica el pago directamente con la API de MP, comprueba el monto y suma el tiempo (una sola vez por pago).
- Renovar antes de vencer **suma** el tiempo restante, no lo pierde.
- Sin internet, la app abre mientras la última suscripción verificada siga vigente.
- Los datos (presupuestos, precios propios, logo) siguen guardándose en el dispositivo de cada usuario.

## Límite a tener en cuenta
Los presupuestos se calculan en el navegador, así que el bloqueo por suscripción es una barrera de uso normal, no una protección absoluta: alguien con conocimientos técnicos podría saltearla. Para el tipo de producto es lo habitual; si más adelante lo necesitás, el siguiente paso sería guardar y calcular los presupuestos en el servidor.

## Pago manual (transferencia / efectivo)
Si un cliente te paga por fuera de Mercado Pago, entrá a `admin.html` y usá **+ días** en su fila (ej. 30 o 365).
