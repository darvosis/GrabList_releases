# GrabList

Plugin de [Nicotine+](https://nicotine-plus.org) con una interfaz web para
buscar y descargar los tracks de una playlist desde Soulseek. Tú eliges qué
bajar de cada track — nada se descarga solo.

> ### 📖 [Ver el tutorial visual, paso a paso](https://darvosis.github.io/GrabList_releases/tutorial/)
> La forma más fácil de arrancar si no eres técnico: instalación y primeros
> pasos, con capturas, sin salir del navegador.
>
> ¿Prefieres texto? Abre **[LEEME.txt](LEEME.txt)**: la misma guía completa,
> paso a paso (también queda una copia en `Música/DJAssist Grabber/`
> después de instalar).

> [!WARNING]
> **GrabList funciona dentro de Nicotine+, y una versión nueva de Nicotine+
> puede dejarlo sin funcionar.** Nicotine+ cambia por dentro de una versión
> a otra. Desde la v1.5 está adaptado a lo que viene en Nicotine+ 3.4, pero no
> hay garantía para las siguientes. Si después de actualizar Nicotine+
> GrabList deja de buscar o de bajar temas, escribe a
> [@darvosis](https://www.instagram.com/darvosis/) y, mientras se arregla,
> vuelve a instalar la versión anterior de Nicotine+.
>
> Estamos trabajando en una **versión standalone**, más robusta: un solo
> programa para instalar, sin Nicotine+ a la vista y sin depender de sus
> cambios.

## Instalación

**No hace falta usar la Terminal.**

1. Descarga este proyecto (desde releases en la columna de la derecha de la página) y
   descomprímelo
2. Haz doble clic en:
   - **Mac**: `Instalar.command`
   - **Windows**: `Instalar.bat`
3. Sigue las instrucciones en pantalla (si no tienes Python o Nicotine+
   instalados, el instalador te lleva a la página oficial para bajarlos)
4. En Nicotine+ → Preferencias → Compartidos, comparte tu carpeta de música
   (al menos 50 temas) y la carpeta de descargas. **Sin eso GrabList no busca
   ni baja**, y tampoco si tu subida está limitada a menos de 50 KB/s
5. Abre Nicotine+ → Preferencias → Plugins → activa **GrabList**
6. Abre [http://127.0.0.1:8765](http://127.0.0.1:8765) en el navegador

Requiere Python 3 instalado en tu computador (el instalador te avisa y te
manda a bajarlo si no lo tienes).

## Qué hace

- Importa playlists en `.txt`, `.csv`, `.m3u`, XML de Rekordbox, o directo
  desde una captura de pantalla (OCR, instalable desde la propia web la
  primera vez que subes una imagen)
- Busca en Soulseek con hasta 4 búsquedas en simultáneo (ajustable)
- Te muestra los candidatos encontrados — tú eliges cuál bajar
- Si no aparece nada en Soulseek, te arma la búsqueda en Bandcamp y
  SoundCloud
