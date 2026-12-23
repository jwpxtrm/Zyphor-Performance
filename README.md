 <p align="center">
  <img src="assets/logo.svg" width="100" alt="Zyphor Performance">
</p>

<h1 align="center">ZYPHOR PERFORMANCE</h1>

<p align="center">
  <strong>Unleash Your Performance.</strong>
  <br>
  Optimización de Windows diseñada para gaming.
</p>

<p align="center">
  Windows 10 · Windows 11 · Open Source
</p>

<p align="center">
  Desarrollado por <strong>Zyphor</strong>
</p>

---

## Sobre el proyecto

**Zyphor Performance** es una herramienta para Windows enfocada en mejorar la experiencia de juego mediante ajustes del sistema, administración de recursos y herramientas de rendimiento.

Su objetivo es ofrecer un entorno de optimización accesible, con controles claros para que cada usuario pueda configurar su PC según sus necesidades.

No busca aplicar cambios a ciegas: cada ajuste debe poder consultarse, verificarse y restaurarse.

## Características principales

### Rendimiento del sistema
- Administración de perfiles de rendimiento.
- Ajustes de energía y configuración de Windows.
- Optimización de memoria y recursos del sistema.
- Herramientas para reducir procesos innecesarios.
- Configuración de GPU y red.

### Gaming
- Perfiles específicos para distintos videojuegos.
- Game Boost para adaptar el sistema mientras juegas.
- Detección y administración de juegos.
- Herramienta de medición de FPS.
- Comparación de rendimiento con diferentes configuraciones.

### Personalización
- Mira personalizable con diferentes formas y colores.
- Configuración individual de las herramientas.
- Interfaz moderna con temática oscura.
- Opciones para administrar el comportamiento de la aplicación.

### Control y seguridad
- Información del hardware del equipo.
- Explicación de los ajustes disponibles.
- Verificación de los cambios realizados.
- Historial de modificaciones.
- Restauración de configuraciones anteriores.

## Diseñado para tu PC

Zyphor Performance contempla diferentes configuraciones de hardware y escenarios de uso.

Entre sus perfiles se encuentran:

| Perfil | Objetivo |
|---|---|
| Seguro | Ajustes conservadores para el uso diario. |
| Competitivo | Priorizar la experiencia durante los videojuegos. |
| Máximo | Aplicar una configuración de rendimiento más agresiva, con confirmación. |
| Portátil | Considerar las particularidades de los equipos portátiles. |
| Por videojuego | Ajustes adaptados a títulos específicos. |

Los cambios disponibles dependen del hardware y de las características de Windows.

## Filosofía de optimización

La optimización no debería significar perder el control del sistema.

Por eso, el proyecto sigue estos principios:

- **Transparencia:** explicar qué modifica cada ajuste.
- **Control:** permitir que el usuario decida qué aplicar.
- **Verificación:** comprobar si Windows aceptó los cambios.
- **Reversibilidad:** conservar la información necesaria para restaurar la configuración anterior.
- **Seguridad:** evitar modificaciones innecesarias que puedan comprometer el funcionamiento del equipo.

## Tecnologías utilizadas

El proyecto utiliza tecnologías nativas y modernas para ofrecer una aplicación de escritorio ligera.

- **Rust:** lógica del sistema y operaciones de Windows.
- **Tauri 2:** integración de la aplicación con el escritorio.
- **React 19:** interfaz de usuario.
- **TypeScript:** desarrollo de la interfaz.
- **Vite:** herramientas de desarrollo y compilación.
- **SQLite:** almacenamiento local de configuraciones y cambios.

## Estructura del proyecto

| Directorio | Descripción |
|---|---|
| `src-tauri/` | Código nativo y comunicación con Windows. |
| `ui/` | Interfaz de usuario. |
| `src-tauri/src/` | Módulos internos de Rust. |
| `ui/src/pages/` | Pantallas principales de la aplicación. |

## Requisitos

Para desarrollar y compilar el proyecto:

- Windows 10 u 11.
- Rust con MSVC Toolchain.
- Node.js 22 o superior.
- WebView2.

## Compilación

Clona el repositorio e instala las dependencias:

```powershell
npm install
```

Ejecuta la aplicación en desarrollo:

```powershell
npm run dev
```

Inicia únicamente la interfaz:

```powershell
npm run dev:ui
```

Genera la compilación:

```powershell
npm run build
```

Ejecuta las pruebas de Rust:

```powershell
cd src-tauri
cargo test
```

## Desarrollo y actualizaciones

Las versiones oficiales se publicarán mediante GitHub Releases.

Cada lanzamiento podrá incluir las novedades, correcciones y cambios incorporados a Zyphor Performance.

## Créditos y licencia

Zyphor Performance utiliza como base el proyecto [Bear Performance](https://github.com/Saayk/bear-performance).

Se conservan los avisos de autoría y las condiciones de la licencia MIT correspondientes al proyecto original.

Consulta el archivo `LICENSE` para conocer los términos completos.

---

<p align="center">
  <strong>ZYPHOR PERFORMANCE</strong>
  <br>
  <sub>Unleash Your Performance.</sub>
  <br><br>
  Developed by Zyphor.
</p>
