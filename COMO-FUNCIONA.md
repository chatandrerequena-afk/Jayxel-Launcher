# Cómo funciona Jayxel Launcher

Explicación general para curiosos. **No es el código real** del launcher: los fragmentos son
*pseudocódigo* simplificado para mostrar la idea.

## Las piezas

```
┌──────────────────────────── JayxelLauncher.exe ────────────────────────────┐
│                                                                            │
│  Interfaz (WPF, .NET 8)   ──►  Gestor de instancias  ──►  Iniciador        │
│   inicio, versiones,           una carpeta por            arma el comando  │
│   mods, skins, ajustes,        versión: mundos,           y abre el juego  │
│   logs y Modo PC patata        mods, opciones                  │           │
│                                                                │           │
│  Hardware + ModChecker    ──► Perfil / Diagnóstico  ───────────┤           │
│   CPU, RAM, GPU, .jar          ErrorDoctor sin IA              │           │
│                                                                ▼           │
│  MayeliX 0.1 (Rust)       ──────────────►  Java / Minecraft (Offline)      │
│                                            o  mayelix.exe (nativo)         │
└────────────────────────────────────────────────────────────────────────────┘
         │                        │                        │
   Descargas MC            Adoptium (Java)          Modrinth (mods)
```

## 1. Primera vez

Al abrirlo por primera vez, el asistente de bienvenida pregunta tu nombre offline (sin contraseña ni cuenta Microsoft), las versiones y la RAM.

```
al_abrir():
    si es la primera vez -> mostrar bienvenida
    si MayeliX ya viene incluido -> extraerlo en segundo plano
```

## 2. Ajuste según tu PC y Modo PC patata

El launcher detecta tu procesador, RAM y GPU y elige un perfil (*patata*, *básica*, *media* o *alta*).
Además puedes activar el **Modo PC patata** para quitar animaciones, fondo, sombras y scroll suave del propio launcher.

```
nivel = clasificar(procesador, ram_total, gpu)
ram_juego = parte_segura_de(ram_libre, nivel)
si modo_patata -> quitar animaciones, fondo, sombras y scroll suave
```

## 3. Jugar (Java — Solo modo Offline / Cracked)

1. Revisa los archivos de la versión elegida.
2. Descarga automáticamente la versión exacta de Java desde Adoptium.
3. Si elegiste **Fabric (con mods o limpio sin mods)**, Legacy Fabric, Forge, NeoForge o Quilt, lo instala en esa instancia.
4. Inicia el juego en **modo Offline / Cracked** (un jugador o servidores con *Offline Mode*). **No hay login Microsoft / Premium.**

## 4. Jugar con MayeliX 0.1 (Rust)

**MayeliX 0.1** es un motor nativo **hecho en Rust** para Minecraft 26.3. Se ejecuta como un programa independiente (`mayelix.exe`), con arranque rápido y bajo consumo de RAM. La primera vez prepara los recursos con `mayelix-prepare.exe` y JDK 25; después solo comprueba y juega.

**Mods de MayeliX:** el launcher y el juego muestran solo mods probados con este motor. Los mods de Fabric o Forge no son compatibles.

## 5. Jugar con AndreyX 1.8.9 (Rust)

**AndreyX 1.8.9** es un cliente PvP nativo **hecho en Rust**. El launcher lo descarga cuando lo pides y lo abre como un programa independiente (`andreyx.exe`). Usa los archivos de Minecraft 1.8.9 que ya tiene el launcher.

## 6. Verificador de mods y diagnóstico sin IA

- **ModChecker:** inspecciona cada `.jar` (corruptos, loader, versión de Minecraft, Java mínimo, dependencias, duplicados y requisitos de RAM/GPU).
- **ErrorDoctor:** lee `latest.log`, `crash-reports`, `hs_err_pid*.log` y códigos de salida sin IA para dar causa exacta, solución y reparación de 1 clic.
- **Botón Logs:** acceso directo al lado de **Consola** para abrir y analizar registros al instante.

## 7. Tus datos

- Todo (instancias, mundos, skins, ajustes) se guarda **en tu PC**, en el disco que elijas.
- El launcher no tiene anuncios ni recoge datos personales.
- Solo se conecta a internet para descargar archivos de juego, Java, mods, estado de servidores y comprobar la última versión publicada.
