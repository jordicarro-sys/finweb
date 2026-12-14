# Finanzas JCB: web app (v2.0)

Es la misma app que la versión nativa 1.2, hecha como página web que se instala en la pantalla de inicio del iPhone. No caduca, no necesitas Sideloadly, SideStore ni el PC, y funciona sin conexión.

Tus datos se guardan **solo en el iPhone**. En GitHub solo está el código y, si la usas, la lista de tickers (sin cantidades ni importes).

---

## 1. Publicarla en GitHub Pages (una vez)

1. En github.com pulsa **+ → New repository**.
   - Nombre: `finanzas-web`
   - Elige **Public**. GitHub Pages es gratis solo con repositorios públicos.
   - Pulsa **Create repository**.
2. Pulsa **uploading an existing file** y arrastra **todo el contenido** del ZIP: `index.html`, `sw.js`, `manifest.webmanifest`, `icon-180.png`, `icon-512.png`, `tickers.txt`, `LEEME.md` y la carpeta `.github`.
   - Windows oculta las carpetas que empiezan por punto. Activa *Vista → Mostrar → Elementos ocultos* para ver `.github`.
3. Pulsa **Commit changes**.
4. Ve a **Settings → Pages**. En *Source* elige **Deploy from a branch**, rama **main** y carpeta **/ (root)**, y pulsa **Save**.
5. Espera 1 o 2 minutos. La app quedará en `https://TU-USUARIO.github.io/finanzas-web/`.

## 2. Instalarla en el iPhone

1. Abre esa dirección en **Safari**.
2. Pulsa **Compartir → Añadir a pantalla de inicio → Añadir**.
3. Ábrela siempre **desde el icono**. Los datos de la app del icono son distintos de los de Safari.

## 3. Pasar tus datos desde la app nativa

1. En la app nativa: **⚙️ → Hacer copia ahora**. También vale la última copia de tu carpeta *Finanzas* de iCloud Drive.
2. En la web app: **Resumen → ⚙️ → Restaurar desde archivo…** y elige el archivo `Finanzas_….json` más reciente.

Las copias son compatibles en los dos sentidos: una copia exportada desde la web también se puede restaurar en la app nativa.

## 4. Copia de seguridad

- **⚙️ → Exportar copia…** abre el menú de compartir. Elige **Guardar en Archivos → iCloud Drive → Finanzas**.
- Si pasan 7 días sin copia, el Resumen muestra un aviso con un botón para hacerla.
- Además, cada día se guarda una **copia interna** en el iPhone (se conservan las de los últimos 7 días con uso). Sirve para deshacer un borrado.
- ⚠️ Si borras el icono de la pantalla de inicio, se borran los datos. Recupéralos con *Restaurar desde archivo*.

## 5. Precios de ETF y acciones

- La cripto se actualiza directamente desde CoinGecko.
- Para ETF y acciones la app prueba varias vías. Si alguno sale con ⚠️:
  1. En la app: **⚙️ → Copiar lista de tickers**.
  2. En GitHub, abre `tickers.txt`, pulsa ✏️, pega la lista (uno por línea) y haz **Commit**.
  3. Ve a **Actions → Precios → Run workflow** para la primera descarga.
  4. Desde ese momento, GitHub actualiza esos precios cada 30 minutos de lunes a viernes, de 8:00 a 18:30 (hora de España).

## 6. Actualizar a una versión nueva

Sube el `index.html` nuevo a GitHub (encima del anterior). La próxima vez que abras la app se actualiza sola. Si no ves el cambio, ciérrala y ábrela otra vez.

## Bloqueo con Face ID

En **⚙️ → Bloqueo con Face ID**. Pide Face ID (o el código del iPhone) al abrir la app y al volver a ella.
