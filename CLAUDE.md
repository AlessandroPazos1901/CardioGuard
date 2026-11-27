# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Cardio Alerta: tamizaje neonatal de cardiopatía congénita crítica (CCHD) con umbrales corregidos por altitud, para puestos de salud sin conexión (Perú). El código, los comentarios y la UI están en español; mantenerlo así. `README.md` documenta a fondo las decisiones clínicas — leerlo antes de tocar umbrales, mensajes o el flujo de alta.

## Navegación del código: codebase-memory-mcp

El repo está indexado como proyecto `D-CardioGuard` (servidor en `.mcp.json`). Usarlo siempre antes de editar:

- **Antes de tocar una función:** `search_graph` para ubicarla, `trace_path` para ver quién la llama y a quién llama, `get_code_snippet` para el código exacto. Con eso se ven todos los callers afectados antes de cambiar una firma o un comportamiento.
- **Texto literal** (cadenas que buscan los tests sobre `app.js`, mensajes, CSV): `search_code` o grep, no el grafo.
- **Frescura:** el servidor reindexa solo en segundo plano. Si al iniciar la sesión o tras cambios externos grandes (pull, checkout, edición fuera de Claude) el grafo no coincide con el archivo, correr `detect_changes` y, si hace falta, `index_repository` con `repo_path: D:/CardioGuard`.
- `android/app/build.gradle` y `android/gradlew` quedan parcialmente parseados: ahí usar grep.

## Comandos

```sh
npm test              # node test.js — verificación de la lógica clínica, sin framework
npm run serve         # http://localhost:8791 (python http.server sobre www/)
npx cap sync android  # obligatorio tras cualquier cambio en www/ antes de recompilar
cd android && ./gradlew assembleDebug   # APK en android/app/build/outputs/apk/debug/
```

No hay build, lint ni bundler. `test.js` es un solo archivo de bloques `check(nombre, fn)` con `assert`; un fallo aborta todo. No hay forma de correr un bloque aislado: comentar los demás o ejecutar el fragmento con `node -e`.

## Arquitectura

- **`www/`** es una app estática servida tal cual (Vercel `outputDirectory`, Capacitor `webDir`). `index.html` carga los scripts en orden fijo con `<script>`: `triage → eess → mensajes → store → app` (`seguimiento.js` queda solo para tests).
- **Módulos UMD sin DOM** (`triage.js`, `eess.js`, `mensajes.js`, `seguimiento.js`, `store.js`): cada uno es un IIFE que exporta `module.exports` en Node o `window.Triage/Eess/Mensajes/Seguimiento/Store` en el navegador. Así `test.js` los `require`-a directamente. No meter DOM ni red en ellos.
- **`www/app.js`** es toda la UI (un IIFE grande): renderiza pantallas como strings HTML, delega eventos con `data-action` / `data-bind`. Varios tests leen `app.js` como **texto** y buscan cadenas exactas (p. ej. `function cchdResult`, `data-action="openDischargeSchedule">Dar de alta`, `id="schedule-hour"`); renombrar funciones o atributos puede romperlos.
- **WhatsApp y la ruta `< 24 h` están desactivados** (indicación de las cardiólogas). No existen `api/whatsapp.js` ni `www/config.js`; `app.js` no hace `fetch`. `canProceedPatient` exige `currentMode() === 'cchd'`; el modelo de adaptación sigue en `triage.js`. Tests lo verifican; no reactivar sin pedido explícito.
- **`android/`** es el proyecto Capacitor 6 generado. Los permisos `ACCESS_FINE/COARSE_LOCATION` están añadidos a mano en `AndroidManifest.xml`; si se regenera `android/`, hay que reponerlos.

## Invariantes clínicas (fijadas por tests)

- **Dos modelos que nunca se combinan** (`triage.js`): `< 24 h` → adaptación (curvas Dawson + corrección lineal `K_ALT`); `>= 24 h` → tamizaje CCHD por estratos ANDES-CHD, que ya incluyen la altitud. Aplicar `K_ALT` a los estratos los corrige dos veces.
- Todo lo calibrable está en el bloque `CAL` al inicio de `triage.js`; la UI solo lo muestra en lectura.
- `level` y `dischargeBlocked` están separados a propósito: signos clínicos con saturación normal dan verde pero bloquean el alta.
- El contador de repeticiones en zona gris sale de `store.js` (persistido), limitado a `REPEAT_WINDOW_MIN`; tres consecutivas → positivo.
- Las evaluaciones guardan **copia** de los datos del paciente y umbrales aplicados (no referencias).
- Solo se pueden borrar evaluaciones ya exportadas a CSV.
- Derivación: dos listas separadas (cardiología pediátrica / pediatría más cercana), no una sola por distancia. `eess.js` son datos semilla sin teléfonos — no inventarlos.
- Mensajes a la familia (`mensajes.js`): sin código RN, DNI ni saturaciones, y sin jerga médica.
- Todo debe funcionar offline: nada de recursos remotos ni red en el camino crítico.
