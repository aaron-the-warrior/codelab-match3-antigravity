# Reglas de Proyecto: Codelab Match-3 con Antigravity CLI

Este archivo de reglas orienta el comportamiento de **Antigravity CLI (`agy`)** durante el desarrollo de este laboratorio práctico.

## 🎯 Objetivo del Proyecto
Construir y desplegar un juego arcade estilo Match-3 (**CloudCrush**) usando Go, Ebitengine (v2), WebAssembly (WASM) y Google Cloud Run en un entorno de línea de comandos.

## 🌐 Idioma y Estilo de Comunicación
- **Idioma Mandatorio**: Todas las explicaciones, documentación, respuestas y comentarios en el código deben estar redactados en **Español**.
- **Detalle Paso a Paso**: Explica detalladamente cada cambio de código, arquitectura creada o comando sugerido. No realices saltos imprevistos de código sin justificar la razón técnica.

## 💻 Entorno y Herramientas
- **Línea de Comandos**: Se utiliza **Windows PowerShell** o **Terminal Bash**.
  - En PowerShell: Variables de entorno (`$env:VARIABLE = "valor"`), salto de línea con backtick ( **\`** ).
  - En Bash: Variables de entorno (`export VARIABLE="valor"`), salto de línea con backslash ( **\\** ).
- **Estructura limpia de archivos**: (`main.go`, `server.go`, `index.html`, `go.mod`, carpeta `assets/`).

## 🧱 Estructura de Arquitectura del Juego
1. **Juego Base**: Go + Ebitengine (v2) con cuadrícula de 8x8, animaciones, temporizador, puntaje y sprites de GCP/Gemini.
2. **WebAssembly (WASM)**: Compilación objetivo `GOOS=js` `GOARCH=wasm` hacia `assets/main.wasm`, acompañado por `wasm_exec.js` e `index.html`.
3. **Servidor HTTP**: Servidor ligero en Go (`server.go`) en el puerto 8080 para Cloud Run.
