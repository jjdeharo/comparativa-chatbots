# AGENTS.md

This file provides guidance to AI Agents when working with code in this repository.

## Project Overview

Esta es una aplicación web interactiva para comparar chatbots gratuitos. La aplicación permite a los usuarios asignar pesos a diferentes características de chatbots y obtiene una puntuación personalizada para cada uno.

## Architecture

- **Frontend**: HTML estático con JavaScript vanilla (sin frameworks)
- **Data Source**: Google Sheets CSV que se carga dinámicamente
- **Fallback**: Datos hardcodeados en `script.js` si falla la conexión CSV
- **Deployment**: GitHub Pages ready (archivos estáticos)

## Core Components

- `index.html`: Interfaz principal con sliders para pesos de características
- `script.js`: Lógica de carga de datos CSV, cálculo de puntuaciones y renderizado dinámico
- `styles.css`: Estilos responsive con grid layout
- `data.csv`: Archivo de fallback local (no se usa activamente)

## Data Structure

### CSV Format (Google Sheets)
- Fila 1: Vacía (estética)
- Fila 2: Títulos/logos (no procesada)
- Fila 3: Nombres de chatbots (desde columna C)
- Fila 4+: Características (columna B) con datos por chatbot (desde columna C)

### Scoring System
- Características booleanas: "Sí" = 1, "No" = 0
- Edad: números → 1 si <18 años, 0 si ≥18 años
- **IMPORTANTE**: La edad debe ser siempre la última característica
- Bonus por edad: +1 punto si apto para menores
- Requisitos obligatorios: puntuación = 0 si falta característica marcada como "Obligatorio"

## Development Commands

### Local Development
```bash
# Servir localmente con Python
python3 -m http.server 8000

# Abrir en navegador
open http://localhost:8000
```

### Testing CSV Changes
Para probar cambios en los datos CSV:
1. Modificar la hoja de Google Sheets
2. Recargar la página web
3. O ejecutar en consola: `reloadDataFromCSV()`

## Configuration

### Updating CSV Data Source
Cambiar la constante en `script.js`:
```javascript
const CSV_URL = "https://docs.google.com/spreadsheets/d/e/TU_ID_AQUI/pub?output=csv";
```

### Adding New Features
**IMPORTANTE**: Solo el usuario puede modificar Google Sheets. Las IAs NO tienen acceso de escritura.
1. El usuario debe agregar nueva fila en Google Sheets (antes de la edad)
2. La interfaz se genera automáticamente cuando se recarga la página
3. **NUNCA actualizar el código JavaScript** - la aplicación carga datos dinámicamente

### Adding New Chatbots
**IMPORTANTE**: Solo el usuario puede modificar Google Sheets. Las IAs NO tienen acceso de escritura.
1. El usuario debe agregar nueva columna en Google Sheets (desde columna C)
2. **NUNCA actualizar el código JavaScript** - la aplicación carga datos dinámicamente

## Change History Management

**IMPORTANTE**: Solo cuando el usuario solicite documentar cambios que él haya hecho en Google Sheets:

### Workflow para Documentar Cambios
1. **Solo el usuario modifica Google Sheets** (las IAs no tienen acceso de escritura)
2. **El usuario solicita** a la IA crear el changelog
3. **La IA crea archivo de changelog**: `changelog-YYYY-MM-DD.md` en formato markdown
4. **Documentar cambios que el usuario indique**:
   - Chatbots añadidos/eliminados
   - Características nuevas/modificadas/eliminadas  
   - Cambios en puntuaciones de características existentes
   - Fecha y motivo del cambio
5. **Enlazar desde el blog**: El archivo debe ser accesible vía web para enlazarlo desde la entrada del blog sobre chatbots

### Formato del Changelog
```markdown
# Changelog - DD/MM/YYYY

## Chatbots Modificados
- **[Nombre Chatbot]**: Descripción del cambio
- **[Nuevo Chatbot]**: Chatbot añadido con características X, Y, Z

## Características Modificadas  
- **[Nombre Característica]**: Cambio de X a Y para chatbots: A, B, C
- **[Nueva Característica]**: Añadida nueva característica "Nombre"

## Motivo
Breve explicación del motivo de los cambios (actualización de funcionalidades, nuevos lanzamientos, etc.)
```

### Ubicación de Archivos
Los archivos de changelog deben guardarse en el directorio raíz del proyecto para ser accesibles vía GitHub Pages.

## File Synchronization Instructions

**CRÍTICO**: Este archivo debe mantenerse sincronizado con otros archivos de instrucciones:
- `CLAUDE.md` (Claude Code)
- `GEMINI.md` (Gemini)  
- `QWEN.md` (Qwen)

### Cuando modifiques este archivo:
1. **Aplica los MISMOS cambios** a todos los archivos mencionados
2. **Mantén el contenido idéntico** excepto por el nombre del chatbot en el encabezado
3. **Verifica la sincronización** antes de completar cualquier tarea

### Antes de hacer cambios:
- Lee todos los archivos (`CLAUDE.md`, `GEMINI.md`, `QWEN.md`) para verificar sincronización
- Si encuentras diferencias, síncronizalos antes de continuar

## Important Notes

- **NUNCA actualizar manualmente el código JavaScript** - la aplicación carga datos dinámicamente desde Google Sheets
- La aplicación funciona completamente del lado cliente
- No requiere servidor backend ni base de datos
- Los datos se cargan desde Google Sheets públicamente y se actualizan automáticamente
- Sistema de fallback robusto en caso de fallo de red (usar datos hardcodeados solo como respaldo)
- La característica "Edad mínima de uso" debe ser siempre la última en el CSV
- El scoring se recalcula automáticamente al cambiar los pesos
- **Solo realizar cambios de datos en Google Sheets, NO en el código**

## Agent-Specific Notes

- Utiliza tu capacidad de automatización para verificar consistencia entre archivos
- Implementa validaciones cruzadas entre los datos CSV y el código JavaScript
- Documenta todos los cambios de manera sistemática y estructurada
- Considera la experiencia del usuario final al hacer modificaciones en la interfaz