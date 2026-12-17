<p align="center">
  <img src="logo.png" alt="Jayxel Launcher" width="140">
</p>

<h1 align="center">Jayxel Launcher</h1>

<p align="center">
  Launcher de Minecraft gratis y optimizado para PC de bajos recursos (i3 · 4 GB de RAM).<br>
  Incluye el motor nativo <b>MayeliX 0.1</b>.
</p>

<p align="center">
  <a href="https://github.com/jayxel-launcher/descargas/releases/latest/download/JayxelLauncher_Win64.zip"><b>⬇ Descargar para Windows (.zip)</b></a>
  ·
  <a href="https://github.com/jayxel-launcher/descargas/releases">Todas las versiones</a>
  ·
  <a href="https://www.instagram.com/jayxel.launcher/">Instagram</a>
  ·
  <a href="https://www.tiktok.com/@jayxel.launcher">TikTok</a>
</p>

---

> **Aviso: este repositorio NO contiene el código fuente de Jayxel Launcher.**
> Jayxel Launcher es software **gratuito pero cerrado** (no es open source). Aquí solo se publican
> las descargas oficiales (en *Releases*), la licencia de uso y una explicación general de cómo funciona.
> Lee [LICENSE.md](LICENSE.md) antes de usarlo.

## Descargar e instalar

1. Descarga **`JayxelLauncher_Win64.zip`** desde [Releases](https://github.com/jayxel-launcher/descargas/releases/latest).
2. Clic derecho en el .zip → **Extraer todo**.
3. Abre **`JayxelLauncher.exe`**.
   Si Windows muestra «Windows protegió su PC», pulsa **Más información → Ejecutar de todas formas**
   (pasa con programas nuevos que aún no tienen firma digital).
4. Sigue la bienvenida: escribe tu nombre, elige versión y RAM, y pulsa **JUGAR**.

Descarga solo desde este repositorio o desde la web oficial. Cualquier otra copia puede estar modificada.

## Requisitos

| | Mínimo | Recomendado |
|---|---|---|
| Sistema | Windows 10 de 64 bits | Windows 11 de 64 bits |
| Procesador | Intel Core i3 o equivalente | i5 / Ryzen 5 |
| RAM | 4 GB | 8 GB |
| Espacio | 2 GB libres por versión | SSD |
| Internet | Para la primera descarga de cada versión | — |

No hace falta instalar Java ni .NET: el launcher trae lo que necesita y descarga Java solo.

## Qué hace

- **Java automático:** instala la versión correcta de Java para cada versión de Minecraft.
- **Optimización según tu PC:** detecta tu procesador y RAM y ajusta el juego (Sodium y opciones de rendimiento).
- **Fabric, Forge y Quilt** con un clic.
- **Mods y modpacks** con sus dependencias incluidas.
- **Skins 3D** con editor.
- **Instancias separadas:** cada versión con sus propios mundos y mods.
- **Elige el disco** donde guardar el juego.
- **MayeliX 0.1:** motor nativo para jugar la versión 26.3 con más FPS en PCs modestas.

Explicación general de cómo funciona por dentro: [COMO-FUNCIONA.md](COMO-FUNCIONA.md).

## Estructura de este repositorio

```
README.md               Esta página
LICENSE.md              Licencia de uso de Jayxel Launcher (software cerrado, gratuito)
COMO-FUNCIONA.md        Cómo funciona por dentro (explicación general, sin código real)
AVISOS-DE-TERCEROS.md   Componentes de terceros y sus licencias (incluye MayeliX / LGPL-3.0)
LICENSE-LGPL-3.0.txt    Texto completo de la LGPL-3.0 (aplica solo al motor MayeliX)
CHANGELOG.md            Cambios de cada versión
PUBLICAR-RELEASE.md     Guía interna para publicar una versión nueva
logo.png                Logo
```

Las descargas **no** están en los archivos del repositorio: están en la sección **Releases**.

## Licencia

- **Jayxel Launcher** (el programa del launcher): © 2026 Jayxel Launcher. Todos los derechos reservados.
  Gratis para uso personal. No se permite modificarlo, copiarlo para redistribuirlo ni venderlo. Ver [LICENSE.md](LICENSE.md).
- **MayeliX 0.1** (el motor incluido): versión modificada de [Horizon](https://github.com/horizon-rust/horizon),
  bajo **LGPL-3.0**. Ver [AVISOS-DE-TERCEROS.md](AVISOS-DE-TERCEROS.md).

## Aviso legal

Jayxel Launcher **no es un producto oficial de Minecraft**. No está aprobado ni asociado con Mojang ni Microsoft.
Minecraft es una marca de Mojang AB. Para jugar en servidores oficiales necesitas una cuenta de Minecraft comprada.
El launcher no incluye ni distribuye archivos del juego: se descargan desde los servidores oficiales de Mojang.

## Soporte

¿Problemas o ideas? Escríbenos por [Instagram](https://www.instagram.com/jayxel.launcher/) o
[TikTok](https://www.tiktok.com/@jayxel.launcher), o abre un *Issue* en este repositorio.
