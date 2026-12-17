# Cómo publicar una versión nueva

Guía para el dueño del repositorio.

## Antes

1. Sube el número de versión en `JayxelLauncher.csproj` (`<Version>1.0.1</Version>`).
2. Ejecuta `COMPILAR.bat`. Al terminar, en `I:\JayxelLauncher\DESCARGA` deben estar:
   - `JayxelLauncher_Win64.zip`
   - `JayxelLauncher.exe`
3. Prepara el código fuente de MayeliX de esa versión: `MayeliX-<versión>-codigo-fuente.zip`
   (la carpeta `I:\MayeliX-Source` comprimida **sin** `target`, `.git` ni `.local`). La LGPL-3.0 obliga a ofrecerlo.
4. Anota los cambios en `CHANGELOG.md`.

## Publicar en GitHub

1. En este repositorio: **Releases → Draft a new release**.
2. **Choose a tag:** escribe `v1.0.1` y pulsa *Create new tag*.
3. **Release title:** `Jayxel Launcher 1.0.1`.
4. Pega el texto de la plantilla de abajo.
5. Arrastra los archivos con **estos nombres exactos** (la web y el botón del README dependen de ellos):
   - `JayxelLauncher_Win64.zip`
   - `JayxelLauncher.exe`
   - `MayeliX-0.1-codigo-fuente.zip`
6. Deja marcado **Set as the latest release** y pulsa **Publish release**.

El enlace `https://github.com/jayxel-launcher/descargas/releases/latest/download/JayxelLauncher_Win64.zip`
siempre descarga la última versión publicada.

## Plantilla del texto

```markdown
## Jayxel Launcher 1.0.1

### Novedades
- ...

### Arreglos
- ...

### Descargar
- **JayxelLauncher_Win64.zip** — recomendado. Extrae el .zip y abre `JayxelLauncher.exe`.
- **JayxelLauncher.exe** — el mismo programa sin comprimir.

Requisitos: Windows 10/11 de 64 bits, 4 GB de RAM.
Si Windows muestra «Windows protegió su PC»: **Más información → Ejecutar de todas formas**.

`MayeliX-0.1-codigo-fuente.zip`: código fuente del motor MayeliX (LGPL-3.0). No hace falta para jugar.

Jayxel Launcher es gratis y de código cerrado. No es un producto oficial de Minecraft.
```
