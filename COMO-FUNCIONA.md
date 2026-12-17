# Cómo funciona Jayxel Launcher

Explicación general para curiosos. **No es el código real** del launcher: los fragmentos son
*pseudocódigo* simplificado para mostrar la idea, no se pueden compilar ni usar para rehacer el programa.

## Las piezas

```
┌──────────────────────────── JayxelLauncher.exe ────────────────────────────┐
│                                                                            │
│  Interfaz (WPF, .NET 8)   ──►  Gestor de instancias  ──►  Iniciador        │
│   inicio, versiones,           una carpeta por            arma el comando  │
│   mods, skins, ajustes         versión: mundos,           y abre el juego  │
│                                mods, opciones                  │           │
│  Detector de hardware ──► Perfil de rendimiento ───────────────┤           │
│   CPU, RAM, GPU               RAM, Sodium, ajustes             │           │
│                                                                ▼           │
│  Paquete MayeliX 0.1 (incluido) ──────────────►  Java / Minecraft vanilla  │
│                                                  o  mayelix.exe (nativo)   │
└────────────────────────────────────────────────────────────────────────────┘
         │                        │                        │
   Mojang (juego)         Adoptium (Java)        Modrinth (mods)
```

## 1. Primera vez

Al abrirlo por primera vez, el asistente de bienvenida pregunta tu nombre, la versión y la RAM.
El motor MayeliX va dentro del .exe y se prepara solo en segundo plano.

```
al_abrir():
    si es la primera vez -> mostrar bienvenida
    si el paquete MayeliX incluido es nuevo -> extraerlo en segundo plano
```

## 2. Ajuste según tu PC

El launcher mira tu procesador y tu RAM y elige un nivel (bajo, medio o alto). Con eso decide
cuánta RAM darle al juego y qué opciones de rendimiento activar.

```
nivel = clasificar(procesador, ram_total)
ram_juego = parte_segura_de(ram_libre, nivel)
si nivel == bajo -> menos distancia de render, Sodium, sin efectos pesados
```

## 3. Jugar (Java)

1. Revisa qué archivos de la versión faltan y los descarga de los servidores oficiales de Mojang.
2. Si no tienes la versión de Java correcta, la descarga de Adoptium.
3. Si elegiste Fabric, Forge o Quilt, lo instala en esa instancia.
4. Arma el comando con la RAM y los ajustes de tu perfil y abre el juego.

```
jugar(instancia):
    asegurar_archivos(instancia.version)
    asegurar_java(instancia.version)
    asegurar_cargador(instancia.cargador)
    abrir_juego(instancia, perfil_de_rendimiento)
```

## 4. Jugar con MayeliX 0.1

MayeliX es un motor nativo (hecho en Rust, basado en Horizon) que reemplaza al juego en Java para
la versión 26.3. La primera vez prepara los recursos del juego a partir de los archivos oficiales;
las siguientes veces solo comprueba y juega.

```
jugar_mayelix():
    asegurar_motor_instalado()
    si faltan recursos -> descargar archivos oficiales 26.3 y prepararlos
    abrir mayelix.exe
```

## 5. Mods, modpacks y skins

- **Mods y modpacks:** se buscan en Modrinth; al instalar uno, el launcher baja también sus dependencias
  y los pone solo en la carpeta de esa instancia.
- **Skins:** se ven en 3D y se pueden editar píxel a píxel; se guardan en tu PC.

## 6. Tus datos

- Todo (instancias, mundos, skins, ajustes) se guarda **en tu PC**, en el disco que elijas.
- El launcher no tiene anuncios ni recoge datos personales.
- Solo se conecta a internet para descargar el juego, Java, mods y para mostrar el estado de servidores.
