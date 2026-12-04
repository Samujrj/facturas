# Facturas

Herramienta sencilla para hacer facturas desde el móvil y descargarlas en PDF.
Funciona sola en el navegador: no necesita servidor, ni cuenta, ni Claude.

## Qué hace

- Guarda **clientes** y **conceptos** (con su precio) para elegirlos después.
- Número de factura automático (`2026-0001`, `2026-0002`…) y fecha de hoy. Los dos se pueden cambiar.
- IVA (21 % por defecto) e IRPF opcional por factura.
- Botón **Descargar PDF**; en móviles que lo permiten, también **Compartir** (WhatsApp, correo…).
- Lista de facturas guardadas: editar, duplicar, marcar como cobrada, borrar.
- Copia de seguridad en archivo y exportación a CSV para el gestor.

## Importante

Los datos se guardan **solo en el navegador del móvil** donde se usa. Nadie más los ve, pero si se borran los datos del navegador o se cambia de móvil, se pierden. Hay que descargar una **copia de seguridad** (Ajustes) de vez en cuando.

Usa siempre el mismo navegador y la misma dirección web.

## Cómo publicarla en GitHub (gratis)

1. Entra en <https://github.com> e inicia sesión (o crea una cuenta).
2. Pulsa **New** (nuevo repositorio). Nómbralo, por ejemplo, `facturas`. Márcalo como **Public** (GitHub Pages gratis lo necesita) y pulsa **Create repository**.
3. Pulsa **uploading an existing file** y arrastra estos dos archivos: `index.html` y `jspdf.umd.min.js` (el README es opcional). Pulsa **Commit changes**.
4. Ve a **Settings → Pages**. En *Source* elige **Deploy from a branch**, rama **main** y carpeta **/ (root)**. Pulsa **Save**.
5. Espera 1-2 minutos. Arriba de esa misma página aparecerá la dirección: `https://TU-USUARIO.github.io/facturas/`.
6. Abre esa dirección en el móvil. Para tenerla como una app: en Safari (iPhone) **Compartir → Añadir a pantalla de inicio**; en Chrome (Android) **menú ⋮ → Añadir a pantalla de inicio**.

> Aunque el repositorio sea público, los datos de las facturas **no** están en él: solo se guardan en el móvil de quien las hace.

## Uso en local

Se puede abrir `index.html` directamente en el navegador del ordenador, sin internet.

## Notas

- Esta herramienta no es un programa de facturación certificado (Verifactu). Consulta con el gestor si te afecta.
- Si la factura lleva IRPF o requiere una mención especial (por ejemplo, inversión del sujeto pasivo), usa el campo **Notas**.

## Licencia de terceros

El PDF se genera con [jsPDF](https://github.com/parallax/jsPDF) (licencia MIT), incluido en el archivo `jspdf.umd.min.js`.
