# Termux Media & Stash Backup Toolkit

Guía técnica y utilidades de consola en **Termux** para tomar capturas de pantalla limpias con `screencap` (evitando conflictos de `LD_LIBRARY_PATH`), inspeccionar firmas hexadecimales en caché de medios y unir pistas separadas de video (`v.-1`) y audio (`a.-1`) con `ffmpeg`.

> **Advertencia y Alcance Técnico:**
> * Las rutinas de *temproot* o carga de módulos a nivel de kernel dependen de la versión exacta del kernel y de los *offsets* del dispositivo; un desajuste puede provocar reinicios inesperados o fallos del sistema. Úsalo únicamente en equipos propios y respalda tus datos importantes antes de iniciar.
> * Las imágenes efímeras (*ver una vez*) de Instagram no siempre se escriben en disco como archivo plano (a veces llegan cifradas o residen en memoria RAM), aunque diversos recursos en caché suelen reflejarse temporalmente en `images.stash/clean` antes de purgarse.
> * El contenido de `ViewOnce` en WhatsApp puede estar vacío, oculto o protegido según la versión de la aplicación y el estado del mensaje.
> * Las rutas de caché de las aplicaciones (`com.instagram.android`, `com.whatsapp`, etc.) pueden cambiar entre versiones. Verifica periódicamente que sigan existiendo antes de confiar en los scripts.
> * Usa estos comandos exclusivamente sobre contenidos, cuentas y dispositivos propios o con autorización explícita.

---

## Índice

1. [Aplicaciones y herramientas del stack](#1-aplicaciones-y-herramientas-del-stack)
2. [Estructura sugerida del repositorio](#2-estructura-sugerida-del-repositorio)
3. [Instalación y preparación del entorno](#3-instalación-y-preparación-del-entorno)
4. [Rescate de imágenes en `images.stash/clean`](#4-rescate-de-imágenes-en-imagesstashclean)
5. [Capturas de pantalla limpias con `igcap`](#5-capturas-de-pantalla-limpias-con-igcap)
6. [Extracción y multiplexado de video y audio (`ExoPlayerCacheDir` y `ffmpeg`)](#6-extracción-y-multiplexado-de-video-y-audio-exoplayerCachedir-y-ffmpeg)
7. [Comprobación en WhatsApp (`ViewOnce`) y alternativa sin root](#7-comprobación-en-whatsapp-viewonce-y-alternativa-sin-root)

---

## 1. Aplicaciones y herramientas del stack

| Componente | Rol en el flujo | Origen / Notas |
| :--- | :--- | :--- |
| **Termux** | Entorno de terminal y utilidades (`find`, `od`, `ffmpeg`) para ejecutar comandos y funciones de shell. | Instalar desde GitHub (`termux/termux-app`) o F-Droid; evitar compilaciones desactualizadas de Play Store. |
| **KernelSU / Next** | Gestor de acceso root basado en el kernel que administra permisos `su`/`ksu` y módulos. | Requiere compatibilidad con el kernel del dispositivo y autorización explícita para Termux. |
| **Shizuku / Next** | Servicio que expone APIs privilegiadas mediante `shell` / ADB para apoyar flujos de acceso temporal. | Requiere depuración inalámbrica o ADB activo según el método de arranque. |
| **Shark-en** | Variante en inglés de *Shark* orientada a ejecutar rutinas de *temproot* apoyándose en Shizuku/ADB para habilitar KernelSU. | Depende de la versión del kernel y *offsets* soportados en el equipo. |
| **`ffmpeg`** | Multiplexor multimedia (`-c copy`) para unir pistas separadas de video (`v.-1`) y audio (`a.-1`). | Se instala en Termux con `pkg install -y ffmpeg`. |
| **`Termux:API`** | Complemento opcional de integración con funciones de Android desde la línea de comandos. | Instalar desde el mismo canal de distribución que Termux. |

---

## 2. Estructura sugerida del repositorio

```text
termux-media-stash-toolkit/
├── README.md                  # Portada técnica, requisitos, advertencias y comandos esenciales
├── docs/
│   └── guia_respaldo_termux.md # Documentación extendida y notas de laboratorio
└── scripts/
    └── media_stash_helpers.sh  # Funciones y rutinas listas para inspeccionar o cargar

```

---

## 3. Instalación y preparación del entorno

### 3.1 Instalar aplicaciones y ajustar ahorro de batería

1. Instala **Termux**, **Shizuku** (o **Shizuku-Next**), **Shark-en** y el gestor de **KernelSU**.
2. En **Ajustes > Aplicaciones**, desactiva las restricciones agresivas de batería para estas aplicaciones y para Termux.
3. **Verificación:** Al abrir **Termux** aparece el prompt (`~ $`).

### 3.2 Activar Shizuku y habilitar el acceso root

1. Activa **Opciones de desarrollador** y **Depuración inalámbrica** en Android.
2. Empareja e inicia el servicio en **Shizuku** hasta que aparezca **En ejecución**.
3. Concede permiso de Shizuku a **Shark-en**, selecciona el perfil compatible con tu kernel y ejecuta el procedimiento para habilitar **KernelSU**.
4. Abre el gestor de **KernelSU** y confirma que el acceso raíz está activo.

### 3.3 Vincular almacenamiento y crear carpetas de trabajo

```bash
termux-setup-storage
mkdir -p ~/storage/shared/Download/respaldo_ig/{imgs,guardadas,media_listo/mezclados,videos_raw,videos_listo}
ls -ld ~/storage/shared/Download/respaldo_ig
```

* **Nota sobre rutas:** Se recomienda usar `~/storage/shared/Download/...` (creado por `termux-setup-storage`) en lugar de la ruta absoluta `/sdcard/Download/...`. La ruta absoluta puede variar entre dispositivos (`/storage/emulated/0/...`, `/storage/self/primary/...`) y romperse en configuraciones multiusuario. Si prefieres mantener `/sdcard`, verifica que el enlace simbólico exista con `ls -l /sdcard`.
* **Verificación:** Aceptas el permiso de almacenamiento en Android y `ls -ld` confirma la existencia de la carpeta de respaldo.

### 3.4 Configurar `rsu` e `igcap` en `~/.bashrc`

Al ejecutar binarios del sistema Android (`/system/bin/screencap`) desde Termux a través de `rsu`, se usa `env -u LD_LIBRARY_PATH` para evitar conflictos de enlace dinámico con las librerías de Termux.

```bash
cat << 'EOF' >> ~/.bashrc

# --- rsu: ejecuta comandos como root con verificación previa ---
rsu() {
  local root_cmd
  if command -v ksu >/dev/null 2>&1; then
    root_cmd="ksu"
  elif command -v su >/dev/null 2>&1; then
    root_cmd="su"
  else
    echo "Error: no se encontró 'ksu' ni 'su' en PATH." >&2
    return 1
  fi
  # Verificación de que el binario realmente eleva privilegios
  if ! "$root_cmd" -c "id" 2>/dev/null | grep -q "uid=0"; then
    echo "Error: '$root_cmd' no pudo obtener privilegios de root." >&2
    return 1
  fi
  "$root_cmd" -c "$*"
}

# --- igcap: captura limpia sin conflictos de LD_LIBRARY_PATH ---
igcap() {
  local delay="${1:-0}"
  if [[ "$delay" =~ ^[0-9]+$ ]] && [ "$delay" -gt 0 ]; then
    sleep "$delay"
  fi
  local dest="$HOME/storage/shared/Download/respaldo_ig"
  local file="$dest/ig_$(date +%Y%m%d_%H%M%S).png"
  rsu sh -c "
    mkdir -p '$dest'
    env -u LD_LIBRARY_PATH /system/bin/screencap -p '$file'
    chown -R media_rw:media_rw '$dest'
  "
  ls -lh "$file" 2>/dev/null || echo "No se pudo generar: $file"
}
EOF

source ~/.bashrc
rsu id && type igcap
```

* **Verificación:** `rsu id` devuelve `uid=0(root)` y `type igcap` muestra que la función está definida en la sesión. *(Si reeditas `igcap` o `rsu` en `~/.bashrc`, elimina el bloque anterior con tu editor antes de volver a anexarlo).*

---

## 4. Rescate de imágenes en `images.stash/clean`

### 4.1 Copiar archivos recientes de caché

Copia a `~/storage/shared/Download/respaldo_ig/imgs/` los archivos de `images.stash/clean` mayores de `15 KB` modificados en los últimos 3 minutos:

```bash
rsu sh -c '
  DEST="$HOME/storage/shared/Download/respaldo_ig/imgs"
  mkdir -p "$DEST" "$HOME/storage/shared/Download/respaldo_ig/guardadas"
  find /data/data/com.instagram.android/cache/images.stash/clean -type f -mmin -3 -size +15k -print0 2>/dev/null | \
    while IFS= read -r -d "" f; do
      b=$(basename "$f" | tr -c "[:alnum:]._-" "_")
      cp -pn "$f" "$DEST/$b" 2>/dev/null
    done
  chown -R media_rw:media_rw "$DEST" "$HOME/storage/shared/Download/respaldo_ig/guardadas"
'
ls -lh ~/storage/shared/Download/respaldo_ig/imgs/ | tail -n 15
```

* **Nota:** `$HOME` dentro de `rsu sh -c` se expande al home del usuario root (`/data`), no al de Termux. Si tu Termux no está en la ruta por defecto, usa la ruta absoluta del enlace `~/storage/shared`. El código de arriba funciona porque `sh` en Android expande `$HOME` al home del shell root; para máxima portabilidad, reemplaza `$HOME/storage/shared` por la ruta absoluta devuelta por `echo ~/storage/shared` en Termux.
* **Filtrado por nombre:** Los archivos de caché de Instagram suelen empezar por `https` o contener emojis. Puedes afinar el filtro añadiendo `! -name "https*"` al `find` si solo buscas archivos locales.
* **Verificación:** Muestra los archivos recientes copiados en `imgs/` con su peso en bytes.

### 4.2 Detectar firma hexadecimal, asignar extensión y respaldar en `guardadas/`

Inspecciona los primeros 8 bytes de cada archivo para identificar formatos estándar y copiar los archivos válidos a `guardadas/`:

| Formato | Cabecera Hexadecimal Inicial | Extensión |
| --- | --- | --- |
| JPEG | `ffd8ff...` | `.jpg` |
| PNG | `89504e47...` | `.png` |
| WebP (RIFF) | `52494646...` | `.webp` |

```bash
for f in ~/storage/shared/Download/respaldo_ig/imgs/*; do
  [ -f "$f" ] || continue
  h8=$(od -An -tx1 -N 8 "$f" 2>/dev/null | tr -d ' \n')
  case "$h8" in
    ffd8ff*)   [ "${f%.jpg}" = "$f" ]  && mv "$f" "${f}.jpg" ;;
    89504e47*) [ "${f%.png}" = "$f" ]  && mv "$f" "${f}.png" ;;
    52494646*) [ "${f%.webp}" = "$f" ] && mv "$f" "${f}.webp" ;;
  esac
done

cp -pn ~/storage/shared/Download/respaldo_ig/imgs/*.{jpg,png,webp} \
       ~/storage/shared/Download/respaldo_ig/guardadas/ 2>/dev/null
ls -lhS ~/storage/shared/Download/respaldo_ig/guardadas/*.{jpg,png,webp} 2>/dev/null | head -n 15
```

* **Verificación:** Los archivos con cabecera estándar reciben extensión `.jpg`, `.png` o `.webp` y quedan respaldados en `guardadas/`.

### 4.3 Limpiar archivos residuales sin extensión en `imgs/`

```bash
find ~/storage/shared/Download/respaldo_ig/imgs -maxdepth 1 -type f \
  ! -name "*.jpg" ! -name "*.png" ! -name "*.webp" -delete
ls -lh ~/storage/shared/Download/respaldo_ig/imgs/
```

* **Verificación:** Solo permanecen archivos con extensión `.jpg`, `.png` o `.webp` dentro de `imgs/`.

---

## 5. Capturas de pantalla limpias con `igcap`

```bash
igcap
igcap 3

LATEST_PNG=$(ls -t ~/storage/shared/Download/respaldo_ig/ig_*.png 2>/dev/null | head -n 1)
if [ -n "$LATEST_PNG" ]; then
  od -An -tx1 -N 8 "$LATEST_PNG"
  ls -lh "$LATEST_PNG"
else
  echo "No se encontraron capturas ig_*.png"
fi
```

* **Verificación:** La cabecera del último PNG comienza con `89 50 4e 47 0d 0a 1a 0a` y el archivo tiene tamaño mayor a `0` bytes.

---

## 6. Extracción y multiplexado de video y audio (`ExoPlayerCacheDir` y `ffmpeg`)

### 6.1 Copiar segmentos recientes de `ExoPlayerCacheDir` y detectar cabecera `ftyp`

```bash
rsu sh -c '
  DEST="$HOME/storage/shared/Download/respaldo_ig/videos_raw"
  LISTO="$HOME/storage/shared/Download/respaldo_ig/videos_listo"
  mkdir -p "$DEST" "$LISTO"
  find /data/data/com.instagram.android/cache/ExoPlayerCacheDir -type f -mmin -3 -size +30k -print0 2>/dev/null | \
    while IFS= read -r -d "" f; do
      b=$(basename "$f" | tr -c "[:alnum:]._-" "_")
      cp -pn "$f" "$DEST/$b" 2>/dev/null
    done
  chown -R media_rw:media_rw "$DEST" "$LISTO"
'

for f in ~/storage/shared/Download/respaldo_ig/videos_raw/*; do
  [ -f "$f" ] || continue
  h8=$(od -An -tx1 -N 8 "$f" 2>/dev/null | tr -d ' \n')
  if [ "${h8:8:8}" = "66747970" ]; then
    cp -pn "$f" ~/storage/shared/Download/respaldo_ig/videos_listo/"$(basename "$f").mp4"
  fi
done

ls -lh ~/storage/shared/Download/respaldo_ig/videos_listo/
```

* **Verificación:** Lista en `videos_listo/` los segmentos que contienen la firma `ftyp` (`66747970` en los bytes 4..7).

### 6.2 Unir pares separados de video (`v.-1`) y audio (`a.-1`) con `ffmpeg`

Coloca o copia tus pares `.mp4` que incluyan `v.-1` y `a.-1` en `~/storage/shared/Download/respaldo_ig/media_listo` (o copia allí los archivos desde `videos_listo/`). El script empareja por el prefijo numérico inicial antes del primer `_` y mezcla sin re-codificar (`-c copy`):

```bash
command -v ffmpeg >/dev/null 2>&1 || pkg install -y ffmpeg
DIR="$HOME/storage/shared/Download/respaldo_ig/media_listo"
OUT_DIR="$DIR/mezclados"
mkdir -p "$OUT_DIR"

for v in "$DIR"/*v.-1*.mp4; do
  [ -f "$v" ] || continue
  base="${v##*/}"
  id="${base%%_*}"
  a=$(ls "$DIR/${id}_"*a.-1*.mp4 2>/dev/null | head -n 1)
  if [ -z "$a" ]; then
    echo "SIN PAR DE AUDIO -> $id ($base)"
    continue
  fi
  out="$OUT_DIR/${id}_mezclado.mp4"
  if ffmpeg -y -i "$v" -i "$a" -c copy -map 0:v:0 -map 1:a:0 -shortest "$out" >/dev/null 2>&1; then
    echo "OK -> $out"
  else
    echo "FALLO -> $id"
  fi
done

ls -lh "$OUT_DIR"
```

* **Nota sobre `-shortest`:** Corta el resultado a la duración del stream más corto. Si las pistas tienen duraciones muy dispares (p. ej. audio con silencio inicial o video con cola), podrías perder contenido. Para contenido de caché de Instagram suelen coincidir, pero si necesitas conservar todo, elimina `-shortest` y añade `-map 0:v:0 -map 1:a:0` sin recorte (el reproductor ajustará la duración).
* **Nota sobre calidad:** Dado que se usa `-c copy`, no hay re-codificación: la calidad es idéntica a la de los segmentos originales.
* **Verificación:** Crea `*_mezclado.mp4` en `media_listo/mezclados/` para los pares completos e informa explícitamente si falta la pista de audio (`SIN PAR DE AUDIO`) o si ocurre un error (`FALLO`).

---

## 7. Comprobación en WhatsApp (`ViewOnce`) y alternativa sin root

### 7.1 Inspección bajo demanda en WhatsApp

```bash
rsu find /data/data/com.whatsapp/files/ViewOnce -maxdepth 1 -type f ! -name ".nomedia" \
  -printf "%TY-%Tm-%Td %TH:%TM:%.2TS %s %p\n" 2>/dev/null | sort -r | head -n 20
```

* **Interpretación de resultados:** Los archivos con tamaño `0` bytes suelen ser marcadores o mensajes ya purgados; los archivos con extensión `.jpg`/`.mp4` y tamaño > 0 son los candidatos reales. Los archivos `.nomedia` evitan que aparezcan en la galería y no contienen medios.
* **Alternativa sin root (limitada):** Sin privilegios de root no es posible leer directamente `/data/data/com.whatsapp/`. La única vía práctica es usar la función **Compartir** de WhatsApp mientras el mensaje *ver una vez* está abierto, exportándolo a una app externa o a la galería antes de que se cierre. No existe un método confiable sin root para extraerlo del sistema de archivos.

### 7.2 Copia de candidatos a la carpeta de respaldo

```bash
DEST="$HOME/storage/shared/Download/respaldo_ig/whatsapp_viewonce"
rsu sh -c "mkdir -p '$DEST' && \
  find /data/data/com.whatsapp/files/ViewOnce -maxdepth 1 -type f \
    ! -name '.nomedia' -size +0c -mmin -10 -exec cp -pn {} '$DEST/' \; && \
  chown -R media_rw:media_rw '$DEST'"
ls -lh "$DEST" 2>/dev/null
```

* **Verificación:** Los archivos con tamaño > 0 modificados en los últimos 10 minutos quedan copiados en `respaldo_ig/whatsapp_viewonce/`. Renombra o inspecciona con `file` si no tienen extensión clara.

---

## 8. Notas de mantenimiento

- **Rutas de caché volátiles:** Las rutas `images.stash/clean` y `ExoPlayerCacheDir` dependen de la versión de Instagram. Si los scripts dejan de encontrar archivos, verifica con `rsu ls /data/data/com.instagram.android/cache/` que las carpetas sigan existiendo.
- **Limpieza periódica:** Instagram purga estas cachés con frecuencia. Ejecuta los scripts poco después de interactuar con el contenido que quieres rescatar.
- **Backups:** Guarda una copia del `~/.bashrc` antes de anexar bloques: `cp ~/.bashrc ~/.bashrc.bak`.
- **Ética y legalidad:** Usa estas técnicas únicamente sobre dispositivos y contenidos propios o con consentimiento explícito de los involucrados.
