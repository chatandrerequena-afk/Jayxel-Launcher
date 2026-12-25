<p align="center">
  <img src="logo.png" alt="Jayxel Launcher" width="140">
</p>

<h1 align="center">Jayxel Launcher</h1>

<p align="center">
  Launcher de Minecraft gratis y optimizado para PC de bajos recursos (i3 · 4 GB de RAM).<br>
  Incluye <b>MayeliX 0.1</b> (Minecraft 26.3) y <b>AndreyX 1.8.9</b> (PvP), hechos en <b>Rust</b> · Modo <b>Offline / Cracked (No-Premium)</b>.
</p>

<p align="center">
  <a href="https://github.com/chatandrerequena-afk/Jayxel-Launcher/releases/latest/download/JayxelLauncher_Win64.zip"><b>⬇ Descargar para Windows (.zip)</b></a>
  ·
  <a href="https://github.com/chatandrerequena-afk/Jayxel-Launcher/releases/latest/download/JayxelLauncher.exe">Descargar .exe</a>
  ·
  <a href="https://github.com/chatandrerequena-afk/Jayxel-Launcher/releases">Todas las versiones</a>
  ·
  <a href="https://www.instagram.com/jayxel.launcher/">Instagram</a>
  ·
  <a href="https://www.tiktok.com/@jayxel.launcher">TikTok</a>
</p>

<p align="center">
  <img src="capturas/inicio.jpg" alt="Pantalla de inicio de Jayxel Launcher 1.4.0" width="820">
</p>

## Ya disponible: versión 1.4.0

- **AndreyX abre con OpenGL**: arreglado el cierre con el modo gráfico OpenGL.
- **Actualizaciones arregladas**: MayeliX y AndreyX se actualizan solos.

También incluye lo de la 1.3.0:

- **Skins en 3D**: galería nueva y editor con botones más claros.
- **Mods en MayeliX**: busca e instala desde el launcher o desde el juego (15 mods probados).
- **AndreyX 1.8.9**: sin capa forzada, sin desenfoque en los menús y con las texturas arregladas.
- **Diseño nuevo**: animación de entrada, esquinas redondeadas y barra lateral renovada.
- **Aviso de actualización corregido**: solo aparece si tu versión es anterior.

Lista completa en [CHANGELOG.md](CHANGELOG.md).

| Versiones | Nueva instancia |
|---|---|
| ![Versiones](capturas/versiones.jpg) | ![Nueva instancia](capturas/nueva-instancia.jpg) |
| **Skins en 3D** | **Mods de MayeliX** |
| ![Skins](capturas/skins.jpg) | ![Mods](capturas/mods-mayelix.jpg) |
| **MayeliX 0.1** | **AndreyX 1.8.9** |
| ![MayeliX](capturas/mayelix.jpg) | ![AndreyX](capturas/andreyx.jpg) |

> **Aviso: este repositorio NO contiene el código fuente de Jayxel Launcher.**
> Jayxel Launcher es software **gratuito y cerrado** (no es open source). Aquí solo se publican
> las descargas oficiales (en *Releases*), la licencia de uso y una explicación general de cómo funciona.
> Lee [LICENSE.md](LICENSE.md) antes de usarlo.

> **Importante — Solo modo Offline / Cracked (No-Premium):**
> Jayxel Launcher **NO tiene soporte para cuentas Premium de Microsoft**.
> Solo funciona con nombre de jugador en **modo Offline / Cracked**, lo que te permite jugar
> **un jugador** y en **servidores multijugador con Offline Mode (No-Premium)** habilitado.

## Descargar e instalar

1. Descarga **`JayxelLauncher_Win64.zip`** desde [Releases (última versión)](https://github.com/chatandrerequena-afk/Jayxel-Launcher/releases/latest).
2. Clic derecho en el `.zip` → **Extraer todo**.
3. Abre **`JayxelLauncher.exe`**.
   Si Windows muestra «Windows protegió su PC», pulsa **Más información → Ejecutar de todas formas**
   (normal en programas nuevos sin firma digital).
4. Sigue la bienvenida: escribe tu nombre, elige versión y RAM, y pulsa **JUGAR**.

El enlace `/releases/latest/download/...` **siempre descarga la última versión publicada**.

## Requisitos

| | Mínimo | Recomendado |
|---|---|---|
| Sistema | Windows 10 de 64 bits | Windows 11 de 64 bits |
| Procesador | Intel Core i3 o equivalente | i5 / Ryzen 5 |
| RAM | 4 GB | 8 GB |
| Espacio | 2 GB libres por versión | SSD |
| Internet | Para la primera descarga de cada versión | — |

No hace falta instalar Java ni .NET en la versión Portable/All-in-One: el launcher descarga Java automáticamente.

## Qué hace

- **Java automático:** instala la versión exacta de Java para cada versión de Minecraft.
- **Optimización y Modo PC patata:** detecta tu CPU/RAM/GPU y permite quitar animaciones, fondo, sombras y scroll suave para consumir el mínimo.
- **Fabric (con mods o limpio sin mods), Legacy Fabric, Forge, NeoForge y Quilt.**
- **Verificador de mods (`ModChecker`):** comprueba `.jar` corruptos, versión de Minecraft, loader, Java, dependencias y compatibilidad con tu PC.
- **Diagnóstico automático sin IA (`ErrorDoctor`) + botón Logs:** lee `latest.log`, `crash-reports` y códigos de salida para decirte la causa y solución con reparación de 1 clic.
- **Mods y modpacks** con sus dependencias incluidas desde Modrinth.
- **Skins 3D** con editor integrado.
- **Instancias separadas** y **elección de disco** donde guardar el juego.
- **MayeliX 0.1:** motor nativo hecho en **Rust** para Minecraft 26.3, con mods propios.
- **AndreyX 1.8.9:** cliente PvP nativo hecho en **Rust**, con más de 61 mods integrados.

### Tiempos medidos

| | Tarda en abrir | Memoria reservada |
|---|---|---|
| Launcher | 1,9 s | 324 MB |
| AndreyX 1.8.9 | 1,1 s | 1505 MB dentro de un mundo |
| MayeliX 0.1 | 4,7 s | 1129 MB dentro de un mundo |

Medido en un i7-10700 con GTX 1660 SUPER y 32 GB de RAM, hasta la primera imagen. La primera vez tarda más, y en otros PC las cifras cambian.

Explicación general de cómo funciona por dentro: [COMO-FUNCIONA.md](COMO-FUNCIONA.md).

## Estructura de este repositorio

```
README.md               Esta página
LICENSE.md              Licencia de uso de Jayxel Launcher (software cerrado, gratuito)
COMO-FUNCIONA.md        Cómo funciona por dentro (explicación general, sin código real)
AVISOS-DE-TERCEROS.md   Componentes de terceros y sus licencias obligatorias
LICENSE-LGPL-3.0.txt    Texto completo de la LGPL-3.0 (aplica solo al motor MayeliX)
LICENSE-GPL-3.0.txt     Texto completo de la GPL-3.0 (aplica solo a AndreyX)
CHANGELOG.md            Cambios de cada versión
RELEASE-v1.4.0.md       Texto del release 1.4.0
PUBLICAR-RELEASE.md     Guía interna para publicar una versión nueva
capturas/               Imágenes de esta página
logo.png                Logo
```

Las descargas están en la sección **Releases** (no dentro de los archivos del repositorio).

## Licencia

- **Jayxel Launcher** (el programa del launcher): © 2026 Jayxel Launcher. Todos los derechos reservados.
  Gratis para uso personal. No se permite modificarlo, copiarlo para redistribuirlo ni venderlo. Ver [LICENSE.md](LICENSE.md).
- **MayeliX 0.1** (motor nativo hecho en **Rust**, incluido por separado): bajo **LGPL-3.0**.
- **AndreyX 1.8.9** (cliente PvP hecho en **Rust**, incluido por separado): bajo **GPL-3.0**.
  Los avisos y atribuciones requeridos por las licencias de terceros están en [AVISOS-DE-TERCEROS.md](AVISOS-DE-TERCEROS.md).

## Aviso legal

Jayxel Launcher **no es un producto oficial de Minecraft**. No está aprobado ni afiliado con **Mojang AB** ni **Microsoft**.
Minecraft es una marca comercial de Mojang AB.
**No hay soporte para cuentas Premium de Microsoft**: el launcher funciona **únicamente en modo Offline / Cracked (No-Premium)**, compatible con un jugador y servidores multijugador en *Offline Mode*.
El launcher no distribuye archivos propietarios de Minecraft: los descarga cuando corresponde desde los servidores oficiales.

## Soporte

¿Problemas o ideas? Escríbenos por [Instagram](https://www.instagram.com/jayxel.launcher/) o
[TikTok](https://www.tiktok.com/@jayxel.launcher), o abre un *Issue* en este repositorio.
