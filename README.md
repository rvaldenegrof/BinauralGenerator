# Binaural Generator

> Plugin de audio VST3/AU en C++/JUCE que genera frecuencias binaurales e isocrónicas.

## Descripción

Generador de **frecuencias binaurales** empaquetado como plugin de audio VST3 y AU, además de aplicación standalone. Construido con JUCE y CMake, multiplataforma (macOS, Windows y Linux).

Incluye exportación de audio y soporte de codificación MP3 mediante LAME.

## Stack

- C++17
- JUCE 8.0+
- CMake 3.22+
- Formatos VST3, AU y Standalone
- LAME (exportación MP3)

## Artefactos generados

| Formato | Ruta |
|---|---|
| VST3 | `build/BinauralGenerator_artefacts/Release/VST3/Binaural Generator.vst3` |
| AU (macOS) | `build/BinauralGenerator_artefacts/Release/AU/Binaural Generator.component` |
| Standalone | `build/BinauralGenerator_artefacts/Release/Standalone/Binaural Generator.app` |

## Requisitos

- CMake 3.22 o superior
- JUCE 8.0+ disponible en `../JUCE`
- Compilador C++17: Xcode 12.4+ (macOS), Visual Studio 2019+ (Windows) o GCC 7+/Clang 6+ (Linux)

## Instalación y uso

```bash
mkdir build && cd build
cmake ..
cmake --build . --config Release
```

## Estructura del proyecto

```
Migrations/
    Source/
    ARCHITECTURE.md
    BUILD_GUIDE.md
    CMakeLists.txt
    README.md
Source/
    BinauralGenerator.cpp
    BinauralGenerator.h
    BinauralOscillator.cpp
    BinauralOscillator.h
    PluginEditor.cpp
    PluginEditor.h
    PluginProcessor.cpp
    PluginProcessor.h
    ...
.gitignore
ANALISIS_EXPORTACION.md
ARQUITECTURA_Y_FLUJO.md
CMakeLists.txt
INICIO_RAPIDO.md
INSTALACION_LAME.md
README.md
```

## Notas

- Documentación adicional en `ARQUITECTURA_Y_FLUJO.md`, `INICIO_RAPIDO.md`, `INSTALACION_LAME.md` y `ANALISIS_EXPORTACION.md`.
- `Migrations/` contiene notas del proceso de migración del proyecto.
