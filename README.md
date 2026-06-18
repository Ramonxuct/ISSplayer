# ISS Player · Digital Signage Hub

Interfaz de usuario de [garlic-hub](https://github.com/garlic-signage/garlic-hub)
(CMS de señalización digital autoalojado) **re-marcada como ISS Player**: tema
oscuro tipo signage, acentos azul/teal, tipografía Roboto + Bebas Neue e
iconografía Bootstrap Icons.

Aplicación **autónoma, sin dependencias ni paso de compilación**: un único
archivo `index.html` (HTML/CSS/JS plano). Su arquitectura de información,
módulos y terminología en español están **alineados con el código real de
garlic-hub** (`templates/*` + `translations/es/*`).

## Cómo usarlo

Abre `index.html` en cualquier navegador moderno (doble clic). No requiere
servidor ni instalación. Necesita conexión para cargar las fuentes de Google y
los Bootstrap Icons desde CDN.

## Estructura (fiel a garlic-hub)

Menú principal (logo → **Inicio**):

- **Inicio** — panel de control: KPIs, estado de reproductores, *Uso del
  sistema* (disco/memoria/carga) y actividad reciente.
- **Reproductor** — gestión de dispositivos: KPIs (activos / pendientes /
  desconectados) y tabla con `Estado`, `Modelo` (garlic-player, IAdea, QBic,
  Screenlite…), `UUID`, lista asignada, `Último acceso`, y acciones (enviar
  lista *push*, ir a la lista, configuración). Búsqueda y filtro de actividad.
- **Listas de reproducción** — compositor: biblioteca (*insertar medios*) y
  lista actual con duración/tamaño en vivo, modo (Interna), reproducción
  aleatoria y *Exportar para reproductor*.
- **Biblioteca de medios** — árbol de carpetas, vistas cuadrícula/lista y
  diálogo de subida con las 5 fuentes reales: Local / Externo / Cámaras /
  Transmisión de pantalla / Bibliotecas de stock.
- **Plantillas** — visión general (tabla) + **Editor de plantillas** (lienzo):
  insertar imagen/texto/formas, historial, propiedades (opacidad, sombra,
  alineación, tipografía), resolución 1920×1080, zoom y exportación.

Menú de usuario: **Acceso de usuarios** (gestión de usuarios, admin) ·
Gestionar cuenta · Cerrar sesión. Selector de idioma y pie con aviso legal +
estadísticas de ejecución, como en garlic-hub.

> Nota: la pantalla de Usuarios mantiene el modelo de roles del prototipo
> (Admin / Editor / Diseñador / Visor), no el modelo de estados de cuenta del
> garlic-hub original.

## Marca ISS

La interfaz usa la identidad real de **Intelligent Screen Services**: el acento
es el **teal de marca** (`#2BBFB3`) y la cabecera lleva el **logotipo de
cuadrícula de puntos** de ISS (recreado en SVG, también como favicon).

Todo el tema se controla desde el bloque `CONFIG` al inicio del `<script>`:

```js
const CONFIG = {
  brandName:   'ISS Player',
  accentColor: '#2bbfb3',   // teal ISS (marca)
  accentColor2:'#54d6c8',   // teal claro — para degradados
  defaultView: 'grid',      // 'grid' | 'list'
};
```

> Los hex de acento están tomados del logo de ISS (teal `#2BBFB3`, pizarra
> `#3A4A5E`). Ajústalos aquí si dispones de los valores corporativos exactos; la
> paleta base (fondos oscuros) está en las variables CSS de `#app`.

## Subir a GitHub

```bash
cd "Garlic Hub personalización"
git init
git add index.html README.md
git commit -m "ISS Player - signage hub UI"
git branch -M main
git remote add origin https://github.com/Ramonxuct/ISSplayer.git
git push -u origin main
```

## Archivos

- `index.html` — la aplicación (implementación entregable).
- `ISS Player.dc.html`, `support.js`, `screenshots/`, `.thumbnail` — el prototipo
  de diseño original de Claude Design (referencia; no son necesarios en runtime).
