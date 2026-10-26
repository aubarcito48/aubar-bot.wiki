# Aubar Bot — Wiki

Bienvenido a la documentación de **Aubar Bot**, un bot de escritorio en desarrollo que utiliza un avatar de Kirby en una pantalla Waveshare ESP32-S3.

El proyecto avanza por etapas: primero el personaje en la pantalla, después más expresiones e interacción, y finalmente conversación por voz desde la PC.

## Estado actual

La primera versión permite:

- Mostrar el avatar en la pantalla.
- Ejecutar un parpadeo automático.
- Cargar el firmware por USB.
- Funcionar de forma autónoma una vez programada la placa.

La conversación por voz y el control desde la PC todavía están pendientes.

## Primeros pasos

Para preparar y ejecutar el proyecto:

1. Conseguir el hardware indicado.
2. Descargar el repositorio.
3. Instalar Arduino IDE y el soporte ESP32.
4. Configurar la placa.
5. Compilar y cargar el firmware por USB.

Las instrucciones completas están en la [guía de instalación y carga](https://github.com/aubarcito48/aubar-bot/blob/master/readme.md#instalación-y-carga).

## Hardware

| Elemento | Descripción |
| --- | --- |
| Placa | Waveshare ESP32-S3-LCD-1.47B |
| Pantalla | LCD de 1,47 pulgadas, 172 × 320 píxeles |
| Controlador de pantalla | ST7789 |
| Memoria flash | 16 MB |
| PSRAM | 8 MB |
| Conexión | Cable USB-C con transferencia de datos |

Consultar la [documentación oficial de la placa](https://docs.waveshare.com/ESP32-S3-LCD-1.47B).

## Herramientas

- [Arduino IDE 2](https://www.arduino.cc/en/software/): entorno de compilación y carga.
- [Arduino ESP32 de Espressif](https://docs.espressif.com/projects/arduino-esp32/en/latest/installing.html): soporte para la placa. Versión validada: **3.3.8**.
- [Bible Strong Avatar Lab](https://avatars.bible-strong.app/): herramienta utilizada para crear y exportar el avatar.
- [Arduino CLI](https://docs.arduino.cc/arduino-cli/): alternativa opcional para trabajar desde la terminal.
- [Python 3](https://www.python.org/downloads/): opcional, para regenerar los datos del avatar.

## Cómo funciona

El firmware dibuja una adaptación del personaje y modifica la apertura de los ojos para producir el parpadeo.

Los datos del avatar están incluidos en el código. No hace falta ejecutar la aplicación web de Avatar Lab ni instalar React o Angular.

Después de cargar el programa, la placa solo necesita alimentación por USB para mostrar el personaje.

## Código y documentación

- [Repositorio principal](https://github.com/aubarcito48/aubar-bot)
- [README: requisitos, instalación y solución de problemas](https://github.com/aubarcito48/aubar-bot/blob/master/readme.md)
- [Firmware de Kirby](https://github.com/aubarcito48/aubar-bot/tree/master/firmware/KirbyPantalla)
- [Avatar original](https://github.com/aubarcito48/aubar-bot/tree/master/avatar-original)
- [Herramientas de generación](https://github.com/aubarcito48/aubar-bot/tree/master/tools)

## Próximas etapas

- Incorporar miradas y expresiones.
- Controlar el personaje desde la PC por USB.
- Animar la boca.
- Integrar el micrófono y los parlantes de la PC.
- Conectar un servicio de conversación con IA.

Estas funcionalidades forman parte del desarrollo previsto y pueden cambiar.