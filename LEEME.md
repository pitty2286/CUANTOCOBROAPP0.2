# Cuanto Cobro App

Aplicación web progresiva (PWA) para armar presupuestos de mano de obra y materiales, pensada para trabajadores independientes y contratistas. Funciona en el celular, se instala como app y sin conexión.

## Funciones
- **Mi empresa:** nombre, rubro/matrícula/CUIT, teléfono, email, datos de pago y **logo propio**. El logo del cliente es el que aparece en el PDF; si no carga ninguno, se usa el logo de Cuanto Cobro App.
- **PDF profesional:** encabezado con logo, datos del cliente, tabla de mano de obra y materiales (con saltos de línea y varias páginas), totales, anticipo y saldo, condiciones, datos de pago y líneas de firma. Se descarga con **Descargar PDF** o se comparte con **Enviar por WhatsApp**.
- **Numeración automática** de presupuestos y fecha de validez calculada.
- **Lista de precios** de mano de obra con búsqueda (sin importar los acentos), precios propios (✎) e ítems propios que se conservan al actualizar.
- **Actualización mensual automática** de `prices.json` con `tools/update_prices.py` y el workflow `.github/workflows/actualizar-precios.yml`.
- **Registro, suscripción y cobro** con Mercado Pago, y **panel de administración** (`admin.html`) con usuarios y días de suscripción restantes. Ver `CONFIGURAR-COBROS.md`.

## Cuentas y suscripción
El acceso se maneja con cuentas (email + contraseña) en Supabase. Los presupuestos siguen guardándose solo en el dispositivo de cada usuario. Guía completa de configuración: `CONFIGURAR-COBROS.md`.

## Publicación en GitHub Pages
1. Subí todos los archivos a un repositorio de GitHub.
2. Entrá a **Settings → Pages** y elegí **Deploy from a branch** (`main` / `/(root)`).
3. Verificá en **Settings → Actions → General → Workflow permissions** que **Read and write permissions** esté habilitado para que el workflow mensual pueda actualizar `prices.json`.
4. Si cambiás íconos o archivos estáticos, subí el número de `CACHE_NAME` en `sw.js` para que los celulares descarguen la versión nueva.

## Créditos de los precios
Precios de referencia de mano de obra: [AppMaestro](https://appmaestro.com.ar/precios/mano-de-obra/), licencia [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). La licencia exige mantener esta atribución (está en el pie de la app).
