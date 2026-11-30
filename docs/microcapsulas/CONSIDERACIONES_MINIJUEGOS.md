# MASTER GUÍA Y MANUAL DE ARQUITECTURA: DESARROLLO DE MINIJUEGOS STEAM CON TELEMETRÍA OCULTA
**Proyecto:** Ecosistema EdTech "AprenderIA & EducarIA"  
**Entorno de Operación:** Servidor Local Portátil NOMAD (Offline-First)  
**Destinatarios:** Agentes de Desarrollo de Software, Diseñadores EdTech, Ingenieros de IA y Prompters.

---

## 1. INTRODUCCIÓN Y MARCO FILOSÓFICO

### 1.1 El "Caballo de Troya" Pedagógico: Evaluación Invisible (Stealth Assessment)
El desarrollo de los minijuegos para **AprenderIA** se rige bajo la premisa de eliminar por completo la evaluación punitiva y tradicional. Los estudiantes de Educación Básica Regular (EBR) no deben percibir que están rindiendo una prueba, examen o test. El minijuego actúa como un "Caballo de Troya": la experiencia del usuario es 100% lúdica e inmersiva, mientras que en segundo plano un motor de telemetría invisible recopila evidencia continua sobre el desarrollo de sus competencias cognitivas.

### 1.2 Gamificación Intrínseca vs. Superficial
Queda **estrictamente prohibido** implementar "gamificación superficial" o el patrón antipedagógico denominado *"brócoli bañado en chocolate"* (ejemplo: *Prodigy Math*), donde la resolución de ejercicios tradicionales en hojas flotantes sirve como un simple "peaje" para ejecutar acciones de juego como disparar o atacar.

En su lugar, los minijuegos deben emplear **gamificación intrínseca o estructural**:
* **El concepto académico ES la mecánica de juego.** Si se enseña conservación de masa, la mecánica consiste en canalizar fluidos; si se enseña álgebra, la mecánica es equilibrar una balanza física o combinar bloques espaciales (*DragonBox*); si se enseña programación o lógica, la mecánica es modificar sintácticamente las leyes del mundo virtual (*Baba Is You*) o construir autómatas (*SpaceChem*, *Turing Tumble*).

### 1.3 Psicología del *"Failing Forward"* (Fracasar Hacia Adelante)
El error no es una falta; es la fuente primaria de información del sistema para reestructurar el modelo mental del alumno:
1. **Tiempo de reinicio instantáneo ($\Delta t \to 0$):** Opción de deshacer paso a paso ($\text{Ctrl}+Z$) o reiniciar el nivel en milisegundos. Elimina el costo emocional y la ansiedad por el fracaso.
2. **Infinitud de intentos:** Queda prohibido el uso de "vidas", "game overs" o penalizaciones punitivas de puntos que activen respuestas de ansiedad matemática/científica.
3. **Retroalimentación tipo *Sandbox*:** Las soluciones incorrectas no muestran pantallas rojas de error abstracto ("Incorrecto"). La simulación ejecuta mecánicamente el diseño del alumno para mostrar visualmente *por qué* falló (ej. la estructura colapsa en el punto exacto de tensión o la válvula se desborda por exceso de volumen).

---

## 2. DIVERSIFICACIÓN COGNITIVA Y PEDAGÓGICA POR NIVELES

### 2.1 Educación Primaria (6 a 11 años / III, IV y V Ciclo EBR)
* **Enfoque Cognitivo:** Manipulación concreta, sensorial e intuición espacial. Reducción drástica de la carga cognitiva extrínseca.
* **Directrices de Diseño:**
  * Suprimir la representación numérica abstracta o la notación simbólica en las etapas iniciales de cada tema.
  * Utilizar metáforas analógicas físicas (volúmenes de agua, pesos en balanzas, engranajes, encaje de bloques).
  * Andamiaje de aislamiento de variables: presentar un único reto conceptual por nivel.
  * Transición gradual: solo cuando el alumno domina la intuición concreta del patrón, el minijuego superpone progresivamente los símbolos matemáticos o científicos sobre los objetos manipulados.

### 2.2 Educación Secundaria (12 a 16 años / VI y VII Ciclo EBR)
* **Enfoque Cognitivo:** Abstracción, modelado, lógica formal, optimización de recursos y resolución de problemas comunitarios.
* **Directrices de Diseño:**
  * Contextualización en problemas locales del Perú (gestión de cuencas de agua, diseño de canales de regadío, eficiencia energética solar, distribución de materiales).
  * Retos de optimización multi-variable (ej. resolver el problema usando la menor cantidad de piezas, ciclos de ejecución o tiempo).
  * Integración de pensamiento computacional: estructuras de control (bucles `for`/`while`, condicionales `if/else`), funciones reutilizables y análisis de algoritmos.

---

## 3. ARQUITECTURA TÉCNICA Y REGLAS DE PROGRAMACIÓN (OFFLINE-FIRST)

### 3.1 Stack Tecnológico Obligatorio
* **Frontend:** HTML5 nativo (Canvas 2D / WebGL ultraligero) utilizando **Vanilla JavaScript (ES6+)** o el motor **Phaser.io (v3+)**.
* **Prohibición de Dependencias Externas:** No se permite el uso de frameworks pesados (React, Angular) ni llamadas a CDNs externos (Google Fonts, bibliotecas remotas). Todo el código, fuentes CSS y assets de audio/imagen deben ser locales.

### 3.2 Rendimiento en Hardware Precario (Tabletas Gubernamentales)
Los minijuegos deben ejecutarse fluidamente en navegadores de dispositivos con 1GB a 2GB de RAM y procesadores Quad-Core limitados.
* **Objetivo de Rendimiento:** 60 FPS estables a resolución HD/WSVGA ($1024 \times 600$ o $1280 \times 720$).
* **Patrones de Código Requeridos:**
  * **Object Pooling:** Reutilizar objetos del Canvas (partículas, proyectiles, bloques) para evitar pausas por *Garbage Collection*.
  * **Texture Atlases / Spritesheets:** Consolidar gráficos en hojas de sprites únicas para minimizar llamadas a dibujo (*Draw Calls*).
  * **Audio Web Audio API Optimizado:** Muestras de sonido comprimidas en formato OGG/MP3 de bajo bitrate ($<96\text{ kbps}$).

### 3.3 Protocolo de Comunicación con el Servidor NOMAD
El minijuego debe funcionar de forma autónoma en el cliente. Al finalizar un micro-reto o en intervalos estratégicos, el minijuego emite un paquete de datos asíncrono vía `fetch()` / `navigator.sendBeacon()` hacia la API local del servidor NOMAD (`http://nomad.local/api/v1/telemetry`).

---

## 4. SISTEMA DE TELEMETRÍA OCULTA (STEALTH ASSESSMENT)

El motor de telemetría debe implementarse bajo los estándares **ECD (Evidence-Centered Design)**, **ATMSG (Activity Theory-based Model)** y **xAPI / ADAGE**.

```
+-------------------------------------------------------------------------+
|                      CLIENTE (Minijuego HTML5/JS)                        |
|                                                                         |
|  [ Módulo de Juego ] --(Eventos UI)--> [ Event Listener de Telemetría ] |
+----------------------------------------------------+--------------------+
                                                     |
                                                     | JSON Payload (Asíncrono)
                                                     v
+-------------------------------------------------------------------------+
|                     SERVIDOR LOCAL NOMAD (Offline)                       |
|                                                                         |
|  [ Motor IA AprenderIA ] --(DDA / Hints)--> [ Dashboard EducarIA ]      |
+-------------------------------------------------------------------------+
```

### 4.1 Métricas Clave a Capturar
Cada interacción en el DOM/Canvas debe ser auditada silenciosamente capturando:

1. **Latencia Cognitiva ($\Delta T_{exec}$):**
   * **Fórmula:** $\Delta T_{exec} = t_{\text{primer\_clic}} - t_{\text{render\_nivel}}$
   * **Significado:** Mide el tiempo de procesamiento y planificación prospectiva antes de actuar. Un $\Delta T_{exec}$ demasiado bajo con fallas inmediatas indica "ensayo y error ciego". Un $\Delta T_{exec}$ moderado con éxito indica planificación exitosa.
2. **Detección de Frustración (*Rage Clicks*):**
   * **Fórmula:** $\ge 4$ clics en un radio $<30\text{px}$ en un intervalo de time $\Delta t < 1.5\text{s}$.
   * **Significado:** Identifica bloqueo cognitivo, impotencia o falla de usabilidad. Dispara alertas para que el tutor adaptativo **AprenderIA** reduzca la dificultad o provea una pista visual.
3. **Trazabilidad del Árbol Lógico (Rutas Descartadas):**
   * Registro secuencial de cada hipótesis intentada, piezas colocadas y deshechas ($\text{Ctrl}+Z$). Distingue entre "fracaso estratégico/productivo" (exploración deliberada de límites) y "flote desorientado".
4. **Frecuencia de Consulta de Ayudas y Pausas (*Hint Usage & Pause Time*):**
   * Mide el tiempo en estado de pausa y la dependencia de pistas frente a la autonomía en la resolución.

### 4.2 Esquema de Datos JSON (Estructura de Evento xAPI/ADAGE)
Todo evento telemétrico enviado al servidor debe seguir estrictamente este contrato JSON:

```json
{
  "session_id": "SESS-2026-0982",
  "student_id": "STU-8842",
  "game_id": "steam_balance_algebra_v1",
  "level_id": "level_04_isolation",
  "timestamp": 1790875200000,
  "metrics": {
    "cognitive_latency_ms": 4250,
    "total_execution_time_ms": 18400,
    "rage_clicks_detected": 0,
    "undo_count": 2,
    "attempts_count": 1,
    "hint_requested": false,
    "decision_tree_path": ["place_weight_left", "undo", "place_weight_right", "balance_achieved"]
  },
  "assessment_evidence": {
    "competency_node": "variable_isolation_equivalence",
    "mastery_score": 0.92,
    "strategy_type": "thoughtful_exploration_strategic"
  }
}
```

---

## 5. REGLAS DE UI / UX Y DISEÑO INTERACTIVO

### 5.1 Principios de Usabilidad e Inclusividad (WCAG 2.1)
* **Claridad Visual:** Utilizar paletas de colores con alto contraste accesible. No confiar únicamente en el color para transmitir información (usar formas e íconos redundantes para estudiantes con daltonismo).
* **Zero Text Overload:** Reducir texto explicativo al mínimo. Las instrucciones deben ser animadas o demostradas mediante micro-interacciones visuales en lugar de bloques de texto.
* **Control Físico Adaptado:** Objetos de arrastrar y soltar (*drag-and-drop*) con áreas de colisión (*hitboxes*) generosas (mínimo $48 \times 48\text{px}$) para facilitar la interacción táctil en pantallas de tabletas.

### 5.2 Gestión de la Carga Cognitiva y Estado de Flujo
* **Micro-Retos:** Niveles estructurados para completarse en ventanas de tiempo de **3 a 8 minutos**.
* **Sin Cronómetros Punitivos:** Evitar barras de tiempo en cuenta regresiva que generen ansiedad matemática, salvo en minijuegos donde la velocidad de reacción sea el concepto físico a simular.
* **Transparencia en la Simulación:** Si una hipótesis falla, los vectores de fuerza o flujos deben cambiar de color (ej. de verde a amarillo/rojo) en el punto exacto de la falla para guiar la atención cognitiva hacia la causa raíz.

---

## 6. PSICOLOGÍA E INGENIERÍA CONDUCTUAL (MOTIVACIÓN SOSTENIBLE)

### 6.1 Alineación con la Teoría de la Autodeterminación (SDT)
1. **Autonomía:** Proveer múltiples rutas válidas para resolver un mismo problema. Reconocer soluciones ineficientes pero funcionales, e invitar posteriormente a la optimización voluntaria.
2. **Competencia:** Desbloquear nuevas herramientas conceptuales (ej. acceso a bucles tras dominar secuencias) en lugar de otorgar simples números o barras vacías.
3. **Pertenencia:** Permitir la comparación anónima de eficiencia estructural o algorítmica mediante histogramas o métricas comunitarias del aula sin ranking punitivo.

### 6.2 Bucle de Ajuste Dinámico de Dificultad (DDA)
El motor de juego debe alternar entre tres estados dinámicos gestionados por el tutor adaptativo **AprenderIA**:
* **Si Detección de Frustración = Alta (Rage Clicks / Alta Latencia + Fallas):** Bajar complejidad, aislar la variable afectada y proveer andamiaje visual.
* **Si Estado de Flujo = Óptimo (Velocidad constante + Baja tasa de error):** Mantener curva de progresión paramétrica.
* **Si Desafío = Bajo (Dominio inmediato / $\Delta T_{exec}$ mínimo):** Introducir restricciones de optimización (ej. límites de piezas o eficiencia de energía).

---

## 7. PATRONES DE MECÁNICAS STEAM RECOMENDADAS

| Disciplina | Mecánica Central Recomendada | Metáfora Visual / Juego Referencia | Evidencia Evaluada |
| :--- | :--- | :--- | :--- |
| **Aritmética Básica** | Conservación y flujo de volumen de líquidos / Masas. | Canales de agua con compuertas de suma y resta. | Composición y descomposición numérica. |
| **Álgebra** | Balance isomórfico en balanza espacial. | Balanza de pesas y cofres (*DragonBox*). | Transposición y aislamiento de la variable $x$. |
| **Química** | Enlaces atómicos y valencias mediante trazado de rutas. | Reactores y manipuladores moleculares (*SpaceChem*). | Estequiometría, enlaces covalentes/iónicos. |
| **Física / Estructuras** | Ensamblaje modular y equilibrio estático de fuerzas ($\sum F = 0$). | Construcción de puentes y naves (*Kerbal Space Program*). | Vectores de tensión, compresión y fricción. |
| **Lógica / Computación** | Modificación de sintaxis physically-in-game / Autómatas. | Empuje de bloques de palabras (*Baba Is You*) / Canicas (*Turing Tumble*). | Metaprogramación, lógica binaria y secuencias. |

---

## 8. CHECKLIST DE CONTROL DE CALIDAD PARA AGENTES DE DESARROLLO

Antes de dar por finalizado y desplegar cualquier minijuego STEAM para el ecosistema **AprenderIA & EducarIA**, el agente o desarrollador debe verificar:

- [ ] **100% Offline:** ¿El juego corre abriendo el archivo `index.html` sin conexión a internet ni llamadas a CDNs externos?
- [ ] **Desempeño:** ¿Mantiene 60 FPS estables en emulación de dispositivos de gama baja (1GB-2GB RAM)?
- [ ] **Gamificación Intrínseca:** ¿El concepto educativo es la mecánica central o hay un "examen disfrazado"?
- [ ] **Failing Forward:** ¿Tiene botón de deshacer/reinicio en $<100\text{ms}$ y reintentos infinitos sin perder vidas?
- [ ] **Telemetría Transparente:** ¿Ejecuta el script en segundo plano y envía el payload JSON válido con $\Delta T_{exec}$, *rage clicks* y árbol de decisiones?
- [ ] **UI/UX Accesible:** ¿Los botones táctiles miden al menos $48\times 48\text{px}$ y no requiere textos explicativos abrumadores?
- [ ] **Integración NOMAD:** ¿La salida de datos es compatible con el Dashboard de Alerta Temprana de **EducarIA**?

---
*Este documento debe ser respetado rigurosamente por todos los agentes autónomos de código y diseñadores que contribuyan al repositorio del proyecto.*
