# 🛠️ MANUAL MAESTRO DE IMPLEMENTACIÓN: MINIJUEGOS STEAM OFFLINE
## Estándar Oficial de Arquitectura, Game Feel y Desarrollo en Vanilla Canvas 2D

> **Proyecto:** Ecosistema EdTech NOMAD-IA (AprenderIA & EducarIA)  
> **Directivas Base:** [`CONSIDERACIONES_MINIJUEGOS.md`](file:///home/laptop/Documentos/mvp-hackaton-minedu/docs/microcapsulas/CONSIDERACIONES_MINIJUEGOS.md) y [`GUIA_UIUX_MINIJUEGOS.md`](file:///home/laptop/Documentos/mvp-hackaton-minedu/docs/microcapsulas/GUIA_UIUX_MINIJUEGOS.md)  
> **Destinatarios:** Ingenieros de Software, Diseñadores de Videojuegos, Prompters y Agentes de Código.  
> **Hardware Objetivo:** Tabletas escolares de 1GB a 2GB de RAM a 60 FPS estables sin internet.

---

## 🧭 FLUJO DE TRABAJO ESTÁNDAR (LIFECYCLE EN 6 FASES)

```
+-----------------------------------------------------------------------------+
| FASE 1: MAPEO PEDAGÓGICO & CONCEPTUAL                                       |
| -> Eliminar "Brócoli con Chocolate" -> Definir la mecánica intrínseca       |
+-----------------------------------------------------------------------------+
                                       |
                                       v
+-----------------------------------------------------------------------------+
| FASE 2: ARQUITECTURA TÉCNICA DEL MOTOR CANVAS 2D                           |
| -> GameLoop 60 FPS -> Object Pooling -> Web Audio API Procedural            |
+-----------------------------------------------------------------------------+
                                       |
                                       v
+-----------------------------------------------------------------------------+
| FASE 3: PROGRESIÓN DE NIVELES (CONCRETO A SIMBÓLICO)                        |
| -> Nivel 1 (Sensorial) -> Nivel 2 (Variables) -> Nivel 3 (Formal)           |
+-----------------------------------------------------------------------------+
                                       |
                                       v
+-----------------------------------------------------------------------------+
| FASE 4: ITERACIÓN DE "GAME FEEL", FLUIDEZ Y PULIDO ("JUICE")                |
| -> Input Buffering -> Easing/Lerp -> Squish & Stretch -> Háptica (<50ms)   |
+-----------------------------------------------------------------------------+
                                       |
                                       v
+-----------------------------------------------------------------------------+
| FASE 5: INTEGRACIÓN DE TELEMETRÍA OCULTA (STEALTH ASSESSMENT)               |
| -> Captura Delta_T_exec -> Detector Rage Clicks -> POST /api/telemetry      |
+-----------------------------------------------------------------------------+
                                       |
                                       v
+-----------------------------------------------------------------------------+
| FASE 6: CHECKLIST DE CONTROL DE CALIDAD Y DEFINITION OF DONE (DoD)          |
| -> Test 60 FPS con CPU Throttling -> Test 100% Offline -> WCAG Contraste    |
+-----------------------------------------------------------------------------+
```

---

## FASE 1: MAPEO PEDAGÓGICO & CONCEPTUAL (BLUEPRINT)

Antes de escribir una sola línea de código, el desarrollador o agente debe responder a tres preguntas de diseño obligatorias:

### 1.1 La Regla de Oro: "Cero Brócoli Bañado en Chocolate"
* **Pregunta de Control:** *¿El alumno puede resolver o ganar el minijuego mediante suerte, reflejos vacíos o sin comprender el concepto científico?*
* Si la respuesta es **SÍ**, el diseño es defectuoso y debe ser descartado.
* **Solución:** El concepto académico **ES** la física del juego:
  * Si es química molecular ➔ Los átomos se enlazan según sus electrones de valencia reales (*Enlace Crush*).
  * Si es circuitos ➔ El personaje solo camina si los electrones tienen continuidad eléctrica cerrada (*Voltio Bros*).
  * Si es álgebra ➔ El reto es balancear físicamente dos platos de una balanza (*Balanza Relámpago*).

### 1.2 Regla de Ergonomía Táctil
* **Zonas de Toque (*Touch Targets*):** Mínimo **$48 \times 48\text{ px}$** con márgenes de separación de al menos **$8\text{ px}$**.
* **Esquema de Control:** Diseñado para **1 dedo** (toque simple, arrastre suave o hold & release). Prohibido el uso de mandos virtuales complejos de doble palanca analógica que saturen la pantalla.

---

## FASE 2: ARQUITECTURA TÉCNICA DEL MOTOR CANVAS 2D

Para garantizar que el minijuego vuele en dispositivos de bajos recursos sin caídas de frames, se debe implementar la siguiente **plantilla modular en Vanilla JavaScript**:

```javascript
/**
 * ESTRUCTURA ESTÁNDAR DE UN MINIJUEGO STEAM (Vanilla JS Canvas 2D)
 */
class SteamMinigame {
  constructor(canvasId) {
    this.canvas = document.getElementById(canvasId);
    this.ctx = this.canvas.getContext('2d', { alpha: false }); // Optimización: desactivar canal alpha si el fondo es opaco
    this.lastTime = 0;
    this.isRunning = false;

    // Estado del juego y telemetría
    this.state = 'INIT'; // 'INIT', 'PLAYING', 'FEEDBACK_SUCCESS', 'FEEDBACK_RETRY'
    this.telemetry = {
      startTime: 0,
      firstInteractionTime: 0,
      errorsCount: 0,
      rageClicks: 0,
      clickTimestamps: []
    };

    // Pool de objetos para evitar Garbage Collection
    this.particlesPool = [];
    this.maxParticles = 30;

    this.initAudioContext();
    this.initInputListeners();
    this.resizeCanvas();
  }

  // Audio Sintético ultraligero sin archivos MP3 externos
  initAudioContext() {
    const AudioCtx = window.AudioContext || window.webkitAudioContext;
    this.audioCtx = new AudioCtx();
  }

  playTone(freq, type = 'sine', durationMs = 100) {
    if (!this.audioCtx) return;
    const osc = this.audioCtx.createOscillator();
    const gain = this.audioCtx.createGain();
    osc.type = type;
    osc.frequency.setValueAtTime(freq, this.audioCtx.currentTime);
    gain.gain.setValueAtTime(0.15, this.audioCtx.currentTime);
    gain.gain.exponentialRampToValueAtTime(0.001, this.audioCtx.currentTime + (durationMs / 1000));
    osc.connect(gain);
    gain.connect(this.audioCtx.destination);
    osc.start();
    osc.stop(this.audioCtx.currentTime + (durationMs / 1000));
  }

  // Bucle principal a 60 FPS estables
  start() {
    this.isRunning = true;
    this.telemetry.startTime = performance.now();
    requestAnimationFrame(this.gameLoop.bind(this));
  }

  gameLoop(currentTime) {
    if (!this.isRunning) return;
    const dt = Math.min((currentTime - this.lastTime) / 1000, 0.1); // Clamp delta time para evitar saltos
    this.lastTime = currentTime;

    this.update(dt);
    this.render();

    requestAnimationFrame(this.gameLoop.bind(this));
  }

  update(dt) {
    // 1. Lógica física del concepto STEAM
    // 2. Actualización de partículas mediante Object Pooling
  }

  render() {
    // Dibujo en Canvas 2D aplicando paleta 60-30-10
  }
}
```

---

## FASE 3: PROGRESIÓN PEDAGÓGICA EN 3 NIVELES

Cada minijuego debe estructurarse en una curva de andamiaje que evite la ansiedad y el aburrimiento:

```
DIFICULTAD / ABSTRACCIÓN
   ^
   |                                 [Nivel 3: Avanzado / Simbólico]
   |                                 Fórmulas superpuestas, retos de optimización
   |
   |              [Nivel 2: Intermedio / Variables]
   |              Restricciones de espacio, balance de fuerzas y tiempo
   |
   |   [Nivel 1: Básico / Sensorial]
   |   Manipulación concreta, cero números, física pura intuitiva
   +------------------------------------------------------------------------> TIEMPO
```

### 3.1 Nivel 1 (Intuición Concreta y Manipulación Sensorial)
* **Objetivo:** Descubrir la ley física o química mediante la experimentación directa.
* **Regla Estricta:** Cero números, símbolos matemáticos o palabras complejas. Solo formas, colores y movimiento.
* *Ejemplo (Flappy Rover):* El alumno solo siente la gravedad de la Luna ($1.6\text{ m/s}^2$). Nota que cae lento y que un toque suave lo eleva.

### 3.2 Nivel 2 (Aislamiento de Variables)
* **Objetivo:** Manipular restricciones explícitas y reconocer relaciones de causa-efecto.
* *Ejemplo (Flappy Rover):* Pasa a la gravedad terrestre ($9.8\text{ m/s}^2$). Se muestra una barra de empuje y masa para que comprenda por qué necesita pulsar con mayor frecuencia.

### 3.3 Nivel 3 (Representación Simbólica y Optimización)
* **Objetivo:** Conectar la intuición concreta ya dominada con el lenguaje formal del currículo escolar.
* *Ejemplo (Flappy Rover):* Sobre el propulsor se superpone la ecuación de Newton: $F = m \cdot a$. El alumno debe optimizar el consumo de combustible para lograr la ruta más eficiente.

### 3.4 Protocolo de "Failing Forward" (Reinicio $<100\text{ ms}$)
* Si el intento no funciona, la simulación **demuestra mecánicamente por qué falló** (ej. la viga se quiebra en rojo donde había exceso de tensión, o los átomos se repelen elásticamente).
* En la esquina superior derecha siempre debe existir un botón de **Rebobinar / Deshacer (`Ctrl+Z`)** que limpie el escenario en menos de $100\text{ ms}$, erradicando cualquier sensación de castigo o frustración.

---

## FASE 4: ITERACIÓN DE "GAME FEEL", FLUIDEZ Y PULIDO ("JUICE")

Esta es la fase crítica donde un prototipo rígido se convierte en una **experiencia adictiva, táctilmente placentera y fluida**. Un minijuego sin *Game Feel* genera fatiga; un juego con *Juice* genera enganche inmediato.

### 4.1 Principios de "Game Feel" y Micro-Interacciones

| Técnica de Pulido | ¿Cómo se programa en Canvas 2D? | Impacto en la Experiencia del Niño |
| :--- | :--- | :--- |
| **Squish & Stretch (Elasticidad)** | Modificar la escala del objeto al colisionar: `scaleX = 1.15; scaleY = 0.85;` y retornar a `1.0` con *lerp*. | Da vida física y orgánica a los objetos (átomos, esferas, rovers) en lugar de parecer bloques rígidos. |
| **Interpolación Suave (Lerp)** | `x += (targetX - x) * 0.15;` en lugar de saltos instantáneos de posición. | Movimiento sedoso a 60 FPS sin tirones visuales. |
| **Input Buffering & Coyote Time** | Almacenar toques en una ventana de $120\text{ ms}$ antes de que el personaje toque el suelo. | Evita la frustración de que la tableta "se comió mi clic" debido a latencias táctiles del hardware barato. |
| **Hitbox Generosa (+20%)** | La caja de colisión táctil mide $20\%$ más que el sprite visual dibujado en pantalla. | Facilita el arrastre para dedos pequeños sin obligar al niño a acertar al milímetro en la pantalla. |
| **Respuesta Háptica Inmediata** | Invocar `if (navigator.vibrate) navigator.vibrate(25);` al encajar una pieza o lograr un acierto. | El estudiante *siente físicamente* el éxito en las manos, cerrando el bucle neuromuscular. |

### 4.2 Sonido Sintético Instantáneo (Web Audio API)
* Queda prohibido cargar archivos `.mp3` o `.wav` de varios megabytes que se demoren en cargar sin internet.
* El audio debe ser sintetizado en tiempo real por el procesador:
  * **Acierto / Unión de Molécula:** Escala pentatónica ascendente en onda senoidal ($523\text{Hz} \to 659\text{Hz} \to 784\text{Hz}$) de 60ms cada nota.
  * **Colisión / Rebote elástico:** Tono bajo suave en onda triangular ($150\text{Hz} \to 80\text{Hz}$) con caída exponencial.
  * **Deshacer / Reintento:** Barrido de frecuencia descendente rápido tipo "woosh" ($400\text{Hz} \to 200\text{Hz}$).

---

## FASE 5: INTEGRACIÓN DE TELEMETRÍA OCULTA (STEALTH ASSESSMENT)

El minijuego debe ser completamente ciego para el estudiante pero hiper-sensible para el docente. Toda sesión recopila silenciosamente el comportamiento cognitivo del alumno:

### 5.1 Las 3 Métricas Obligatorias a Auditar

1. **Latencia Cognitiva Inicial ($\Delta T_{exec}$):**
   * Se registra el tiempo exacto en milisegundos desde que el nivel aparece en pantalla hasta que el alumno realiza el **primer toque consciente**.
   * *Diagnóstico:* Un $\Delta T_{exec}$ moderado ($2000\text{ms} - 5000\text{ms}$) indica **planificación deliberada**. Un $\Delta T_{exec} < 500\text{ms}$ con fallo inmediato indica **impulsividad / adivinanza a ciegas**.

2. **Detección de Frustración (*Rage Clicks*):**
   * Se evalúa si el alumno hace $\ge 4$ clics en un radio $<30\text{px}$ en un intervalo $\Delta t < 1.5\text{s}$.
   * *Acción del Tutor IA Chancay:* Si detecta *rage clicks*, Chancay interviene visualmente de forma serena para ofrecer una pista o reducir temporalmente la velocidad.

3. **Árbol de Decisión y Rutas Descartadas:**
   * Lista secuencial de piezas probadas y botones de deshacer utilizados:
     `decision_tree_path: ["try_copper", "undo", "try_rubber", "short_circuit", "place_resistor", "success"]`.

### 5.2 Contrato de Envío al Servidor Local NOMAD (`server.js`)
Al finalizar el micro-reto, el minijuego emite el payload JSON estándar hacia `/api/telemetry`:

```javascript
async function reportGameTelemetry(gameId, levelId, isSuccess, customMetrics = {}) {
  const elapsedMs = performance.now() - gameStartTime;
  
  const payload = {
    student_id: 'estudiante_01',
    student_name: 'Mateo Rossi',
    game_id: gameId,
    level_id: levelId,
    time_elapsed_ms: Math.round(elapsedMs),
    errors_count: telemetryErrorsCount,
    rage_clicks: telemetryRageClicksCount,
    status: isSuccess ? 'completed' : 'failed',
    timestamp: new Date().toISOString(),
    metrics: {
      cognitive_latency_ms: Math.round(firstInteractionTime - gameStartTime),
      total_execution_time_ms: Math.round(elapsedMs),
      decision_path: userDecisionPath,
      ...customMetrics
    }
  };

  try {
    const response = await fetch('/api/telemetry', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(payload)
    });
    const result = await response.json();
    console.log("📡 Telemetría EducarIA sincronizada:", result.data?.semaforo);
  } catch (err) {
    console.warn("💾 Guardado localmente en IndexedDB / LocalStorage para sincronización P2P posterior");
  }
}
```

---

## FASE 6: CHECKLIST DE CONTROL DE CALIDAD (DEFINITION OF DONE)

Antes de considerar que un minijuego STEAM está **aprobado y listo para producción**, debe superar el siguiente checklist técnico y pedagógico:

### 📋 Checklist Técnico y de Rendimiento
- [ ] **100% Offline:** El minijuego carga y funciona sin conexión a internet ni llamadas a CDNs externos (cero fuentes remotas, librerías o imágenes de internet).
- [ ] **60 FPS en Emulador Throttled:** Se probó en DevTools con emulación de CPU reducida 4x (*Mobile CPU Throttling*) y mantiene al menos 55-60 FPS continuos sin caídas.
- [ ] **Zero Memory Leak:** La memoria heap no se incrementa indefinidamente gracias a la reutilización de objetos (*Object Pooling*).
- [ ] **Web Audio API:** Todos los efectos de sonido son sintéticos o pesan en conjunto menos de $50\text{ KB}$.

### 📋 Checklist de Jugabilidad y Accesibilidad
- [ ] **Comprensión en 2 Segundos:** Un estudiante puede entender el objetivo inmediatamente sin leer manuales ni textos explicativos largos.
- [ ] **Touch Targets Adecuados:** Los botones y piezas interactivas miden al menos $48 \times 48\text{ px}$ con $8\text{ px}$ de holgura.
- [ ] **Failing Forward:** El botón de deshacer o reinicio tarda menos de $100\text{ ms}$ en restaurar el nivel. Cero contadores punitivos de "vidas".
- [ ] **Contraste Solar (WCAG AAA):** El minijuego es perfectamente legible bajo la luz solar intensa de un aula rural.

### 📋 Checklist de Integración con NOMAD-IA
- [ ] **Telemetría Conectada:** El juego emite el evento `POST /api/telemetry` y se refleja en el Semáforo Predictivo de [EducarIA](file:///home/laptop/Documentos/mvp-hackaton-minedu/public/educar-ia/index.html).
- [ ] **Integrado en el Hub:** Cuenta con tarjeta de acceso en [`public/aprender-ia/juegos.html`](file:///home/laptop/Documentos/mvp-hackaton-minedu/public/aprender-ia/juegos.html).
