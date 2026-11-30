# ⚡ GUÍA DE INSPIRACIÓN: 10 MICROJUEGOS STEAM ESTILO "DUMB WAYS TO DIE"
## Micro-Retos Frenéticos (2 a 4 Segundos), Mecánicas de Un Solo Toque y Aceleración por Velocidad

> **Proyecto:** Ecosistema EdTech NOMAD-IA (AprenderIA & EducarIA)  
> **Inspiración Principal:** *Dumb Ways to Die* (Metro Trains Melbourne, 2012) & *WarioWare, Inc.* (Nintendo, 2003)  
> **Mecánica Central:** Micro-juegos ultra-rápidos de **2.0 a 3.5 segundos** con un único verbo imperativo en pantalla.  
> **Motor de Progresión:** La dificultad **NO** radica en reglas complejas, sino en la **aceleración del ritmo (BPM)**:  
> *Ronda 1 (100 BPM / 3.5s) ➔ Ronda 2 (125 BPM / 2.8s) ➔ Ronda 3 (150 BPM / 2.0s) ➔ ¡Modo Caos (175 BPM / 1.5s)!*

---

## 🎭 EL ADN DE "DUMB WAYS TO DIE" APLICADO A STEAM

1. **Un Solo Verbo Imperativo (0.4s de lectura):** En la parte superior aparece una orden gigante en tipografía cómica de alto contraste: *"¡TAPA!"*, *"¡CORTA!"*, *"¡EQUILIBRA!"*, *"¡SUELTA!"*.
2. **Un Solo Gesto Táctil (Single-Touch Simplicity):**
   * *Tap único* (presionar 1 elemento correcto entre 2 o 3 opciones).
   * *Swipe unidireccional* (deslizar en línea recta corta).
   * *Hold & Release* (mantener presionado y soltar en la zona verde).
   * *Masher rápido* (tocar 4 veces repetidas a toda velocidad).
3. **Fracaso Cómico Slapstick (Cero Frustración Punitiva):** Si el tiempo se acaba o el alumno se equivoca, el personaje sufre un accidente cómico caricaturesco (humo en la cara, peinado afro por electricidad estática, espuma de laboratorio verde cubriendo la pantalla). El error da risa e invita inmediatamente a intentarlo de nuevo en menos de **$50\text{ ms}$**.
4. **Métricas de Telemetría Pura:** Mide en milisegundos exactos la **Latencia de Reacción ($\Delta T_{exec}$)**, el **Control Inhibitorio (Frenar impulsos erróneos)** y los **Clics de Pánico (*Panic Clicks*)**.

---

```
+=============================================================================+
|             MATRIZ DE LOS 10 MICROJUEGOS STEAM "DUMB WAYS TO DIE"           |
+----+---------------------+------------------+---------------+---------------+
| #  | MICROJUEGO          | TEMA STEAM       | GESTO TÁCTIL  | VERBO ÓRDEN   |
+----+---------------------+------------------+---------------+---------------+
| 1  | Química Volátil     | Química / Gases  | Arrastre (1s) | ¡TAPA!        |
| 2  | Semicolón Mortífero | Código / Sintaxis| Tap Único     | ¡ENCUENTRA!   |
| 3  | Fuego en el Circuito| Electricidad     | Swipe Corte   | ¡CORTA EL (-)!|
| 4  | Gravedad Crítica    | Física / Caída   | Hold & Release| ¡SUELTA!      |
| 5  | Balanza Relámpago   | Matemáticas      | Tap Único     | ¡EQUILIBRA!   |
| 6  | Ataque Celular      | Biología / Inmune| Swipe Rápido  | ¡FAGOCITA!    |
| 7  | Espejo Láser        | Física Óptica    | Tap de Giro   | ¡DESVÍA!      |
| 8  | Presión Hidráulica  | Mecánica Fluidos | Gesto Círculo | ¡GIRA!        |
| 9  | Desafío Stroop      | Ciencias / Neuro | Tap Inhibidor | ¡COLOR ROJO!  |
| 10 | Cadena Trófica Flash| Ecología         | Drag Rápido   | ¡ALIMENTA!    |
+----+---------------------+------------------+---------------+---------------+
```

---

### 1. "¡TAPA EL MATRAZ!" — Química Volátil

* **Referencia Dumb Ways to Die:** El minijuego donde debes tapar los agujeros de un avión o una fuga de combustible antes de que explote.
* **Tema STEAM:** Estados de la materia, expansión de gases por calor y presión molecular.
* **Situación Cómica:** Un tubo de ensayo hierve descontroladamente. Una burbuja violeta con la cara asustada de Chancay se infla como un chicle gigante lista para reventar y pintar el laboratorio de morado.
* **Gesto Táctil:** Arrastrar un tapón de corcho hacia la boca del matraz en una distancia corta ($<80\text{px}$).
* **Aceleración por Velocidad:**
  * *Nivel Normal (3.5s):* La burbuja se infla lento. Hay tiempo de sobra para colocar el corcho.
  * *Nivel Rápido (2.5s):* La burbuja tiembla rápidamente y hace ruidos de silbato de tetera.
  * *Nivel Caos (1.6s):* El matraz se agita con humo morado; requiere un reflejo instantáneo de $<600\text{ms}$.
* **Si falla:** ¡POP! La pantalla se salpica de gelatina morada y Chancay aparece con lentes protectores torcidos.
* **Telemetría Oculta:** Mide la velocidad de arrastre y precisión motriz bajo presión de tiempo.

---

### 2. "¡EL SEMICOLÓN MORTÍFERO!" — Programación

* **Referencia Dumb Ways to Die:** El minijuego donde debes pulsar rápidamente la única tostadora desenchufada o quitar un tenedor de la corriente eléctrica.
* **Tema STEAM:** Pensamiento computacional, sintaxis básica, depuración visual (*debugging*) y apertura/cierre de símbolos.
* **Situación Cómica:** Un pequeño robot agricultor está a punto de regar la laptop del profesor si el código tiene un error de sintaxis que bloquee su sensor.
* **Gesto Táctil:** Tocar con un solo tap la única línea de código que tiene un error evidente.
* **El Reto Visual en Pantalla:**
  ```text
  [ Línea A ]  print("Hola")
  [ Línea B ]  let x = 10;
  [ Línea C ]  if (x > 5        <--- ¡FALTA CERRAR PARÉNTESIS! (Tocar aquí)
  ```
* **Aceleración por Velocidad:**
  * *Nivel Normal (3.5s):* Tres opciones muy cortas y legibles con fuentes gigantes.
  * *Nivel Rápido (2.4s):* Las opciones cambian a un operador matemático no cerrado (`y = 5 +`).
  * *Nivel Caos (1.7s):* Detección visual en milisegundos entre llaves `{}` vs corchetes `[]`.
* **Si falla:** El robot suelta un chorro de agua que moja la pantalla con efecto de limpiaparabrisas.
* **Telemetría Oculta:** Velocidad de escaneo visual y discriminación de patrones sintácticos.

---

### 3. "¡CORTA EL NEGATIVO (-)!" — Electricidad & Polaridad

* **Referencia Dumb Ways to Die:** Desconectar los cables de la bomba o el minijuego de evitar electrocutarse con los cables del tren.
* **Tema STEAM:** Polaridad eléctrica (Ánodo $+$ / Cátodo $-$), corriente continua y prevención de cortocircuitos.
* **Situación Cómica:** Una batería de litio gigante está chisporroteando. Chancay tiene unas tijeras aislantes y sus pelos están erizados por la electricidad estática.
* **Gesto Táctil:** Un deslizamiento horizontal (*Swipe*) que corta uno de los dos cables en pantalla.
* **La Trampa de Velocidad:**
  * En la pantalla hay dos cables: uno **Rojo (+)** y uno **Azul (-)**.
  * La orden grita: *"¡CORTA EL POLO NEGATIVO (-)!"*. El estudiante debe deslizar sobre el cable azul.
  * En rondas veloces, los cables intercambian de lugar o la orden pide cortar el polo positivo para evitar que el alumno automatice el lado sin leer.
* **Aceleración por Velocidad:**
  * *Nivel Normal (3.0s):* Cables estáticos y etiquetas grandes visibles.
  * *Nivel Rápido (2.2s):* Los cables vibran con chispas de colores.
  * *Nivel Caos (1.5s):* Inversión de consigna en menos de 1 segundo ("¡CORTA EL POSITIVO!").
* **Si falla:** Chancay recibe una pequeña descarga cómica estilo caricatura donde se le ven los huesitos fosforescentes por 1 segundo.
* **Telemetría Oculta:** Control inhibitorio (evitar cortar impulsivamente el primer cable que ve).

---

### 4. "¡SUELTA EN LO VERDE!" — Física de Caída Libre

* **Referencia Dumb Ways to Die:** El minijuego de correr y frenar exactamente antes del borde del andén del metro o mantener el avión nivelado.
* **Tema STEAM:** Aceleración por gravedad, inercia, frenado retropropulsor y cantidad de movimiento.
* **Situación Cómica:** La cápsula lunar de Chancay cae en picada hacia la superficie rocosa.
* **Gesto Táctil:** **Hold & Release**. Mantienes presionado el botón propulsor y debes soltarlo exactamente cuando la aguja indicadora de altitud cruce la franja verde de aterrizaje suave.
* **Mecánica:**
  * Un indicador vertical muestra una aguja que desciende a toda velocidad.
  * Zona roja arriba (muy alto) ➔ **Zona verde en el medio (Aterrizaje seguro)** ➔ Zona roja abajo (estrellarse).
  * ¡Sueltas en la zona verde y la cápsula aterriza con un suave resorte amortiguador!
* **Aceleración por Velocidad:**
  * *Nivel Normal (3.5s):* Franja verde amplia (40% de la barra) y descenso moderado.
  * *Nivel Rápido (2.5s):* Franja verde reducida al 25% y caída con aceleración $g$.
  * *Nivel Caos (1.8s):* Caída brutal con zona verde estrecha (15%), requiriendo precisión neuromuscular quirúrgica.
* **Si falla:** La cápsula se estampa cómicamente contra el suelo lunar dejando solo las patitas del tren de aterrizaje temblando.
* **Telemetría Oculta:** Coordinación visual-motora y calibración de tiempo de desaceleración.

---

### 5. "¡EQUILIBRA A 10!" — Matemáticas Relámpago

* **Referencia Dumb Ways to Die:** Equilibrar al personaje que camina sobre la cuerda floja o esquivar las pirañas tocando el flotador correcto.
* **Tema STEAM:** Sentido numérico, complementos a la decena, cálculo mental rápido y ecuaciones básicas implícitas ($x + a = 10$).
* **Situación Cómica:** Un puente colgante incaico se balancea peligrosamente. A la izquierda hay un cofre pesado con el número `7`. Si el lado derecho no se equilibra de inmediato, un burrito resbala hacia el río.
* **Gesto Táctil:** Tap único sobre 1 de las 3 pesas que caen del cielo:
  ```text
  Lado Izquierdo: [ 7 ]  |  Lado Derecho: [ ? ]
  Opciones:   ( 2 )   ( 3 )   ( 5 )
  ```
  *El alumno debe tocar instantáneamente la pesa ( 3 ) para que $7 + 3 = 10$.*
* **Aceleración por Velocidad:**
  * *Nivel Normal (3.2s):* Números pequeños (ej. equilibrar a 5 o a 10).
  * *Nivel Rápido (2.2s):* Números con decenas (ej. base 20: $14 + ? = 20$).
  * *Nivel Caos (1.5s):* Números complementarios a 100 ($60 + ? = 100$) con decisiones en $<800\text{ms}$.
* **Si falla:** El puente se inclina y el burrito cae en un inflable gigante que hace *"boing"*.
* **Telemetría Oculta:** Velocidad de procesamiento aritmético sin usar dedos ni lápiz.

---

### 6. "¡FAGOCITA LA BACTERIA!" — Inmunología & Biología

* **Referencia Dumb Ways to Die:** Aplastar avispas con un matamoscas o limpiar vómito de la pantalla antes de que pasen los segundos.
* **Tema STEAM:** Sistema inmunológico, glóbulos blancos (fagocitos), bacterias patógenas vs células sanas.
* **Situación Cómica:** Una bacteria verde con ojos saltones y dientes chuecos se burla en el torrente sanguíneo lista para infectar una célula.
* **Gesto Táctil:** Deslizar rápidamente un glóbulo blanco gigante (con aspecto de nube gelatinosa sonriente) encima de la bacteria para tragarla de un solo bocado.
* **Aceleración por Velocidad:**
  * *Nivel Normal (3.0s):* La bacteria está quieta o flota lentamente.
  * *Nivel Rápido (2.2s):* La bacteria zigzaguea por la pantalla esquivando el dedo.
  * *Nivel Caos (1.5s):* Hay un glóbulo rojo sano y una bacteria. Tocar el glóbulo rojo es un fallo; debes engullir únicamente a la bacteria veloz.
* **Si falla:** La bacteria le hace cosquillas al microscopio y la pantalla se llena de estornudos virtuales.
* **Telemetría Oculta:** Precisión de persecución táctil (*target tracking*) y discriminación de objetivos móviles.

---

### 7. "¡DESVÍA EL LÁSER!" — Física Óptica

* **Referencia Dumb Ways to Die:** Mover el espejo para no quemarse con el sol o esquivar los rayos de la tostadora.
* **Tema STEAM:** Óptica geométrica, ángulo de reflexión ($\theta_i = \theta_r$) y espejos planos.
* **Situación Cómica:** Un rayo láser rojo de calibración se dispara desde la izquierda directo hacia el laboratorio escolar.
* **Gesto Táctil:** Tocar la pantalla una sola vez para rotar un espejo plano $45^\circ$ y desviar el rayo hacia un sensor absorbente superior.
* **Mecánica:**
  * El láser viaja horizontalmente.
  * En el centro hay un espejo vertical.
  * ¡Un solo tap! El espejo gira a $45^\circ$ y el rayo se refleja en ángulo recto ($90^\circ$) hacia arriba activando la alarma verde de seguridad.
* **Aceleración por Velocidad:**
  * *Nivel Normal (3.0s):* El pulso de luz viaja visiblemente lento.
  * *Nivel Rápido (2.0s):* El haz de luz sale disparado casi al instante de iniciar el microjuego.
  * *Nivel Caos (1.4s):* El espejo tiene dos caras; debes tocar en el cuadrante correcto para orientar la normal del espejo.
* **Si falla:** El láser le chamusca cómicamente la punta del sombrero a Chancay, que queda humeando con cara de sorpresa.
* **Telemetría Oculta:** Tiempo de reacción simple ante estímulo visual lineal.

---

### 8. "¡CIERRA LA VÁLVULA!" — Mecánica de Fluidos & Torque

* **Referencia Dumb Ways to Die:** El minijuego clásico de limpiar sangre, tapar agujeros de oso o girar la manija para escapar.
* **Tema STEAM:** Presión hidrostática, caudal, torque y sentido horario/antihorario de roscas mecánicas.
* **Situación Cómica:** La tubería del sistema de riego por goteo del biohuerto escolar tiene una fuga a chorros.
* **Gesto Táctil:** **Gesto Circular Rápido**. Hacer girar la perilla de la válvula con el dedo en sentido horario (2 vueltas circulares rápidas sobre la pantalla en menos de 2.5s).
* **Aceleración por Velocidad:**
  * *Nivel Normal (3.5s):* Requiere 1 vuelta y media suave.
  * *Nivel Rápido (2.5s):* Requiere 2 vueltas rápidas mientras el agua emite sonido de spray a presión.
  * *Nivel Caos (1.7s):* Requiere 3 giros ultra-veloces mientras la tubería tiembla en la pantalla.
* **Si falla:** ¡SPLASH! La válvula sale volando y una columna de agua limpia la pantalla con burbujas.
* **Telemetría Oculta:** Destreza de gesto continuo motor y control rotacional.

---

### 9. "¡COLOR DE LA TINTA!" — Test Stroop Neurocognitivo

* **Referencia Dumb Ways to Die:** Los minijuegos de atención donde te confunden con instrucciones contradictorias o colores engañosos.
* **Tema STEAM:** Neurociencia, atención selectiva, inhibición de respuestas automatizadas (Efecto Stroop) y química de indicadores de pH.
* **Situación Cómica:** Dos matraces de laboratorio tienen indicadores de pH de colores reactivos.
* **Gesto Táctil:** Tap único sobre el matraz correcto.
* **La Trampa Cerebral:**
  * En el centro de la pantalla está escrita la palabra: **`AZUL`**, pero el texto está pintado de color **ROJO**.
  * La consigna arriba ordena: *"¡TOCA EL COLOR DE LA TINTA!"*.
  * El cerebro del estudiante tiende automáticamente a leer la palabra ("Azul"), pero debe forzarse a inhibir la lectura y tocar el tubo que contiene líquido **ROJO**.
* **Aceleración por Velocidad:**
  * *Nivel Normal (3.0s):* Tiempo suficiente para que la corteza prefrontal procese la discordancia.
  * *Nivel Rápido (2.0s):* Las palabras y colores cambian instantáneamente al aparecer.
  * *Nivel Caos (1.4s):* Máxima presión de tiempo; los errores aquí miden con pureza el control de impulsos del alumno.
* **Si falla:** Los dos líquidos se mezclan y crean una nube verde con olor a azufre cómico.
* **Telemetría Oculta:** Mide la latencia de interferencia cognitiva de Stroop (diferencia de tiempo entre estímulos congruentes e incongruentes).

---

### 10. "¡QUIÉN SE COME A QUIÉN!" — Cadena Trófica Relámpago

* **Referencia Dumb Ways to Die:** Darle de comer al oso o alimentar a la piraña antes de que te muerda la mano.
* **Tema STEAM:** Ecología, redes tróficas, depredador vs presa y herbívoros vs carnívoros.
* **Situación Cómica:** Un zorro andino hambriento tiene la boca abierta de par en par con la barriga sonando como un tambor.
* **Gesto Táctil:** Arrastre ultra-rápido de un solo objeto hacia la boca del animal.
* **Opciones en Pantalla:**
  * Aparecen flotando 3 opciones: `[ Piedra ]`, `[ Ramillete de Flores ]`, `[ Ratón Campestre ]`.
  * La orden grita: *"¡ALIMENTA AL CARNÍVORO!"*.
  * El estudiante debe arrastrar rápidamente el ratón campestre a la boca del zorro en $<2$ segundos.
* **Aceleración por Velocidad:**
  * *Nivel Normal (3.0s):* Tres opciones con siluetas muy contrastadas.
  * *Nivel Rápido (2.2s):* El animal cambia a un cuy (herbívoro) y la orden pide *"¡ALIMENTA AL HERBÍVORO!"* (debe arrastrar el pasto Ichu).
  * *Nivel Caos (1.5s):* Múltiples animales en secuencia que exigen reconocimiento ecológico instantáneo.
* **Si falla:** El zorro se cansa de esperar, bosteza cómicamente y se pone a dormir una siesta.
* **Telemetría Oculta:** Asociación semántica inmediata en taxonomía y alimentación ecológica.

---

## 🚀 ARQUITECTURA TÉCNICA DEL MOTOR "DUMB WAYS TO DIE" (VANILLA JS)

Para que estos 10 microjuegos se ejecuten de forma ultra-ligera en cualquier tableta sin lag, la arquitectura en JavaScript requiere un solo **Bucle de Micro-Juegos (Microgame Loop)**:

```javascript
// Bucle Central de Micro-Retos Frenéticos (Canvas 2D)
class MicrogameEngine {
  constructor() {
    this.bpm = 100;           // Comienza a 100 BPM
    this.timeLimitMs = 3500;   // 3.5 segundos por reto
    this.streak = 0;          // Aciertos consecutivos
    this.currentGame = null;
  }

  nextRound() {
    // 1. Cada 3 aciertos, acelera la velocidad (aumenta BPM)
    if (this.streak > 0 && this.streak % 3 === 0) {
      this.bpm = Math.min(180, this.bpm + 20);
      this.timeLimitMs = Math.max(1400, this.timeLimitMs - 500);
      this.playSpeedUpFanfare(); // Audio Web Audio API
    }

    // 2. Elige aleatoriamente 1 de los 10 microjuegos
    this.currentGame = this.getRandomMicrogame();
    this.currentGame.init();

    // 3. Muestra verbo imperativo durante 400ms y arranca la barra de tiempo
    this.showImperativeVerb(this.currentGame.verb);
    this.startCountdownTimer(this.timeLimitMs);
  }

  onResolve(isSuccess, latencyMs) {
    // Envío silencioso de telemetría a EducarIA
    telemetryReporter.send({
      game: this.currentGame.id,
      success: isSuccess,
      latencyMs: latencyMs,
      bpm: this.bpm,
      streak: this.streak
    });

    if (isSuccess) {
      this.streak++;
      this.playSlapstickSuccess();
    } else {
      this.streak = 0;
      this.playSlapstickFailAnimation();
    }

    // Reinicio instantáneo en 800ms hacia el siguiente microjuego
    setTimeout(() => this.nextRound(), 800);
  }
}
```

---

## 📊 COMPARATIVA: MODELO ESTÁNDAR VS MODELO "DUMB WAYS TO DIE"

| Dimensión | Minijuegos Estándar (Candy Crush, etc.) | Microjuegos Estilo "Dumb Ways to Die" |
| :--- | :--- | :--- |
| **Duración por Reto** | 3 a 8 minutos por nivel. | **2.0 a 3.5 segundos** por micro-reto. |
| **Fuente de Dificultad** | Razonamiento lógico y combinatoria. | **Velocidad de procesamiento, inhibición y reflejos.** |
| **Gesto del Alumno** | Múltiples clics y planificación meditada. | **1 solo toque, 1 swipe o 1 hold inmediato.** |
| **Tono Emocional** | Tranquilo, exploratorio, reflexivo. | **Frenético, divertido, cómico y electrizante.** |
| **Telemetría Primaria** | Árbol de decisiones y rutas descartadas. | **Latencia neuromuscular pura ($\Delta T_{exec}$ en ms) y control de impulsos.** |
