# 🧭 CONTEXTO GENERAL: PROYECTO NOMAD-IA

> ⚠️ **DIRECTIVA DE ACTUALIZACIÓN CONTROLADA:**
> Este archivo es la fuente de verdad y memoria viva del proyecto. 
> **EL ASISTENTE IA JAMÁS DEBE MODIFICAR O ACTUALIZAR ESTE ARCHIVO A MENOS QUE EL USUARIO LO ORDENE EXPLÍCITAMENTE.**

---

## 1. 📌 Resumen Ejecutivo y Propósito
**NOMAD-IA** es un ecosistema **EdTech 100% Offline (Edge Computing)** con **Inteligencia Artificial Local** y **Telemetría Cognitiva**, diseñado para cerrar la brecha digital en zonas rurales del Perú (con baja o nula conectividad a internet).
- **Logro destacado:** Galardonado con el **2do Puesto en la Hackathon MINEDU 2026**.
- **Equipo creador:** Miniclub (Universidad de Lima) — Miguel Adrián Ampuero Peña y Fabiana Belén Barrientos Rafael.
- **Público objetivo:**
  - **Estudiante rural:** "Mateo" (12 años, Juliaca - Puno). Utiliza tablets en red local para aprender jugando sin exámenes punitivos.
  - **Docente rural:** "Profesora Elena" (45 años, Educación Básica). Maneja aulas multigrado y requiere visibilidad inmediata sin sobrecarga administrativa.

---

## 2. 🏛️ Estructura Completa del Proyecto

```
mvp-hackaton-minedu/
├── .agents/                      # Directivas del proyecto, memoria de agentes y skills personalizadas
│   └── AGENTS.md                 # Reglas mandatorias del sistema (Git restringido, edición controlada de contexto.md)
├── docs/                         # Documentación técnica, pedagógica y funcional
│   ├── PRD_NOMAD_IA.md           # Product Requirements Document oficial
│   ├── arquitectura_y_flujo_clase.md # Operación física y flujo de clase en el aula rural
│   ├── diagnostico_critico_nomad_ia.md # Análisis Red-Team de viabilidad y cuellos de botella
│   ├── guia_servidor_local_offline.md # Configuración del host local e intranet
│   ├── DESIGN.md                 # Sistema de diseño, tokens y tipografía
│   ├── mondrian_design_system.md # Especificación del estilo Piet Mondrian
│   ├── propuesta_biblioteca_y_minijuegos.md # Plan de contenidos STEAM y cómics
│   └── copy_landing_publica.md   # Textos y narrativa para la portada oficial
├── public/                       # Aplicaciones web (servidas por Express)
│   ├── index.html                # Landing Page Principal con estilo Mondrian y Launchpad
│   ├── aprender-ia/              # WebApp del Estudiante
│   │   ├── index.html            # Hub de opciones del estudiante
│   │   ├── yachay.html           # Ruta gamificada de nodos STEAM (estilo Duolingo)
│   │   ├── chancay.html          # Interfaz de conversación con el Tutor Virtual
│   │   ├── biblioteca.html       # Biblioteca de cómics e infografías interactivas
│   │   ├── game.js               # Lógica de minijuegos y captura de telemetría
│   │   └── js/yachay.js          # Lógica interactiva de la ruta Yachay
│   ├── educar-ia/                # WebApp del Docente
│   │   ├── index.html            # Dashboard ejecutivo con Semáforo Predictivo
│   │   ├── dashboard.js          # Consumo de telemetría y renderizado en tiempo real
│   │   └── login.html            # Pantalla de acceso docente
│   ├── chancay/                  # Activos, audios y expresiones de la mascota IA
│   │   ├── PNG/                  # Sprites de emociones (alegría, default, dab, triste, etc.)
│   │   └── audio/                # Archivos de voz pregrabados offline
│   ├── images/                   # Recursos visuales, infografías oficiales y portadas
│   ├── styles/                   # Hojas de estilo globales (mondrian-new.css, mondrian.css)
│   ├── js/                       # Scripts transversales (responsive-mode.js)
│   └── trailer/                  # Visualizador del video promocional
├── server.js                     # Servidor local Node.js/Express (API REST, Telemetría, Chat local)
├── verify.js                     # Suite de pruebas E2E automatizadas para backend y API
├── package.json                  # Dependencias y scripts de ejecución
├── vercel.json                   # Configuración para despliegue web/cloud demo
└── contexto.md                   # Este documento (Memoria y bitácora de sesiones)
```

---

## 3. 📄 Documentos Más Importantes y sus Roles

| Documento | Ubicación | Rol y Relevancia |
| :--- | :--- | :--- |
| **PRD Oficial** | [`docs/PRD_NOMAD_IA.md`](file:///home/laptop/Documentos/mvp-hackaton-minedu/docs/PRD_NOMAD_IA.md) | Define todos los requerimientos de producto: AprenderIA, Tutor Virtual adaptativo, Minijuegos STEAM, EducarIA y la arquitectura Edge. |
| **Arquitectura y Flujo** | [`docs/arquitectura_y_flujo_clase.md`](file:///home/laptop/Documentos/mvp-hackaton-minedu/docs/arquitectura_y_flujo_clase.md) | Explica cómo se implementa en la vida real: servidor local (laptop/Raspberry Pi), Wi-Fi intranet sin internet, tablets de alumnos y sincronización P2P/PWA. |
| **Diagnóstico Crítico (Red Team)** | [`docs/diagnostico_critico_nomad_ia.md`](file:///home/laptop/Documentos/mvp-hackaton-minedu/docs/diagnostico_critico_nomad_ia.md) | Análisis de riesgos técnicos (concurrencia de LLM en hardware modesto, saturación Wi-Fi, integración manual vs. SIAGIE, degradación gráfica para tablets antiguas). |
| **Guía de Servidor Offline** | [`docs/guia_servidor_local_offline.md`](file:///home/laptop/Documentos/mvp-hackaton-minedu/docs/guia_servidor_local_offline.md) | Manual para montar la intranet Wi-Fi local y configurar el servidor portátil en hardware de bajo consumo. |
| **Sistema de Diseño Mondrian** | [`docs/DESIGN.md`](file:///home/laptop/Documentos/mvp-hackaton-minedu/docs/DESIGN.md) & [`docs/mondrian_design_system.md`](file:///home/laptop/Documentos/mvp-hackaton-minedu/docs/mondrian_design_system.md) | Guía de estilos: paleta primaria (rojo `#E11D48`, azul `#0284C7`, amarillo `#F59E0B`, fondo pizarra y vidrio), tipografías (Inter, Fredoka), bordes de alto contraste para visibilidad bajo luz solar rural. |
| **Servidor Central** | [`server.js`](file:///home/laptop/Documentos/mvp-hackaton-minedu/server.js) | Núcleo del backend offline: escucha en `0.0.0.0`, procesa `POST /api/telemetry`, calcula el semáforo de riesgo y gestiona el endpoint `POST /api/chat` de Chancay con audios locales. |
| **Script E2E de Verificación** | [`verify.js`](file:///home/laptop/Documentos/mvp-hackaton-minedu/verify.js) | Valida límites de tiempo, umbrales de error, rage clicks y respuestas correctas de la API de telemetría. |

---

## 4. ⚙️ Pila Tecnológica y Arquitectura Técnica

- **Backend:** Node.js + Express (ligero, sin bases de datos pesadas en la fase de demostración; preparado para SQLite WAL local).
- **Frontend Estudiante & Docente:** HTML5, Vanilla JavaScript, CSS3 moderno con soporte de Glassmorphism y degradación elegante.
- **Mascota & Audio:** Sistema de andamiaje cognitivo preconfigurado con audios MP3 locales y sprites dinámicos de Chancay.
- **Simulador Responsivo:** [`public/js/responsive-mode.js`](file:///home/laptop/Documentos/mvp-hackaton-minedu/public/js/responsive-mode.js) permite alternar en vivo entre visualización de Celular, Tablet de Mateo y Pantalla Completa.
- **Red Local:** Red Wi-Fi ad-hoc generada por el servidor del docente (`0.0.0.0:3000`), sin consumo de datos celulares ni acceso a la nube.

---

## 5. 🛡️ Directivas Mandatorias del Proyecto

1. **Control de Git:**
   - **NUNCA** ejecutar `git commit` ni `git push` de manera automática.
   - Toda operación de guardado o subida al repositorio debe contar con la **autorización explícita y previa** del usuario.
2. **Control de `contexto.md`:**
   - **NUNCA** editar ni actualizar este archivo a menos que el usuario lo solicite expresamente en su mensaje.

---

## 6. 📝 Registro de Sesiones de Trabajo (Bitácora)

### Sesión 1 — 2026-10-01
- **Acciones realizadas:**
  - Contextualización exhaustiva del proyecto (revisión de PRD, arquitectura de red, backend, endpoints de telemetría y módulos frontend).
  - Estructuración y creación del archivo maestro [`contexto.md`](file:///home/laptop/Documentos/mvp-hackaton-minedu/contexto.md).
  - Actualización de las directivas del proyecto en [`.agents/AGENTS.md`](file:///home/laptop/Documentos/mvp-hackaton-minedu/.agents/AGENTS.md) con las reglas estrictas de no realizar commits/pushes y no actualizar `contexto.md` sin autorización expresa.
- **Estado actual del repositorio:**
  - Servidor Express listo y funcional con endpoints `/api/telemetry` y `/api/chat`.
  - Interfaces de AprenderIA (Yachay, Chancay, Biblioteca) y EducarIA (Dashboard de Alerta Temprana) operativas en `public/`.
  - Suite de verificación en [`verify.js`](file:///home/laptop/Documentos/mvp-hackaton-minedu/verify.js).
