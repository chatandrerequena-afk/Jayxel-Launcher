# Cómo publicar una versión nueva

Guía para el dueño del repositorio.

## Antes

1. Sube el número de versión en `JayxelLauncher.csproj` (`<Version>1.0.1</Version>`).
2. Ejecuta `COMPILAR_OPTIMIZADO.bat` (o `COMPILAR.bat`). En `JayxelLauncher\DESCARGA\` deben quedar:
   - `JayxelLauncher_Win64.zip`
   - `JayxelLauncher.exe`
   - `MayeliX_Win64.zip`
3. Prepara el código fuente de MayeliX de esa versión: `MayeliX-<versión>-codigo-fuente.zip`
   (la carpeta `MayeliX-Source` comprimida **sin** `target`, `.git` ni `.local`). La licencia LGPL-3.0 requiere ofrecerlo.
4. Anota los cambios en `CHANGELOG.md`.

## Publicar en GitHub

1. En `https://github.com/chatandrerequena-afk/Jayxel-Launcher`: **Releases → Draft a new release**.
2. **Choose a tag:** escribe `v1.0.1` y pulsa *Create new tag*.
3. **Release title:** `Jayxel Launcher 1.0.1`.
4. Pega el texto de la plantilla de abajo.
5. Arrastra los archivos con **estos nombres exactos** (la web los detecta automáticamente):
   - `JayxelLauncher_Win64.zip`
   - `JayxelLauncher.exe`
   - `MayeliX_Win64.zip`
   - `MayeliX-0.1-codigo-fuente.zip`
6. Deja marcado **Set as the latest release** y pulsa **Publish release**.

El enlace `https://github.com/chatandrerequena-afk/Jayxel-Launcher/releases/latest/download/JayxelLauncher_Win64.zip`
(y la API `/releases/latest` que lee la web) **siempre usan la última versión publicada**.

## Plantilla del texto

```markdown
## Jayxel Launcher 1.0.1

### Novedades
- ...

### Arreglos
- ...

### Descargar
- **JayxelLauncher_Win64.zip** — recomendado. Extrae el `.zip` y abre `JayxelLauncher.exe`.
- **JayxelLauncher.exe** — el mismo programa sin comprimir.
- **MayeliX_Win64.zip** — motor nativo MayeliX 0.1 (hecho en Rust) para Minecraft 26.3.

Requisitos: Windows 10/11 de 64 bits, 4 GB de RAM.
Si Windows muestra «Windows protegió su PC»: **Más información → Ejecutar de todas formas**.

> Solo modo **Offline / Cracked (No-Premium)**. No hay soporte para cuentas Premium de Microsoft.
> Compatible con un jugador y servidores multijugador en *Offline Mode*.
> Jayxel Launcher no está afiliado ni aprobado por Mojang AB o Microsoft.

`MayeliX-0.1-codigo-fuente.zip`: código fuente del motor MayeliX (LGPL-3.0). No hace falta para jugar.
```
