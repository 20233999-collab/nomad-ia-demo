# 🎮 GUÍA DE INSPIRACIÓN: 10 MINIJUEGOS STEAM DE CULTURA POP
## Mecánicas Legendarias, Implementación Ultraligera y Progresión Pedagógica

> **Proyecto:** Ecosistema EdTech NOMAD-IA (AprenderIA & EducarIA)  
> **Entorno de Ejecución:** HTML5 Canvas 2D / Vanilla JavaScript (100% Offline-First)  
> **Hardware Objetivo:** Tabletas de gama baja (1GB - 2GB RAM, 60 FPS estables)  
> **Filosofía Base:** *Gamificación Intrínseca* (el concepto académico **ES** la mecánica, prohibido el "brócoli bañado en chocolate") y *Failing Forward* (reinicio en $<100\text{ ms}$, cero vidas punitivas).

---

## ÍNDICE DE MINIJUEGOS

1. [Enlace Crush — Química Molecular](#1-enlace-crush--química-molecular-ref-candy-crush) *(Ref: Candy Crush / Match-3)*
2. [Flappy Rover: Gravedad Cero — Física Newtoniana](#2-flappy-rover-gravedad-cero--física-newtoniana-ref-flappy-bird) *(Ref: Flappy Bird)*
3. [Voltio Bros: Circuito en Fuga — Electrónica](#3-voltio-bros-circuito-en-fuga--electrónica-ref-super-mario-bros) *(Ref: Super Mario Bros)*
4. [Cañón Andino — Física de Vectores](#4-cañón-andino--física-de-vectores-ref-angry-birds) *(Ref: Angry Birds)*
5. [Fracción Tetris: La Barra Entera — Aritmética](#5-fracción-tetris-la-barra-entera--aritmética-ref-tetris) *(Ref: Tetris)*
6. [Snake Algorítmica — Pensamiento Computacional](#6-snake-algorítmica--pensamiento-computacional-ref-snake--pac-man) *(Ref: Snake / Pac-Man)*
7. [Bio-Ninja: Clasificación Celular — Biología](#7-bio-ninja-clasificación-celular--biología-ref-fruit-ninja) *(Ref: Fruit Ninja)*
8. [Cuerdas Andinas: El Péndulo Solar — Ingeniería Mecánica](#8-cuerdas-andinas-el-péndulo-solar--ingeniería-mecánica-ref-cut-the-rope) *(Ref: Cut the Rope)*
9. [Eco-Runner: La Cadena Trófica — Ecología](#9-eco-runner-la-cadena-trófica--ecología-ref-subway-surfers) *(Ref: Subway Surfers)*
10. [Óptica Breakout: Rayos y Prismas — Física Óptica](#10-óptica-breakout-rayos-y-prismas--física-óptica-ref-breakout--arkanoid) *(Ref: Breakout / Arkanoid)*

---

```
+=============================================================================+
|                      MATRIZ DE IMPLEMENTACIÓN ULTRALIGERA                   |
+----------------------+--------------------+-----------------+---------------+
| MINIJUEGO            | GÉNERO POP         | ÁREA STEAM      | MOTOR CANVAS  |
+----------------------+--------------------+-----------------+---------------+
| 1. Enlace Crush      | Match-3            | Química         | Matriz 2D     |
| 2. Flappy Rover      | One-Tap Runner     | Física Gravedad | Cinemática 1D |
| 3. Voltio Bros       | Platformer 2D      | Robótica        | Grid & Tiles  |
| 4. Cañón Andino      | Slingshot          | Vectores        | Balística 2D  |
| 5. Fracción Tetris   | Stacking Blocks    | Fracciones      | Bar Stacking  |
| 6. Snake Algoritmo   | Discrete Grid      | Programación    | Queue Commands|
| 7. Bio-Ninja         | Swipe / Slice      | Biología        | Line Segment  |
| 8. Cuerdas Andinas   | Pendulum Physics   | Ingeniería      | Trigonometría |
| 9. Eco-Runner        | 3-Lane Runner      | Ecología        | Lane Switcher |
| 10. Óptica Breakout  | Paddle / Reflector | Óptica Luz      | Raycast/Bounce|
+----------------------+--------------------+-----------------+---------------+
```

---

### 1. Enlace Crush — Química Molecular (Ref: Candy Crush)

#### 🌟 1.1 Referencia Pop Culture e Inspiración
* **Juego Original:** *Candy Crush Saga* (King, 2012) / *Bejeweled* (PopCap, 2001).
* **Por qué es legendario y adictivo:** Utiliza el bucle de satisfacción inmediata del *Match-3*: deslizar un dedo, alinear piezas complementarias y desatar reacciones en cadena con sonidos brillantes. La satisfacción visual de ver una cuadrícula desordenada resolverse en combinaciones armoniosas genera altos niveles de dopamina y retención.

#### 🧪 1.2 La Analogía STEAM Intrínseca
* **Concepto Curricular:** Estructura atómica, enlaces químicos (covalente e iónico), electrones de valencia y formación de moléculas elementales ($H_2O, CO_2, NaCl$).
* **Mecánica:** Las fichas no son dulces de colores aleatorios; son **átomos con "electrones de valencia"** visualizados como conectores magnéticos en sus bordes:
  * 🔵 **Hidrógeno ($H$):** 1 conector.
  * 🔴 **Oxígeno ($O$):** 2 conectores.
  * ⚫ **Carbono ($C$):** 4 conectores.
  * 🟢 **Sodio ($Na^+$) / Cloro ($Cl^-$):** Polos magnéticos iónicos ($+ / -$).
* Al deslizar átomos que forman una molécula químicamente estable (ej. 2 de $H$ junto a 1 de $O$), los enlaces se cierran con una animación de destello molecular, liberan energía térmica y despejan espacio en el tablero. Si el alumno intenta emparejar combinaciones imposibles (ej. 2 sodios juntos), los átomos vibran y rebotan elásticamente a su posición inicial sin penalización.

#### 🛠️ 1.3 Arquitectura de Implementación Sencilla (Canvas 2D)
* **Estructura de Datos:** Una matriz bidimensional simple de JavaScript: `const grid = Array(6).fill().map(() => Array(6).fill(null))`.
* **Física y Lógica:** Detección de adyacencia horizontal/vertical. No requiere motor de colisiones; solo comprobar si los átomos vecinos satisfacen la regla del octeto o valencia:
  $$\text{Fórmula Agua: } H + O + H \implies H_2O \quad (\text{Estable})$$
* **Audio Web Audio API:** Síntesis de acorde mayor pentatónico en frecuencia pura ($440\text{Hz} \to 554\text{Hz} \to 659\text{Hz}$) usando un oscilador de onda senoidal de 80ms de duración.

#### 📈 1.4 Progresión de Niveles (Fases Concretas a Simbólicas)
* **Nivel 1 (Básico - Enlace de Agua):** Solo aparecen fichas de Hidrógeno y Oxígeno. El tablero enseña intuitivamente que cada esfera roja necesita dos esferas azules a los costados para cerrarse.
* **Nivel 2 (Intermedio - La Sal y el Aire):** Se incorporan enlaces iónicos ($Na^+ + Cl^-$) y dióxido de carbono ($O=C=O$, enlaces dobles). El alumno debe planificar combinaciones de 3 o 4 piezas en forma de "T" o "L".
* **Nivel 3 (Avanzado - Hidrocarburos y Reacciones en Cadena):** Aparece el Carbono y moléculas de Metano ($CH_4$). Se introduce la meta de optimización: crear moléculas complejas genera un "Efecto Cascada" que limpia líneas enteras.

#### 📡 1.5 Telemetría Oculta & Alerta Temprana
* **Métrica Capturada:** Tasa de intentos de enlaces imposibles en $<1.2\text{ s}$ (ensayo y error impulsivo) vs. tiempo de planificación pre-movimiento ($\Delta T_{exec}$).
* **Semáforo Docente:** Si el alumno intenta reiteradamente unir aniones con aniones ($Cl^- + Cl^-$), EducarIA alerta: *"El estudiante presenta dificultad con la polaridad iónica; sugerir repaso de atracción de cargas opuestas"*.

---

### 2. Flappy Rover: Gravedad Cero — Física Newtoniana (Ref: Flappy Bird)

#### 🌟 2.1 Referencia Pop Culture e Inspiración
* **Juego Original:** *Flappy Bird* (Dong Nguyen, 2013) / *Jetpack Joyride* (Halfbrick, 2011).
* **Por qué es legendario y adictivo:** Control de **un solo toque (One-Tap Control)** con respuesta física brutalmente directa. La tensión constante entre la gravedad que tira hacia abajo y el pulso manual que eleva al personaje genera una concentración inmersiva absoluta.

#### 🌌 2.2 La Analogía STEAM Intrínseca
* **Concepto Curricular:** Segunda Ley de Newton ($F = m \cdot a$), aceleración de la gravedad diferencial ($g$), inercia y cantidad de movimiento.
* **Mecánica:** El Rover de exploración de Chancay navega a través de cavernas espaciales en distintos cuerpos celestes.
  * Cada toque en la pantalla enciende los propulsores aplicando una fuerza vertical constante hacia arriba ($F_{thrust}$).
  * La caída libre está gobernada por la constante de gravedad del planeta activo ($g_{planeta}$).
  * El alumno no lee números aburridos: **siente físicamente en el dedo la inercia**. En la Luna el Rover flota suavemente; en Júpiter el vehículo es pesadísimo y requiere pulsos vigorosos y rápidos para no estrellarse.
* *Failing Forward:* Si el Rover toca el techo o suelo, unos amortiguadores rebotan el vehículo hacia el centro en $<50\text{ ms}$ sin mensaje de "Game Over" ni vidas que se acaben.

#### 🛠️ 2.3 Arquitectura de Implementación Sencilla (Canvas 2D)
* **Estructura de Datos:** Un objeto de partícula: `const rover = { y: 200, vy: 0, mass: 10 }`.
* **Física y Lógica:** Integración de Euler en 2 líneas dentro del `requestAnimationFrame`:
  ```javascript
  rover.vy += gravity * dt; // gravity cambia según el planeta
  rover.y += rover.vy * dt;
  ```
* **Obstáculos:** Columnas de estalagmitas que se desplazan horizontalmente a velocidad constante ($v_x = -150\text{ px/s}$).

#### 📈 2.4 Progresión de Niveles
* **Nivel 1 (Básico - La Luna, $g = 1.6\text{ m/s}^2$):** Gravedad muy baja. El estudiante experimenta la flotación lenta y comprende la inercia prolongada.
* **Nivel 2 (Intermedio - Marte y la Tierra, $g = 3.7\text{ m/s}^2 \to 9.8\text{ m/s}^2$):** La gravedad se duplica. El ritmo de toque debe sincronizarse con mayor precisión para mantener una trayectoria sinusoidal estable.
* **Nivel 3 (Avanzado - Gigante Gaseoso Júpiter, $g = 24.8\text{ m/s}^2$):** Masa incrementada por recolección de muestras. El alumno debe calcular mentalmente el empuje continuo para evitar la aceleración exponencial de caída.

#### 📡 2.5 Telemetría Oculta & Alerta Temprana
* **Métrica Capturada:** Variabilidad de la frecuencia de pulsación (ritmo cardiaco motor) y desviación estándar de la línea central de navegación.
* **Semáforo Docente:** Identifica si el alumno comprende el concepto de inercia o si reacciona con "clics de pánico" ante aceleraciones gravitatorias elevadas.

---

### 3. Voltio Bros: Circuito en Fuga — Electrónica (Ref: Super Mario Bros)

#### 🌟 3.1 Referencia Pop Culture e Inspiración
* **Juego Original:** *Super Mario Bros* (Nintendo, 1985) / Plataformas 2D en cuadrícula.
* **Por qué es legendario y adictivo:** El desplazamiento lateral (Side-Scrolling) donde un personaje supera abismos y obstáculos saltando sobre bloques interactivos. La emoción radica en la exploración y la causa-efecto inmediata al pisar o golpear un interruptor.

#### ⚡ 3.2 La Analogía STEAM Intrínseca
* **Concepto Curricular:** Circuitos eléctricos en serie y paralelo, materiales conductores vs. aislantes, cortocircuitos y protección por resistencias (Ley de Ohm: $I = V / R$).
* **Mecánica:** El escenario es una **placa de circuito impreso (PCB)**. El protagonista es un "electrón" que debe viajar desde el polo positivo de una batería hasta encender un foco LED.
  * Los "abismos" son tramos donde el circuito está roto.
  * El alumno puede colocar bloques flotantes de materiales en las grietas:
    * 🟡 **Cobre / Grafito:** Conduce la corriente instantáneamente; el camino se ilumina con pistas doradas brillantes y el electrón puede caminar sobre él.
    * 🪵 **Madera / Goma:** Aislante; el circuito se queda en negro y el electrón no puede cruzar.
    * ⚡ **Sin Resistencia:** Si la batería es de $9V$ y no coloca una resistencia intermedia, el puente se sobrecalienta y parpadea en rojo con chispas, obligándolo a colocar una resistencia de $220\Omega$ para estabilizar el paso.

#### 🛠️ 3.3 Arquitectura de Implementación Sencilla (Canvas 2D)
* **Estructura de Datos:** Un mapa de tiles basado en números enteros: `0 = vacío`, `1 = cable`, `2 = resistencia`, `3 = aislante`.
* **Física y Lógica:** Comprobación de conectividad de grafos (algoritmo de inundación o Flood-Fill ultraligero de 10 líneas) que verifica si hay un camino continuo entre el origen y el destino.
* **Audio Web Audio API:** Ruido blanco filtrado con paso-bajo (*Low-Pass Filter*) para simular zumbidos eléctricos ($60\text{Hz}$) cuando la corriente fluye.

#### 📈 3.4 Progresión de Niveles
* **Nivel 1 (Básico - Circuito Abierto vs Cerrado):** Solo hay un hueco en el camino. El alumno experimenta colocando un trozo de cobre frente a un trozo de goma para ver qué material permite el paso de la luz.
* **Nivel 2 (Intermedio - La Resistencia Salvadora):** Voltaje elevado. El camino se quema si no se intercala una resistencia antes de que el electrón alcance el diodo LED.
* **Nivel 3 (Avanzado - Circuitos en Paralelo con Interruptores):** Dos caminos posibles hacia dos motores. El alumno activa interruptores lógicos para balancear el flujo de corriente sin apagar ninguno de los componentes.

#### 📡 3.5 Telemetría Oculta & Alerta Temprana
* **Métrica Capturada:** Cantidad de intentos con materiales aislantes antes de comprender la conductividad. Detección de sobrecalentamientos por omisión de resistencia.
* **Semáforo Docente:** Identifica vacíos conceptuales sobre la diferencia entre flujo de corriente ($I$) y diferencia de potencial ($V$).

---

### 4. Cañón Andino — Física de Vectores (Ref: Angry Birds)

#### 🌟 4.1 Referencia Pop Culture e Inspiración
* **Juego Original:** *Angry Birds* (Rovio, 2009) / *Crush the Castle* (Armor Games, 2009).
* **Por qué es legendario y adictivo:** El gesto táctil de "jalar y soltar" (*Drag-to-Aim*). La tensión física elástica tangible en la punta del dedo y la expectativa visual mientras el proyectil dibuja su parábola en el aire.

#### 🎯 4.2 La Analogía STEAM Intrínseca
* **Concepto Curricular:** Cinemática en dos dimensiones, tiro parabólico, descomposición vectorial ($v_x = v_0 \cos\theta$, $v_y = v_0 \sin\theta$) y resistencia del viento.
* **Mecánica:** Chancay opera una catapulta agrícola para enviar paquetes de semillas a andenes incas situados a diferentes distancias y alturas.
  * Al tirar de la cuerda hacia atrás, **aparecen en tiempo real dos flechas vectoriales dinámicas**:
    * 🟢 Flecha horizontal ($v_x$): permanece de longitud constante durante el vuelo.
    * 🔵 Flecha vertical ($v_y$): apunta hacia arriba al inicio y se acorta progresivamente hasta apuntar hacia abajo por efecto de la gravedad.
  * El alumno descubre de forma experimental que el **ángulo de $45^\circ$** es el que maximiza la distancia horizontal, sin necesidad de memorizar fórmulas trigonométricas.

#### 🛠️ 4.3 Arquitectura de Implementación Sencilla (Canvas 2D)
* **Estructura de Datos:**
  ```javascript
  const projectile = { x: 50, y: 350, vx: 0, vy: 0, flying: false };
  ```
* **Física y Lógica:** Ecuaciones de movimiento balístico discretas:
  $$x(t+\Delta t) = x(t) + v_x \Delta t$$
  $$y(t+\Delta t) = y(t) + v_y \Delta t, \quad v_y(t+\Delta t) = v_y(t) + g \Delta t$$
* **Feedback Gráfico:** La trayectoria previa deja un rastro de puntos translúcidos que permite al alumno ajustar su tiro basándose en el intento anterior (*Failing Forward*).

#### 📈 4.4 Progresión de Niveles
* **Nivel 1 (Básico - El Cañón Plano):** Blanco a la misma altura horizontal. El alumno experimenta únicamente con la fuerza y el ángulo para comprender el arco parabólico.
* **Nivel 2 (Intermedio - Andenes Escalonados):** El objetivo está en una terraza elevada ($y > 0$). El ángulo de $45^\circ$ ya no es el óptimo; el alumno debe incrementar la componente vertical ($v_y$).
* **Nivel 3 (Avanzado - Viento Cruzado Andino):** Se añade un vector de viento horizontal variable ($a_w$). El alumno debe compensar la fuerza externa apuntando contra la dirección del viento.

#### 📡 4.5 Telemetría Oculta & Alerta Temprana
* **Métrica Capturada:** Histéresis de ajuste de ángulo (cuántas veces cambia de ángulo antes de soltar) y correlación entre el error del tiro $N$ y la corrección aplicada en el tiro $N+1$.
* **Semáforo Docente:** Distingue si el alumno aplica corrección proporcional (pensamiento científico) o si dispara al azar con frustración.

---

### 5. Fracción Tetris: La Barra Entera — Aritmética (Ref: Tetris)

#### 🌟 5.1 Referencia Pop Culture e Inspiración
* **Juego Original:** *Tetris* (Alexey Pajitnov, 1984) / *Blockudoku*.
* **Por qué es legendario y adictivo:** El juego de encaje geométrico por excelencia. La gratificación de ordenar piezas irregulares para crear líneas completas continuas que desaparecen mágicamente con un sonido armónico.

#### 🧮 5.2 La Analogía STEAM Intrínseca
* **Concepto Curricular:** Fracciones propias, fracciones equivalentes, suma de fracciones con distinto denominador y noción de unidad entera ($1.0$).
* **Mecánica:** Los bloques que caen no son formas geométricas arbitrarias; son **segmentos de barra proporcionales a fracciones exactas**:
  * 🟦 Barra Azul = $1/2$ (ocupa el $50\%$ del ancho de la fila).
  * 🟥 Barra Roja = $1/4$ (ocupa el $25\%$).
  * 🟨 Barra Amarilla = $1/8$ (ocupa el $12.5\%$).
  * 🟩 Barra Verde = $1/3$ (ocupa el $33.3\%$).
* Cada fila del tablero tiene una capacidad física fija de **1 Unidad Entera ($1.0$)**.
* Para limpiar una fila, la suma de los bloques debe dar **exactamente 1**:
  $$\frac{1}{2} + \frac{1}{4} + \frac{1}{4} = 1.0 \implies \text{¡Fila Despejada! ✨}$$
* Si el alumno coloca un bloque que excede la unidad (ej. $1/2 + 1/2 + 1/4 = 1.25$), la fila se sobrecarga, cambia a color naranja de tensión y permite reordenar el bloque con un toque sin perder la partida.

#### 🛠️ 5.3 Arquitectura de Implementación Sencilla (Canvas 2D)
* **Estructura de Datos:** Un arreglo de filas donde cada fila almacena la suma acumulada de fracciones flotantes: `const rowSum = [0, 0, 0, 0, 0, 0]`.
* **Física y Lógica:** Comprobación aritmética con tolerancia para coma flotante:
  ```javascript
  if (Math.abs(rowSum[i] - 1.0) < 0.001) {
    clearRow(i); // Fila completada exactamente
  }
  ```

#### 📈 5.4 Progresión de Niveles
* **Nivel 1 (Básico - Mitades y Cuartos):** Solo caen piezas de $1/2$ y $1/4$. El alumno aprende visualmente que dos cuartos equivalen a media barra.
* **Nivel 2 (Intermedio - Octavos y Tercios):** Introducción de $1/8$ y $1/3$. El alumno debe resolver fracciones heterogéneas ($1/2 + 1/4 + 2/8 = 1$).
* **Nivel 3 (Avanzado - Notación Simbólica Superpuesta):** Al encajar las barras, los números fraccionarios se revelan sobre los bloques con la ecuación formal resuelta en la parte inferior de la pantalla.

#### 📡 5.5 Telemetría Oculta & Alerta Temprana
* **Métrica Capturada:** Tiempo de selección ante la necesidad de completar un espacio restante específico (ej. queda un hueco de $1/4$ y debe identificar la pieza correspondiente).
* **Semáforo Docente:** Evalúa el dominio del cálculo mental fraccionario sin recurrir al mínimo común múltiplo mecánico y descontextualizado.

---

### 6. Snake Algorítmica — Pensamiento Computacional (Ref: Snake / Pac-Man)

#### 🌟 6.1 Referencia Pop Culture e Inspiración
* **Juego Original:** *Snake* (Nokia 3310, 1997) / *Pac-Man* (Namco, 1980).
* **Por qué es legendario y adictivo:** La simplicidad de la navegación por cuadrícula discreta (*Grid Navigation*). Comer objetivos, evitar colisiones y planificar rutas en espacios reducidos.

#### 🤖 6.2 La Analogía STEAM Intrínseca
* **Concepto Curricular:** Pensamiento computacional, algoritmos secuenciales, bucles de repetición (`loops`), condicionales (`if/else`) y depuración de errores (*debugging*).
* **Mecánica:** En lugar de controlar a la serpiente o rover en vivo con una cruceta direccional, el alumno dispone de una **cinta de slots de comandos** estilo bloques visuales:
  * `[ Avanzar (N) ]` | `[ Girar Derecha ]` | `[ Girar Izquierda ]` | `[ Repetir (X) veces ]`
* El alumno analiza el laberinto, programa la secuencia lógica completa y presiona **"▶ EJECUTAR CÓDIGO"**.
* El robot cobra vida y ejecuta cada instrucción paso a paso con un resaltado visual en la cinta. Si choca contra un muro, la simulación se detiene exactamente en la instrucción errónea, permitiendo editarla con un clic sin reiniciar desde cero (*Failing Forward*).

#### 🛠️ 6.3 Arquitectura de Implementación Sencilla (Canvas 2D)
* **Estructura de Datos:** Un arreglo de instrucciones: `const program = ['FORWARD', 'TURN_RIGHT', 'FORWARD'];`.
* **Física y Lógica:** Una máquina de estados finitos que avanza un índice cada $300\text{ ms}$:
  ```javascript
  function executeStep() {
    const cmd = program[stepIndex++];
    if (cmd === 'FORWARD') moveRoverForward();
    if (cmd === 'TURN_RIGHT') rover.angle += 90;
  }
  ```

#### 📈 6.4 Progresión de Niveles
* **Nivel 1 (Básico - Secuencia Pura):** Laberintos lineales simples. El alumno debe encadenar hasta 4 órdenes secuenciales (`Avanzar ➔ Girar ➔ Avanzar`).
* **Nivel 2 (Intermedio - El Poder del Bucle):** Caminos largos repetitivos (ej. un zigzag de 8 pasos). El espacio de la cinta de instrucciones se reduce a solo 3 bloques, obligando al alumno a utilizar el comando `Repetir (4) veces { Avanzar; Girar; }`.
* **Nivel 3 (Avanzado - Sensores y Condicionales):** El camino contiene rocas que caen de forma aleatoria. El alumno debe programar: `Si (Sensor_Frente == Obstáculo) { Rodear; } Sino { Avanzar; }`.

#### 📡 6.5 Telemetría Oculta & Alerta Temprana
* **Métrica Capturada:** Eficiencia del algoritmo (instrucciones utilizadas vs. camino óptimo) y número de ciclos de depuración (*trial and error* vs. *deliberate planning*).
* **Semáforo Docente:** Identifica si el alumno comprende la reutilización de código (abstracción) o si escribe secuencias redundantes infinitas.

---

### 7. Bio-Ninja: Clasificación Celular — Biología (Ref: Fruit Ninja)

#### 🌟 7.1 Referencia Pop Culture e Inspiración
* **Juego Original:** *Fruit Ninja* (Halfbrick, 2010).
* **Por qué es legendario y adictivo:** El gesto táctil de rebanar en diagonal (*Swipe to Slice*). La satisfacción visceral del corte inmediato, la física de separación de los objetos en dos mitades y la discriminación visual en milisegundos entre frutas válidas y bombas prohibidas.

#### 🧬 7.2 La Analogía STEAM Intrínseca
* **Concepto Curricular:** Microbiología, estructura celular, diferencias entre células procariotas y eucariotas, organelas citoplasmáticas y virus.
* **Mecánica:** Chancay activa un microscopio electrónico de alta velocidad. Por la pantalla flotan diferentes microorganismos y estructuras biológicas en movimiento parabólico.
  * La misión establece un criterio taxonómico claro en la parte superior:
    * *"¡Corta únicamente células PROCARIOTAS (Bacterias sin núcleo delimitado)!"*
    * *"¡Corta las organelas responsables de la respiración celular (Mitocondrias)!"*
  * Al cortar el elemento correcto con el dedo, este se divide limpiamente revelando su interior microscópico y emitiendo un sonido de microscopía láser.
  * Si el alumno corta un organismo incorrecto, **la célula no explota con un Game Over punitivo**: se abre en cámara lenta mostrando una etiqueta explicativa integrada (ej. *"Núcleo detectado: Eucariota"*) para que el modelo mental del alumno se ajuste de inmediato.

#### 🛠️ 7.3 Arquitectura de Implementación Sencilla (Canvas 2D)
* **Estructura de Datos:** Un arreglo de partículas flotantes con radio y coordenadas: `const cells = [{ x: 100, y: 500, vx: 2, vy: -12, type: 'bacterium_procariota' }]`.
* **Física y Lógica:** Detección de intersección entre el segmento del trazo del dedo $(x_1, y_1) \to (x_2, y_2)$ y el círculo de colisión de la célula (fórmula clásica de distancia punto-recta en $<10$ líneas de JS).

#### 📈 7.4 Progresión de Niveles
* **Nivel 1 (Básico - Bacterias vs Células Complejas):** Distinción visual macroscópica. Las bacterias no tienen núcleo; las células vegetales tienen pared celular verde rígida.
* **Nivel 2 (Intermedio - Organelas Eucariotas):** Se lanzan organelas aisladas. El alumno debe identificar Mitocondrias, Cloroplastos, Ribosomas y el Núcleo Celular.
* **Nivel 3 (Avanzado - Agentes Patógenos vs Sistema Inmune):** Identificación de Virus (que no son considerados células vivas) frente a Glóbulos Blancos y Bacterias benéficas de la flora intestinal.

#### 📡 7.5 Telemetría Oculta & Alerta Temprana
* **Métrica Capturada:** Latencia de discriminación visual (tiempo entre la aparición de la partícula y el inicio del corte) y tasa de falsos positivos (cortes impulsivos).
* **Semáforo Docente:** Identifica problemas de control inhibitorio y confusión taxonómica entre virus y bacterias.

---

### 8. Cuerdas Andinas: El Péndulo Solar — Ingeniería Mecánica (Ref: Cut the Rope)

#### 🌟 8.1 Referencia Pop Culture e Inspiración
* **Juego Original:** *Cut the Rope* (ZeptoLab, 2010).
* **Por qué es legendario y adictivo:** Física basada en cuerdas elásticas y oscilaciones gravitatorias. Cortar un hilo en el ápice o en el valle del movimiento para transferir inercia a un objeto colgante.

#### 🏗️ 8.2 La Analogía STEAM Intrínseca
* **Concepto Curricular:** Conservación de la energía mecánica ($E_{total} = E_p + E_k$), tensión de cuerdas, periodo del péndulo simple ($T = 2\pi\sqrt{L/g}$) y gravedad.
* **Mecánica:** Un carro de carga andino (huaro) pende de un sistema de cables sobre un cañón montañoso.
  * El alumno debe cortar cuerdas secundarias con un deslizamiento del dedo para que la masa oscile hacia adelante.
  * En la pantalla se visualizan en tiempo real dos barras de energía sobre la carga:
    * 🔵 **Energía Potencial ($E_p$):** Máxima cuando la carga está en el punto más alto del arco de oscilación.
    * 🔴 **Energía Cinética ($E_k$):** Máxima cuando la carga cruza el punto más bajo a máxima velocidad.
  * El alumno aprende intuitivamente que si corta la cuerda en el punto más bajo, la velocidad lineal $v$ es máxima y el paquete saldrá disparado con el mayor alcance horizontal posible.

#### 🛠️ 8.3 Arquitectura de Implementación Sencilla (Canvas 2D)
* **Estructura de Datos:** Un péndulo matemático simple: `const pendulum = { length: 150, angle: Math.PI / 4, angularVelocity: 0 };`.
* **Física y Lógica:** Ecuación diferencial del péndulo sin amortiguamiento:
  $$\frac{d^2\theta}{dt^2} = -\frac{g}{L} \sin(\theta)$$
  Se integra en 3 líneas de código con `pendulum.angularVelocity += (-gravity / pendulum.length) * Math.sin(pendulum.angle) * dt`.

#### 📈 8.4 Progresión de Niveles
* **Nivel 1 (Básico - Péndulo Simple de 1 Cuerda):** Un solo cable oscilante. El alumno corta la cuerda para encestar el paquete en una plataforma situada enfrente.
* **Nivel 2 (Intermedio - Péndulos Conectados):** Dos cuerdas de diferente longitud ($L_1 < L_2$). El alumno observa que la cuerda más corta oscila más rápido ($T$ menor) y debe coordinar el corte alternado.
* **Nivel 3 (Avanzado - Reto de Energía Específica):** El paquete debe tener suficiente energía cinética para romper una barrera blanda, pero no tanta como para rebotar fuera del andén receptor.

#### 📡 8.5 Telemetría Oculta & Alerta Temprana
* **Métrica Capturada:** Error de fase temporal (en qué porcentaje del ciclo de oscilación ejecuta el corte del cable).
* **Semáforo Docente:** Diagnostica la comprensión intuitiva de la transferencia y conservación de energía mecánica.

---

### 9. Eco-Runner: La Cadena Trófica — Ecología (Ref: Subway Surfers)

#### 🌟 9.1 Referencia Pop Culture e Inspiración
* **Juego Original:** *Subway Surfers* (SYBO / Kiloo, 2012) / *Temple Run* (Imangi, 2011).
* **Por qué es legendario y adictivo:** El sistema de **3 carriles paralelos con cambio rápido de carril** (*Lane Switching*). Ritmo ininterrumpido, reflejos de esquiva y satisfacción al encadenar una línea perfecta de recompensas.

#### 🦊 9.2 La Analogía STEAM Intrínseca
* **Concepto Curricular:** Flujo de energía en los ecosistemas, niveles tróficos (Productores, Consumidores Primarios, Consumidores Secundarios y Descomponedores) y desbalance ecológico.
* **Mecánica:** Chancay pilota un dron ecológico a través del Parque Nacional Huascarán a lo largo de 3 senderos naturales.
  * Para mantener la energía del dron al $100\%$, el alumno debe cambiar de carril recolectando elementos **en estricto orden de flujo trófico**:
    1. ☀️ **Energía Solar / Agua**
    2. 🌿 **Productor** (Pasto Ichu / Quinua)
    3. 🐹 **Consumidor Primario / Herbívoro** (Cuy silvestre / Vicuña)
    4. 🦊 **Consumidor Secundario / Depredador** (Zorro Andino / Cóndor)
    5. 🍄 **Descomponedor** (Hongos y bacterias del suelo)
  * Si el alumno intenta consumir un depredador antes que un herbívoro, el dron no choca ni muere: el ecosistema muestra visualmente un colapso temporal por inanición y el flujo se reinicia en el siguiente tramo.

#### 🛠️ 9.3 Arquitectura de Implementación Sencilla (Canvas 2D)
* **Estructura de Datos:** Tres posiciones horizontales fijas: `const lanes = [width * 0.2, width * 0.5, width * 0.8]; let currentLane = 1;`.
* **Física y Lógica:** Objetos que se desplazan verticalmente hacia el jugador (`item.y += speed * dt`). Cambio de carril suave interpolando la posición $x$ del dron con *lerp* (`linear interpolation` en 1 línea).

#### 📈 9.4 Progresión de Niveles
* **Nivel 1 (Básico - Planta ➔ Cuy ➔ Zorro):** Cadena trófica lineal simple de 3 eslabones. El alumno memoriza la dirección del flujo de energía.
* **Nivel 2 (Intermedio - Redes Tróficas Ramificadas):** Múltiples opciones válidas por nivel (ej. la hierba puede ser consumida por una vicuña o por un insecto polinizador).
* **Nivel 3 (Avanzado - El Rol de los Descomponedores):** Se incorporan eventos de materia orgánica muerta donde los hongos reciclan los nutrientes hacia el suelo para reiniciar el ciclo.

#### 📡 9.5 Telemetría Oculta & Alerta Temprana
* **Métrica Capturada:** Capacidad de retención de la secuencia trófica bajo presión de velocidad y frecuencia de saltos de carril desordenados.
* **Semáforo Docente:** Identifica si el estudiante comprende el flujo unidireccional de la energía solar en las pirámides alimenticias.

---

### 10. Óptica Breakout: Rayos y Prismas — Física Óptica (Ref: Breakout / Arkanoid)

#### 🌟 10.1 Referencia Pop Culture e Inspiración
* **Juego Original:** *Breakout* (Atari, 1976) / *Arkanoid* (Taito, 1986).
* **Por qué es legendario y adictivo:** El rebote rítmico de una esfera contra una paleta móvil para destruir ladrillos en la parte superior. La satisfacción geométrica de calcular el ángulo de rebote perfecto para colar la bola en la parte superior y despejar el nivel.

#### 💡 10.2 La Analogía STEAM Intrínseca
* **Concepto Curricular:** Óptica geométrica, leyes de reflexión ($\theta_{incidencia} = \theta_{reflexion}$), refracción de la luz (Ley de Snell: $n_1 \sin\theta_1 = n_2 \sin\theta_2$) y dispersión cromática (prismas).
* **Mecánica:** En lugar de una bola física de goma, el proyectil es un **haz continuo de luz láser o fotones reflectantes**.
  * La paleta del jugador es un **espejo plano orientable**. Al moverlo y rotar su ángulo, el haz de luz rebota obedeciendo con precisión milimétrica la ley de reflexión:
    $$\theta_i = \theta_r$$
  * Los "ladrillos" son paneles solares fotosensibles que se activan únicamente cuando reciben luz con la longitud de onda y el ángulo correctos.
  * En niveles avanzados, el tablero contiene **bloques de vidrio y agua** donde el rayo sufre refracción (cambio de velocidad y desviación de ángulo según el índice $n$) y **prismas triangulares** que descomponen la luz blanca en el espectro del arcoíris.

#### 🛠️ 10.3 Arquitectura de Implementación Sencilla (Canvas 2D)
* **Estructura de Datos:** Rayos definidos por origen, dirección y longitud: `const ray = { x: 100, y: 100, dx: 1, dy: 1 };`.
* **Física y Lógica:** Cálculo de vector reflejado sobre la normal de la superficie en una sola fórmula de álgebra lineal:
  $$\vec{v}_{reflejado} = \vec{v} - 2(\vec{v} \cdot \vec{n})\vec{n}$$
* **Gráficos:** El trazado de líneas luminosas con `ctx.shadowBlur = 10; ctx.shadowColor = '#00E5FF';` crea un efecto de láser neón futurista con costo computacional cero.

#### 📈 10.4 Progresión de Niveles
* **Nivel 1 (Básico - El Espejo Plano):** Un solo rayo láser y tres paneles solares. El alumno experimenta con la igualdad entre el ángulo de entrada y el ángulo de salida.
* **Nivel 2 (Intermedio - Refracción en Medios Densos):** El rayo debe atravesar bloques de agua ($n = 1.33$) y vidrio ($n = 1.5$). El alumno observa cómo el haz se dobla hacia la normal al entrar en un medio más denso.
* **Nivel 3 (Avanzado - El Prisma de Newton):** La luz blanca incide sobre un prisma triangular y se descompone en colores (rojo, verde, azul). El alumno debe usar espejos secundarios para guiar el color correcto al sensor correspondiente.

#### 📡 10.5 Telemetría Oculta & Alerta Temprana
* **Métrica Capturada:** Precisión angular en la colocación de espejos y comprensión de la desviación por refracción.
* **Semáforo Docente:** Identifica si el alumno asimila la naturaleza ondulatoria y geométrica de la luz frente a modelos intuitivos erróneos.

---

## 🎯 RESUMEN DE PRIORIDAD PARA EL ROADMAP DE DESARROLLO

Para comenzar el desarrollo en [`public/aprender-ia/juegos.html`](file:///home/laptop/Documentos/mvp-hackaton-minedu/public/aprender-ia/juegos.html), se sugiere la siguiente tríada de impacto máximo:

1. **Prioridad 1 (Química):** **Enlace Crush** *(Fácil de programar con matriz 2D, impacto visual masivo y 0 problemas de rendimiento).*
2. **Prioridad 2 (Física):** **Flappy Rover** *(Implementable en $<100$ líneas de JavaScript puro, adictivo en el primer segundo).*
3. **Prioridad 3 (Robótica):** **Voltio Bros** *(Representa el corazón del hardware offline y conecta directamente con el currículo STEAM del MINEDU).*
