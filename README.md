# 🎮 Crea un juego arcade Match-3 con Antigravity CLI

![Go](https://img.shields.io/badge/Go-1.22+-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![Ebitengine](https://img.shields.io/badge/Ebitengine-v2-E53935?style=for-the-badge&logo=go&logoColor=white)
![WASM](https://img.shields.io/badge/WebAssembly-WASM-654FF0?style=for-the-badge&logo=webassembly&logoColor=white)
![Cloud Run](https://img.shields.io/badge/Google_Cloud-Cloud_Run-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![PowerShell](https://img.shields.io/badge/Windows-PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Bash-FCC624?style=for-the-badge&logo=linux&logoColor=black)

¡Bienvenidos! En este taller vamos a construir y desplegar **CloudCrush**, un juego arcade estilo Match-3 usando **Go**, **Ebitengine v2**, **WebAssembly** y **Google Cloud Run**. 

Todo el desarrollo lo haremos paso a paso guiando a **Antigravity CLI (`agy`)**, la herramienta de IA de Google para desarrollo de software.

> [!IMPORTANT]
> **Créditos y Cita de la Fuente Original**:
> Este taller está basado en el codelab oficial de **Google Cloud**:
> 🔗 **[Build a Match-3 Arcade Game with Gemini CLI, Go and Ebitengine](https://github.com/GoogleCloudPlatform/devrel-demos/tree/main/codelabs/gemini-cli/gemini-cli-match3-golang)** de **Google Developer Relations**.
> 
> **Adaptación del Taller**:
> - **Creado por**: `@aaronthewarrior` (*Powered by @aaronthewarrior*)
> - **Herramienta principal**: **Antigravity CLI (`agy`)** usando **Windows PowerShell** o **Linux / macOS (Bash)**.

---

## 📌 Contenido del Taller

- [1. ¿Qué vamos a hacer?](#1-qué-vamos-a-hacer)
- [2. Preparar el entorno](#2-preparar-el-entorno)
- [3. Descargar las imágenes y recursos](#3-descargar-las-imágenes-y-recursos)
- [4. Crear el juego paso a paso con Antigravity CLI](#4-crear-el-juego-paso-a-paso-con-antigravity-cli)
- [5. Llevar el juego a la Web con WebAssembly (WASM)](#5-llevar-el-juego-a-la-web-con-webassembly-wasm)
- [6. Pantalla de inicio y tabla de puntuaciones (Leaderboard)](#6-pantalla-de-inicio-y-tabla-de-puntuaciones-leaderboard)
- [7. Desplegar en Google Cloud Run y jugar en el móvil](#7-desplegar-en-google-cloud-run-y-jugar-en-el-móvil)
- [8. Probar el juego automáticamente](#8-probar-el-juego-automáticamente)
- [9. Limpiar los recursos](#9-limpiar-los-recursos)
- [10. Recursos para seguir aprendiendo](#10-recursos-para-seguir-aprendiendo)

---

## 1. ¿Qué vamos a hacer?

Vas a programar un juego completo estilo Candy Crush pero con logos de Google Cloud y Gemini:

- Crear la lógica de la cuadrícula 8x8 con el framework de Go **Ebitengine v2**.
- Ponerle temporizador de 60 segundos, sistema de puntuación y combos.
- Agregar controles con teclado, mouse, pantalla completa y modo accesibilidad.
- Convertirlo a **WebAssembly (WASM)** para que corra en navegadores web.
- Diseñar la pantalla de inicio, registro de nombre y tabla de mejores puntajes (Top 10).
- Desplegarlo en la nube con **Google Cloud Run** y generar un código QR para jugarlo desde el celular.

### 📋 Lo que necesitas antes de empezar
1. **Tu computadora**: Windows (PowerShell) o Linux / macOS (Terminal Bash).
2. **Go SDK** (v1.22 o superior).
3. **Antigravity CLI (`agy`)** instalado.
4. **Google Cloud SDK (`gcloud`)** configurado.

---

### 📦 Instalación rápida de Go

<details>
<summary><b>🪟 En Windows (PowerShell)</b></summary>

```powershell
winget install GoLang.Go
```
</details>

<details>
<summary><b>🐧 En Linux / macOS (Terminal)</b></summary>

```bash
# Ubuntu / Debian
sudo apt update && sudo apt install -y golang-go

# macOS
brew install go
```
</details>

---

## 2. Preparar el entorno

Abre tu consola y configura tu proyecto en Google Cloud:

### 🪟 Windows PowerShell
```powershell
$env:PROJECT_ID = "tu-id-de-proyecto-gcp"  # Cambia esto por tu Project ID real
$env:REGION = "us-central1"

gcloud config set project $env:PROJECT_ID
gcloud config set compute/region $env:REGION
gcloud services enable run.googleapis.com cloudbuild.googleapis.com
```

### 🐧 Linux / macOS (Bash)
```bash
export PROJECT_ID="tu-id-de-proyecto-gcp"  # Cambia esto por tu Project ID real
export REGION="us-central1"

gcloud config set project $PROJECT_ID
gcloud config set compute/region $REGION
gcloud services enable run.googleapis.com cloudbuild.googleapis.com
```

---

## 3. Descargar las imágenes y recursos

Crea la carpeta del proyecto e inicia Antigravity CLI:

#### 🪟 Windows PowerShell:
```powershell
New-Item -ItemType Directory -Force -Path codelab-match3; cd codelab-match3
agy
```

#### 🐧 Linux / macOS:
```bash
mkdir -p codelab-match3 && cd codelab-match3
agy
```

> [!TIP]
> **Tip para Antigravity CLI**: El archivo `AGENTS.md` en la raíz le enseña a `agy` cómo trabajar en tu entorno sin que tengas que explicárselo a cada momento.

#### Descarga las imágenes para el juego:

#### 🪟 Windows PowerShell:
```powershell
New-Item -ItemType Directory -Force -Path assets

$baseUrl = "https://raw.githubusercontent.com/GoogleCloudPlatform/devrel-demos/main/codelabs/gemini-cli/gemini-cli-match3-golang/assets"
$files = @("background.png", "gcp_sprites.png", "gemini.png", "logo.png")

foreach ($file in $files) {
    Invoke-WebRequest -Uri "$baseUrl/$file" -OutFile "assets/$file"
}
```

#### 🐧 Linux / macOS:
```bash
mkdir -p assets

BASE_URL="https://raw.githubusercontent.com/GoogleCloudPlatform/devrel-demos/main/codelabs/gemini-cli/gemini-cli-match3-golang/assets"
FILES=("background.png" "gcp_sprites.png" "gemini.png" "logo.png")

for file in "${FILES[@]}"; do
    curl -sSL "$BASE_URL/$file" -o "assets/$file"
done
```

---

## 4. Crear el juego paso a paso con Antigravity CLI

1. **Activa el modo planificación en Antigravity CLI:**
   ```text
   /plan
   ```

2. **Dile a `agy` lo que quieres construir:**
   ```text
   Crea un juego de Match-3 llamado 'Cloud Crush' en Go usando Ebitengine v2.
   Usa background.png como fondo para toda la pantalla.
   El tablero debe ser una cuadrícula de 8x8 con fondo blanco.
   A la derecha pon un panel con el puntaje del jugador y los controles de juego.
   Usa los logos de productos de GCP que vienen en gcp_sprites.png como fichas (son sprites de 64x64).
   Implementa el intercambio de fichas al hacer clic o al presionar espacio, la eliminación cuando se junten 3 o más iguales y la gravedad para que bajen las de arriba.
   Usa la fuente monospaciada nativa Go Mono (tamaño 48 para títulos y 24 para texto normal).
   Asegúrate de que la interfaz se vea súper limpia y bien centrada.
   ```

3. **Agrégale más sabor a la dinámica de juego:**
   ```text
   Agrega un temporizador de 60 segundos y guarda el puntaje récord en memoria.
   Si el jugador hace combos seguidos, dale un bono de 10% adicional por cada combo.
   ```

4. **Agrega controles geniales:**
   ```text
   Agrega estas teclas: 'Q' para salir, 'F' para pantalla completa y 'A' para el Modo Accesibilidad (cambia los logos de GCP por bloques de colores de alto contraste).
   Permite usar las flechas del teclado para mover un cursor dorado animado y la barra espaciadora para seleccionar y mover la ficha.
   ```

5. **Pruébalo en tu computadora:**
   ```bash
   go run main.go
   ```

---

## 5. Llevar el juego a la Web con WebAssembly (WASM)

1. **Pídele a `agy` que prepare la versión web:**
   ```text
   Adapta el juego para que se compile a WebAssembly (WASM):
   1. Compila la app de Go hacia 'assets/main.wasm' usando GOOS=js GOARCH=wasm.
   2. Copia 'wasm_exec.js' de Go a la carpeta raíz del proyecto.
   3. Crea un index.html sencillo para cargar el juego en el navegador.
   4. Escribe un servidor web ligero en 'server.go' que corra en el puerto 8080.
   ```

2. **Compila a WebAssembly:**

#### 🪟 Windows PowerShell:
```powershell
$env:GOOS="js"; $env:GOARCH="wasm"; go build -o assets/main.wasm main.go
$env:GOOS=""; $env:GOARCH=""

$goRoot = (go env GOROOT)
if (Test-Path "$goRoot/lib/wasm/wasm_exec.js") {
    Copy-Item "$goRoot/lib/wasm/wasm_exec.js" -Destination "."
} else {
    Copy-Item "$goRoot/misc/wasm/wasm_exec.js" -Destination "."
}
```

#### 🐧 Linux / macOS:
```bash
GOOS=js GOARCH=wasm go build -o assets/main.wasm main.go

GOROOT=$(go env GOROOT)
if [ -f "$GOROOT/lib/wasm/wasm_exec.js" ]; then
    cp "$GOROOT/lib/wasm/wasm_exec.js" .
else
    cp "$GOROOT/misc/wasm/wasm_exec.js" .
fi
```

3. **Arranca el servidor local:**
   ```bash
   go run server.go
   ```
   Entra a `http://localhost:8080` en tu navegador y verás el juego corriendo en la Web.

---

## 6. Pantalla de inicio y tabla de puntuaciones (Leaderboard)

1. **Dile a `agy` que agregue la pantalla de inicio:**
   ```text
   Crea una pantalla de inicio con el logo del juego (logo.png) centrado y arriba.
   Debajo del logo muestra "Presiona ENTER para jugar" con letras flotantes animadas en color amarillo brillante.
   Cuando el jugador presione ENTER, pídele su apodo para la tabla de puntuaciones.

   Al terminar los 60 segundos de juego, muestra una tabla animada con los 10 mejores puntajes (Top 10) que aparezcan uno a uno al estilo arcade clásico, y luego de 15 segundos regrese a la pantalla de inicio.
   ```

2. **Pruébalo de nuevo:**
   ```bash
   go run main.go
   ```

---

## 7. Desplegar en Google Cloud Run y jugar en el móvil

1. **Pídele a `agy` que lo publique en la Nube y lo adapte para celulares:**
   ```text
   Despliega el servidor web en Google Cloud Run usando gcloud CLI y dame la URL pública al terminar.

   Adapta el juego para pantallas táctiles de celulares (soporte para toques / taps). En la pantalla donde piden el nombre, agrega un botón para generar un nombre aleatorio y un botón verde de confirmar.

   Además, pon un código QR en la pantalla de inicio para que cualquiera pueda escanearlo con su teléfono y jugar al instante.
   ```

2. **Comando de despliegue:**

#### 🪟 Windows PowerShell:
```powershell
gcloud run deploy cloudcrush-game `
  --source . `
  --region $env:REGION `
  --allow-unauthenticated `
  --port 8080
```

#### 🐧 Linux / macOS:
```bash
gcloud run deploy cloudcrush-game \
  --source . \
  --region $REGION \
  --allow-unauthenticated \
  --port 8080
```

---

## 8. Probar el juego automáticamente

Si quieres que Antigravity CLI pruebe la app por ti en el navegador:

1. **Activa el subagente de navegador en `.gemini/settings.json`:**
   ```json
   {
     "experimental": {
       "browserSubagent": true
     }
   }
   ```

2. **Dile a `agy` que lo pruebe:**
   ```text
   Abre http://localhost:8080 en el navegador, juega un rato a CloudCrush, confirma que todo funcione bien y toma una captura de pantalla.
   ```

---

## 9. Limpiar los recursos

Cuando termines el taller y quieras borrar el servicio en Google Cloud para evitar cualquier cargo:

#### 🪟 Windows PowerShell:
```powershell
gcloud run services delete cloudcrush-game --region $env:REGION --quiet
```

#### 🐧 Linux / macOS:
```bash
gcloud run services delete cloudcrush-game --region $REGION --quiet
```

---

## 10. 📚 Recursos para seguir aprendiendo

Si quieres profundizar más en Go, desarrollo de videojuegos 2D o los servicios de Google Cloud, aquí tienes los mejores enlaces y recursos oficiales:

### 🚀 Lenguaje Go (Golang)
- 🌐 **[Sitio Oficial de Go](https://go.dev/)**: Documentación, descargas y blogs oficiales.
- 🎓 **[A Tour of Go](https://tour.golang.org/)**: Tutorial interactivo paso a paso para aprender las bases de Go desde tu navegador.
- 💡 **[Go by Example](https://gobyexample.com/)**: Colección práctica de ejemplos de código comentados para cada concepto de Go.

### 🎮 Desarrollo de Videojuegos con Ebitengine & WebAssembly (WASM)
- 👾 **[Sitio Oficial de Ebitengine (v2)](https://ebitengine.org/)**: Motor 2D de código abierto para Go con soporte multiplataforma.
- 📂 **[Ejemplos Interactivos de Ebitengine](https://ebitengine.org/en/examples/)**: Ejemplos completos de física, audio, entrada y gráficos.
- 🌐 **[Go & WebAssembly Wiki](https://github.com/golang/go/wiki/WebAssembly)**: Guía oficial para compilar aplicaciones de Go hacia WebAssembly.

### ☁️ Servicios de Google Cloud & Cloud Run
- 🚀 **[Documentación de Google Cloud Run](https://cloud.google.com/run/docs)**: Guías para desplegar contenedores y servidores HTTP autoescalables.
- 🧪 **[Google Developer Codelabs](https://codelabs.developers.google.com/)**: Catálogo completo de tutoriales prácticos guiados de Google Cloud.
- 🐙 **[DevRel Demos en GitHub](https://github.com/GoogleCloudPlatform/devrel-demos)**: Repositorio con ejemplos y demos creados por el equipo de Google Developer Relations.
