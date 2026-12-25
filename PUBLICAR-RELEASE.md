# Cómo publicar una versión nueva

Guía para el dueño del repositorio. Ejemplo con la **1.4.0**.

## Archivos del release

Están en `JayxelLauncher\DESCARGA\`. Súbelos con **estos nombres exactos**: el launcher y la web los buscan así.

- `JayxelLauncher_Win64.zip`
- `JayxelLauncher.exe`
- `MayeliX_Win64.zip`
- `AndreyX_Win64.zip`
- `MayeliX-0.1-codigo-fuente.zip` (lo exige la LGPL-3.0)
- `AndreyX-1.8.9-codigo-fuente.zip` (lo exige la GPL-3.0)

## Orden

1. Sube al repositorio los archivos de `Repo-Descargas`, con la carpeta `capturas`.
2. En `https://github.com/chatandrerequena-afk/Jayxel-Launcher`: **Releases → Draft a new release**.
3. **Choose a tag:** `v1.4.0` → *Create new tag*. Escribe la `v` en minúscula: GitHub distingue mayúsculas.
4. **Release title:** `Jayxel Launcher 1.4.0`.
5. Pega el contenido de `RELEASE-v1.4.0.md`.
6. Arrastra los seis archivos y espera a que terminen de subir.
7. Marca **Set as the latest release** y pulsa **Publish release**.
8. Sube la web (`JayxelWeb_GitHub`) **al final**: anuncia la 1.4.0, y así la descarga ya existe.

## Para la próxima versión

1. Cambia `<Version>` en `JayxelLauncher.csproj` y compila.
2. Vuelve a crear los `.zip` de código fuente, sin `target`, `.git` ni `.local`.
3. Anota los cambios en `CHANGELOG.md` y copia `RELEASE-v1.4.0.md` con el número nuevo.
4. Actualiza `novedades.json` y `novedades.html` en la web.
