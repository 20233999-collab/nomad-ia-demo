# 🌿 PRODUCT REQUIREMENTS DOCUMENT (PRD)
## Minijuego STEAM: "Eco-Runner Andino: La Red Trófica"
### Gamificación Intrínseca del Flujo de Energía Ecológica en 3 Carriles

> **Código de Módulo:** `NOMAD-STEAM-BIO-01`  
> **Versión del Documento:** `1.0.0`  
> **Target Audiencia:** Estudiantes de 10 a 14 años (5to/6to Primaria y 1ro/2do Secundaria EBR - Ciclos V y VI)  
> **Stack Técnico:** HTML5 Canvas 2D nativo / Vanilla JavaScript (ES6+)  
> **Modo de Operación:** 100% Offline (Servidor Local NOMAD / Tabletas de 1GB-2GB RAM)  
> **Mecánica Base:** 3-Lane Runner con Flujo de Biomasa, Regla del 10% y Redes Tróficas  

---

## 1. INTRODUCCIÓN Y VISIÓN DEL PRODUCTO

### 1.1 El Problema Pedagógico
En la educación en ciencias (Biología y Ecología), las **redes tróficas y el flujo de energía** se enseñan predominantemente mediante diagramas estáticos en papel: flechas unidireccionales entre dibujos de animales. Esto acarrea dos confusiones conceptuales masivas y persistentes:
1. **La Paradoja de la Flecha Trófica:** Más del 60% de los estudiantes confunde la dirección de la flecha: creen que la flecha apunta a *"lo que el animal come"* en lugar de señalar *"hacia dónde se transfiere la energía"*.
2. **Desconexión con la Biomasa:** Los alumnos no asimilan la **Regla del 10% de Lindeman** (la energía solar captada por los productores disminuye drásticamente conforme asciende en la pirámide alimenticia), concibiendo a los depredadores como seres todopoderosos e infinitos en lugar de organismos energéticamente vulnerables al colapso de su base vegetal.
3. **El Síndrome de la Trivia Aburrida:** Los juegos educativos convencionales convierten la ecología en exámenes de opción múltiple disfrazados, donde esquivar un obstáculo no tiene nada que ver con el hábitat andino.

### 1.2 La Solución: Eco-Runner Andino
**Eco-Runner Andino** convierte el desplazamiento por tres carriles (*3-Lane Runner*) en una **simulación viva del flujo energético de un ecosistema andino**:
* El estudiante controla al **Guardián de la Biodiversidad** (encarnado por el zorrito científico *Chancay*) recorriendo tres senderos de la Puna andina.
* Para mantenerse en carrera y desbloquear la restauración del paisaje, **no se recolectan monedas doradas vacías**: el jugador debe recolectar la energía en su estricto orden biológico:
  $$\text{Energía Solar} \longrightarrow \text{Productores (Plantas)} \longrightarrow \text{Herbívoros} \longrightarrow \text{Carnívoros} \longrightarrow \text{Descomponedores}$$
* Si el alumno intenta consumir un depredador antes que la base vegetal, el ecosistema experimenta un desbalance ecológico tangible: la energía decae y el ciclo debe recomponerse.
* Los obstáculos no son muros abstractos: son **amenazas reales a los ecosistemas peruanos** (residuos plásticos, relaves mineros tóxicos, especies invasoras) que deben ser esquivados con agilidad motriz.

---

## 2. MARCO CURRICULAR (MINEDU CNEB)

* **Área Curricular:** Ciencia y Tecnología.
* **Competencia:** *Explica el mundo físico basándose en conocimientos sobre los seres vivos, materia y energía, biodiversidad, Tierra y universo.*
* **Capacidad:** Comprende y usa conocimientos sobre los seres vivos, materia y energía, biodiversidad, Tierra y universo.
* **Desempeños Evaluados:**
  * Justifica que la energía en un ecosistema fluye unidireccionalmente desde los productores primarios hacia los consumidores y descomponedores.
  * Explica cómo la alteración de una población (ej. deforestación del ichu o caza de vicuñas) impacta toda la red trófica.
  * Identifica el rol crítico de los descomponedores (hongos y bacterias) en el reciclaje de materia inorgánica hacia el suelo.

---

## 3. PEDAGOGÍA & GAMIFICACIÓN INTRÍNSECA (LA CIENCIA ES LA MECÁNICA)

Cada elemento que cae por los 3 carriles del Canvas pertenece a un nivel trófico rigurosamente definido con atributos visuales, sonoros y mecánicos propios:

```
+=============================================================================+
|             TAXONOMÍA DE ELEMENTOS TRÓFICOS EN "ECO-RUNNER ANDINO"          |
+-------------------+--------------------+-----------+--------+---------------+
| NIVEL TRÓFICO     | ESPECIE / EJEMPLO  | COLOR     | FORMA  | FUNCIÓN GAME  |
+-------------------+--------------------+-----------+--------+---------------+
| 0. Energía Base   | Sol Andino (Inti)  | Amarillo  | Esfera | Carga Energía |
| 1. Productores    | Ichu / Quinua      | Verde     | Planta | Inicia Cadena |
| 2. Consumidores 1°| Vicuña / Cuy / Taruca | Ámbar  | Silueta| Transfiere E. |
| 3. Consumidores 2°| Zorro / Puma Andino| Carmesí   | Felino | Cierra Ciclo  |
| 4. Descomponedores| Hongos Micorrícicos| Violeta   | Seta   | Recicla Suelo |
| X. Amenaza Tóxica | Relave / Plástico  | Negro/Gris| Basura | Obstáculo     |
+-------------------+--------------------+-----------+--------+---------------+
```

### 3.1 La Regla de la Secuencia Energética
El jugador cuenta con un **Indicador de Estado Trófico** en la interfaz superior que muestra el eslabón requerido en ese instante:
1. **Paso 1:** Debe recolectar **Energía Solar o Productores** (Ichu / Puya Raimondii).
2. **Paso 2:** Habiendo fijado la energía fotosintética, se activa la necesidad de alimentar a un **Herbívoro** (Vicuña / Vizcacha).
3. **Paso 3:** Una vez con biomasa herbívora disponible, el depredador tope (**Puma Andino o Cóndor**) puede ser alimentado con éxito.
4. **Paso 4 (Bonus Ecosistémico):** Recolectar **Hongos Descomponedores** convierte la materia orgánica residual en abono fértil, activando el modo *Pachamama Bloom* (pantalla florecida, bonus de puntos $\times 2$).

### 3.2 ¿Qué ocurre ante un error trófico? (Failing Forward)
* Si el jugador recolecta un elemento que **no corresponde a la fase activa** (ejemplo: comer un Puma cuando el avatar aún no ha pastado hierba):
  * **Sin pantalla punitiva de muerte:** No hay "Game Over", ni cuenta regresiva de vidas que expulse al alumno del aula virtual.
  * **Feedback Físico Inmediato:** El personaje experimenta un tambaleo de fricción (*screen shake* de 6 píxeles, duración 80ms) y un sonido de advertencia cómica (*"boing"* sordo).
  * **Desbalance Visible:** La barra de energía trófica se vacía un 25% y el indicador vuelve al estado *Productor*, obligando al estudiante a reconstruir la pirámide desde su base botánica.

---

## 4. PSICOLOGÍA DEL JUGADOR, GAME FEEL ("JUICE") & NEUROEDUCACIÓN

### 4.1 Reducción Drástica de Carga Cognitiva Extraña (John Sweller)
* **Cero Texto en Juego Activo:** Durante la carrera no hay párrafos ni preguntas flotantes que obstruyan la visión periférica.
* **Codificación Cromática Inmediata (Semantic Color Hierarchy):**
  * 🌿 **Verde Esmeralda (#10B981):** Vegetal / Seguro / Fuente de Vida.
  * 🌾 **Dorado Mostaza (#F59E0B):** Herbívoro / Masa Intermedia.
  * 🔴 **Rojo Fuego (#EF4444):** Depredador / Fuerza / Cuidado con el orden.
  * 🟣 **Violeta Místico (#8B5CF6):** Descomponedor / Transformación mineral.
  * 🪨 **Gris Ceniza / Negro Humo (#374151):** Contaminante / Prohibido tocar.
* El cerebro del niño aprende por **reconocimiento de patrones visuales** en menos de $150\text{ ms}$, permitiendo que niños quechua-hablantes o con dificultades de lectoescritura alcancen la misma maestría que cualquier otro estudiante.

### 4.2 El Bucle de Dopamina y Teoría del Flow (Mihaly Csikszentmihalyi)
* **Micro-satisfacción al cambiar de carril:** Cada deslizamiento táctil emite una estela de partículas de polvo andino con curva de desaceleración elástica (*cubic-bezier* simulada en Canvas).
* **El Efecto "Pachamama Bloom":** Completar una cadena trófica completa desata un estado de euforia lúdica:
  * El fondo desértico o rocoso florece instantáneamente con flores de Kantuta y queñuales dorados.
  * El tempo musical se acelera un 15% con acordes pentatónicos andinos ascendentes.
  * Los obstáculos tóxicos se disuelven temporalmente en mariposas polinizadoras durante 5 segundos.

### 4.3 Ergonomía Táctil y Accesibilidad Universal (WCAG 2.2 AA)
* **Zonas de Toque Gigantes (Touch Splitting):**
  * Tocar el tercio izquierdo de la pantalla $\implies$ Carril 0.
  * Tocar el tercio central de la pantalla $\implies$ Carril 1.
  * Tocar el tercio derecho de la pantalla $\implies$ Carril 2.
  * También responde a deslizamiento (*Swipe Left / Swipe Right*) y teclado físico (`A / D` o Flechas `← / →`).
* **Relación de Contraste:** Mínimo **6.5:1** entre los senderos de tierra y los elementos móviles, garantizando visibilidad bajo la luz solar directa en patios escolares rurales.

---

## 5. ARQUITECTURA TÉCNICA DEL MOTOR CANVAS 2D

### 5.1 Especificaciones de Rendimiento y Memoria
* **Tasa de Refresco:** 60 FPS estables bloqueados por `requestAnimationFrame`.
* **Consumo de Memoria:** $<35\text{ MB}$ de Heap en navegadores móviles Chromium / WebKit.
* **Tolerancia a CPU Throttling:** Optimizado para procesadores quad-core de gama baja (Mediatek / Allwinner de tabletas MINEDU).
* **Cero Asignación Dinámica de Memoria en Loop (Zero Garbage Collection):**
  * Todos los obstáculos, hojas, animales y partículas están pre-instanciados en un **Object Pool** fijo de 20 elementos. Se activan y desactivan cambiando una bandera booleana `isActive: true/false`.

### 5.2 El Modelo Matemático Discreto de 3 Carriles
A diferencia de los runners de física continua, Eco-Runner calcula la posición horizontal mediante un vector discreto interpolado:

```javascript
// Configuración de Carriles
const LANES_COUNT = 3;
const getLaneX = (laneIndex, canvasWidth) => {
  const laneWidth = canvasWidth / LANES_COUNT;
  return laneWidth * laneIndex + (laneWidth / 2);
};

// Interpolación Suave (Lerp) del Jugador en el GameLoop (dt en segundos)
player.currentX += (getLaneX(player.targetLane, width) - player.currentX) * (1 - Math.exp(-20 * dt));
```

### 5.3 Algoritmo de Colisión Ligero (Circle-AABB Híbrido)
Dado que los carriles son enteros discretos, la colisión se valida en **tiempo $O(1)$** sin recorrer matrices espaciales:

```javascript
// Detección de colisión con costo de cálculo despreciable:
if (item.active && item.lane === player.targetLane) {
  const distanceY = Math.abs(item.y - player.y);
  if (distanceY < (player.radius + item.radius)) {
    this.handleInteraction(item);
  }
}
```

### 5.4 Sistema de Audio Procedural (Web Audio API - Cero MP3s)
El motor sintetiza audio andino mediante osciladores puros sin requerir descargas de archivos pesados:
* **Recolección Exitosa:** Acorde arpegiado pentatónico mayor en frecuencia pura:
  $$f_1 = 440\text{ Hz } (A_4) \longrightarrow f_2 = 554.37\text{ Hz } (C\#_5) \longrightarrow f_3 = 659.25\text{ Hz } (E_5)$$
* **Error Trófico:** Frecuencia baja atenuada con filtro pasa-bajo (*Low-Pass Filter* a $120\text{ Hz}$) de 120ms.
* **Pachamama Bloom:** Ráfaga de notas senoidales brillantes con modulación de frecuencia (vibrato de flauta andina).

---

## 6. PROGRESIÓN DE NIVELES (CONCRETO A SIMBÓLICO)

El juego cuenta con tres biomas andinos progresivos:

```
+-----------------------------------------------------------------------------+
| MUNDO 1: LA PRADERA DEL HUASCARÁN (Cadena Lineal Básica)                    |
| -> Velocidad: 220 px/s | 3 Eslabones: Ichu -> Vicuña -> Zorro Andino        |
| -> Objetivo: Fijar el orden trófico sin distracciones. Cero obstáculos.     |
+-----------------------------------------------------------------------------+
                                       |
                                       v
+-----------------------------------------------------------------------------+
| MUNDO 2: EL VALLE DE LAS ROCAS (Redes Tróficas y Amenazas)                  |
| -> Velocidad: 320 px/s | Eslabones múltiples: Ichu / Quinua -> Cuy / Taruca |
| -> Obstáculos: Rocas y botellas de plástico que deben esquivarse.          |
+-----------------------------------------------------------------------------+
                                       |
                                       v
+-----------------------------------------------------------------------------+
| MUNDO 3: EL CAÑÓN DEL PUMA (El Ciclo Completo de Descomposición)            |
| -> Velocidad: 420 px/s | Sol -> Planta -> Herbívoro -> Puma -> Hongos      |
| -> Mecánica: Descomponedores reciclan el suelo y activan Pachamama Bloom.   |
+-----------------------------------------------------------------------------+
```

### 6.1 Mundo 1: La Pradera del Huascarán (Nivel Sensorial y Concreto)
* **Entorno:** Pastizales andinos dorados con cielo azul despejado.
* **Especies:** Ichu ($1$) $\to$ Vicuña ($2$) $\to$ Zorro Andino ($3$).
* **Dinámica:** La velocidad es suave y constante. El jugador se familiariza con el gesto de cambiar de carril y entiende que el Zorro no se puede tocar si la Vicuña no fue recolectada antes.

### 6.2 Mundo 2: El Valle de las Rocas (Nivel Intermedio - Redes y Amenazas)
* **Entorno:** Quebrada pedregosa con vientos y matorrales.
* **Especies:** Aparecen alternativas tróficas: el alumno puede alimentar a un **Cuy** o a una **Taruca**, ambos herbívoros válidos para sostener al depredador.
* **Amenazas Antrópicas:** El hombre ha dejado basura plástica y montículos de desmonte. Tocar un obstáculo reduce la velocidad y resta biomasa.

### 6.3 Mundo 3: El Cañón del Puma (Nivel Avanzado - Ciclos Biogeoquímicos)
* **Entorno:** Cañón imponente de noche estrellada andina con nieve en las cumbres.
* **Especies:** El Puma Andino corona la pirámide, seguido por la aparición de **Hongos Descomponedores**.
* **El Ciclo Cerrado:** Al recolectar el hongo, la tierra infértil se ilumina con bio-luminiscencia, el suelo se regenera y la cadena vuelve a empezar con una explosión de energía.

---

## 7. TELEMETRÍA OCULTA & ALERTA TEMPRANA PARA EDUCARIA

El minijuego opera como una sonda psicométrica silenciosa que no estresa al estudiante con preguntas de examen, pero extrae métricas cognitivas profundas para el docente:

### 7.1 Métricas Capturadas en Tiempo Real
1. **$\Delta T_{decision}$ (Tiempo de Decisión Trófica):** Milisegundos transcurridos desde que el siguiente ítem aparece en el horizonte superior hasta que el jugador inicia el cambio de carril hacia él.
2. **Tasa de Inversión Trófica ($E_{inv}$):** Frecuencia con la que el alumno intenta recolectar consumidores secundarios antes que primarios. Permite detectar si el alumno piensa que *"los animales grandes comen todo"* sin requerir vegetales.
3. **Índice de Maniobras de Pánico (*Panic Lane Swaps*):** Más de 3 cambios de carril espasmódicos en menos de $400\text{ ms}$, indicador de estrés psicomotriz o falta de anticipación visual.
4. **Resiliencia al Obstáculo:** Tiempo que tarda el alumno en retomar la secuencia correcta tras una colisión involuntaria.

### 7.2 Esquema del Payload JSON (`POST /api/telemetry`)
Al finalizar una sesión de juego o cada 45 segundos, se envía una ráfaga cifrada y compacta al servidor local de aula:

```json
{
  "student_id": "alumno_042",
  "game_id": "NOMAD-STEAM-BIO-01",
  "session_id": "sess_88291a_runner",
  "world_reached": 2,
  "score": 1450,
  "chains_completed": 6,
  "metrics": {
    "avg_decision_latency_ms": 312,
    "trophic_inversion_errors": 1,
    "obstacle_hits": 2,
    "panic_swaps_count": 0,
    "bloom_activations": 2
  },
  "pedagogical_status": "MASTERY_HIGH",
  "timestamp": "2026-10-02T14:45:00Z"
}
```

### 7.3 Semáforo Docente en el Dashboard EducarIA
* 🟢 **Verde (Comprensión Consolidada):** Secuencia energética fluida ($E_{inv} < 10\%$, latencia $<400\text{ ms}$). El estudiante domina el flujo unidireccional de energía.
* 🟡 **Ámbar (Duda en Redes Tróficas):** El alumno domina la cadena lineal simple pero duda al enfrentarse a múltiples herbívoros en el Mundo 2. EducarIA sugiere una dinámica grupal de dibujo de redes alimenticias.
* 🔴 **Rojo (Confusión de Flujo Energético):** Múltiples intentos reiterados de capturar carnívoros directamente o ignorar a los productores. EducarIA alerta: *"El alumno concibe a los depredadores de forma aislada; programar refuerzo sobre fotosíntesis y base alimenticia"*.

---

## 8. DEFINITION OF DONE (DoD) & CRITERIOS DE ACEPTACIÓN TÉCNICA

Para considerar el minijuego 100% listo para producción en el ecosistema NOMAD-IA:

- [ ] **1. Rendimiento 60 FPS Certificado:** Probado en navegador bajo limitación de CPU a $4\times$ slowdown en DevTools sin tartamudeos (*zero stutter*).
- [ ] **2. 100% Offline-First:** Ejecutable desde `file://` o servidor Express local sin peticiones a CDNs externas ni fuentes remotas.
- [ ] **3. Arquitectura <350 Líneas:** Código limpio, legible y modular en Vanilla JavaScript dentro de un solo archivo HTML autónomo o módulo ES6.
- [ ] **4. Ergonomía Táctil Universal:** Cambio de carril mediante 3 zonas de toque táctil divididas, swipe y teclado de flechas.
- [ ] **5. Audio Web Audio API:** Efectos sintetizados sin assets de sonido externos.
- [ ] **6. Telemetría Asíncrona:** Captura transparente de eventos y despacho resiliente al backend local `/api/telemetry`.
- [ ] **7. Cumplimiento Estricto de Reglas del Proyecto:** Cero commits automáticos de git y respeto total a la integridad del archivo `contexto.md`.
