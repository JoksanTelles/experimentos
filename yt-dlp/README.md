# ¿Qué es yt-dlp?

`yt-dlp` es un fork actualizado y mejorado de `youtube-dl`. Soporta más sitios, es más rápido, permite descargas segmentadas, mejor manejo de subtítulos, cookies, formatos de audio/video y más.

Ideal para desarrolladores, creadores de contenido, periodistas, docentes, archivistas y automatizadores.

---

## 1. INSTALACIÓN

### 1.1 Crea un entorno virtual
    
    ``` bash
    python3 -m venv
    source .venv/bin/activate # Mac
    .venv\Scripts\activate # Windows
    ```

### 1.2 Instala lo necesario

Para esto actualizamos `pip` y luego instalamos `yt-dlp`.

``` bash
pip install -U pip /
pip install -U yt-dlp
```

En caso de no tener `ffmpeg` deberás intalarlo por medio de `brew` si ya lo tienes instalado o manualmente en otro caso.

```bash
brew install ffmpeg
```

---

## 2. COMANDOS BÁSICOS

### 2.1 Descargar video

    2.1.1 Descargar video completo

    ```bash
    yt-dlp "https://www.youtube.com/watch?v=VIDEO_ID"
    ```

    2.1.2 Descargar video + formato específico

    ```bash
    yt-dlp --merge-output-format mp4 "https://www.youtube.com/watch?v=VIDEO_ID"
    ```

    2.1.3 Elegir calidad de video específica

    ```bash
    yt-dlp -f "bestvideo[height<=720]+bestaudio/best[height<=720]" URL
    ```

    2.1.4 Descargar videos con sesión iniciada (cookies del navegador)

    Útil para videos privados, con restricción de edad o listas privadas.

    ```bash
    yt-dlp --cookies-from-browser chrome "URL"
    ```

    > Cambia `chrome` por `safari`, `edge`, etc.

### 2.2 Descargar audio

    2.2.1 Descargar audio completo

    ``` bash
    yt-dlp -x --audio-format "https://www.youtube.com/watch?v=VIDEO_ID"
    ```

    2.2.2 Descargar audio + formato específico

    ``` bash
    yt-dlp -x --audio-format mp3 "https://www.youtube.com/watch?v=VIDEO_ID"
    ```



### 2.3 Descargar subtítulos

    2.3.1 Descargar todos los subtítulos

    ```bash
    yt-dlp --write-subs --write-auto-subs --sub-langs "es,en" --skip-download "URL"
    ```

    2.3.2 Ver lista de subtítulos disponibles

    ``` bash
    yt-dlp --list-subs "https://www.youtube.com/watch?v=VIDEO_ID"
    ```

    2.3.3 Convertir a `.srt` automáticamente

    ```bash
    yt-dlp --convert-subs srt --write-auto-subs --sub-langs "es" --skip-download "URL"
    ```

## OPCIONES AVANZADAS

| Opción                           | Descripción                                    |
| -------------------------------- | ---------------------------------------------- |
| `-o "%(title)s.%(ext)s"`         | Personaliza el nombre del archivo.             |
| `--playlist-items 1,3,5`         | Descarga solo ciertos videos de una playlist.  |
| `--merge-output-format mp4`      | Fuerza el formato de salida.                   |
| `--sleep-requests 3`             | Espera entre solicitudes (evita bloqueos 429). |
| `--download-archive archivo.txt` | Evita descargar videos duplicados.             |

---

## CASOS DE USO REALES

* **Docentes**: bajar clases con subtítulos y adaptarlas.
* **Creadores**: extraer solo audio o clips en 720p.
* **Desarrolladores**: integrar en flujos de Python o Node.js.
* **Analistas**: generar transcripciones en lote para NLP.

---

## RECURSOS

* Repo oficial: [https://github.com/yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp)
* Lista de sitios soportados: `yt-dlp --list-extractors`
* Formatos disponibles de un video: `yt-dlp -F URL`
* Subtítulos disponibles: `yt-dlp --list-subs URL`
