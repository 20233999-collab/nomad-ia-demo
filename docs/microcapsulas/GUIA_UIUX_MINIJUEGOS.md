# GUÍA DE UI/UX Y EXPERIENCIA DE USUARIO PARA MINIJUEGOS STEAM
## Ecosistema AprenderIA & EducarIA — Hackathon en Tecnologías Digitales 2026

**Documento Maestro de Buenas Prácticas de Diseño de Interfaz (UI) y Experiencia de Usuario (UX) para el Desarrollo de Minijuegos Educativos en Dispositivos de Gama Baja.**

---

## 1. LENGUAJE VISUAL Y PSICOLOGÍA DEL COLOR

El diseño visual de los minijuegos de **AprenderIA** debe ser limpio, accesible y funcional, evitando la saturación cromática y la sobrecarga sensorial. Se aplica la **Regla del 60-30-10** combinada con el lenguaje de formas geométricas puras.

### 1.1 Paleta de Colores Institucional y Jerarquía
*   **Fondo y Base Neutra (60% de la pantalla):**
    *   *Modo Claro:* `#F4F6F9` (Gris frío suave) / `#FFFFFF`.
    *   *Modo Oscuro/Ahorro:* `#121824` (Azul medianoche profundo).
    *   *Propósito:* Reduce la fatiga ocular durante sesiones prolongadas y minimiza el consumo de batería en pantallas LCD/OLED de tabletas escolares.
*   **Estructura, Dirección y Contenedores (30% de la pantalla):**
    *   *Azul Triángulo:* `#1E5ABA`.
    *   *Propósito:* Transmite seguridad, estructura y pensamiento analítico. Se utiliza para enmarcar áreas de trabajo, rieles de navegación, menús de herramientas y botones secundarios.
*   **Base de Memoria e Información Clave (Complementario):**
    *   *Amarillo Cuadrado:* `#EDC932`.
    *   *Propósito:* Estimula la retención de datos y la creatividad lógica. Se utiliza para tarjetas de datos, paneles de pistas opcionales e inventarios.
*   **Acento, Llamado a la Acción y Logro (10% de la pantalla):**
    *   *Rojo/Coral Círculo:* `#BA2518` (Acción interactiva / Botones principales).
    *   *Verde Éxito/Simulación:* `#10B981` (Ejecución de simulación / Validación).
    *   *Propósito:* Dirige inmediatamente la atención del estudiante hacia la acción central (ej. *"Simular"*, *"Ejecutar"*, *"Probar"*).

```
+-----------------------------------------------------------------------+
|  Fondo Neutro (60%): #F4F6F9                                          |
|  +-----------------------------------------------------------------+  |
|  | Contenedor Azul (30%): #1E5ABA                                  |  |
|  |  +-----------------------------------------------------------+  |  |
|  |  | Tarjeta Amarilla (Info): #EDC932                           |  |  |
|  |  +-----------------------------------------------------------+  |  |
|  |                                                                 |  |
|  |  [ Botón Acento Verde (10%): #10B981 - "SIMULAR" ]              |  |
|  +-----------------------------------------------------------------+  |
+-----------------------------------------------------------------------+
```

### 1.2 Psicología de las Formas Geométricas Puras (Ley de Jakob)
1.  **Círculo:** Asociado a movimiento, fluidez y elementos accionables o coleccionables (ej. fichas, válvulas, contadores de energía).
2.  **Cuadrado / Rectángulo:** Representa estabilidad y lógica estructural (ej. bloques de código, pesos, contenedores, tarjetas de datos).
3.  **Triángulo / Flechas:** Indica dirección, vector de fuerza, avance y flujo de datos.

### 1.3 Adaptación a Pantallas de Baja Gama y Aulas Rurales
*   **Contraste WCAG AAA:** Mantener una relación de contraste mínima de **4.5:1** para texto normal y **3:1** para elementos gráficos interactivos.
*   **Visibilidad bajo Luz Solar:** Probar los elementos interactivos para garantizar legibilidad en aulas rurales con alta iluminación natural o reflejo sobre la pantalla, sin obligar al estudiante a subir el brillo de la tableta al 100%.

---

## 2. BUCLE DE ESTÍMULOS E INTERACCIÓN (IN-GAME FEEDBACK LOOPS)

Los estímulos visuales y auditivos deben estar estrictamente alineados con las leyes del minijuego para mantener al estudiante en el **Estado de Flujo (*Flow State*)**, sin generar distracciones innecesarias.

```
       +--------------------------------------------------------+
       |                  ACCIÓN DEL ESTUDIANTE                 |
       |  (Arrastrar bloque, ajustar balanza, conectar tubería) |
       +---------------------------+----------------------------+
                                   |
                                   v
       +--------------------------------------------------------+
       |               RETROALIMENTACIÓN INMEDIATA              |
       |  - Visual: Cambio de color de vectores (< 50 ms)       |
       |  - Auditiva: Micro-SFX sintético (< 10 KB)             |
       |  - Háptica: Vibración sutil (30 ms)                    |
       +---------------------------+----------------------------+
                                   |
                                   v
       +--------------------------------------------------------+
       |               AJUSTE DEL MODELO MENTAL                 |
       |  (El usuario comprende por qué funcionó o falló)        |
       +--------------------------------------------------------+
```

### 2.1 Tríada de Retroalimentación Multisensorial
1.  **Respuesta Visual Instantánea (< 50 ms):**
    *   Cualquier objeto tocado o arrastrado debe reaccionar inmediatamente con un leve escalado (105%), sombra o brillo de borde.
    *   Las simulaciones de física/lógica deben reflejar el resultado en tiempo real (ej. si una tubería no encaja, el agua se desborda inmediatamente).
2.  **Respuesta Auditiva Ligera (Audio Sintético o Web Audio API):**
    *   Utilizar tonos sintetizados dinámicamente mediante el API del navegador para no cargar archivos de audio pesados MP3/WAV.
    *   *Tono agudo ascendente:* Colocación correcta o acierto.
    *   *Tono grave suave (no estruendoso):* Colisión o desbordamiento (sin sonar como "alarma de error").
3.  **Respuesta Háptica (Vibración Corta):**
    *   En dispositivos compatibles, invocar `navigator.vibrate(30)` al encajar piezas o completar un ciclo.

### 2.2 Evitación de la Disonancia Ludonarrativa y "Brócoli Bañado en Chocolate"
*   **Prohibidos los Pop-ups de Trivia:** Nunca interrumpir la acción del juego con cajas de texto flotantes que hagan preguntas abstractas de opción múltiple.
*   **El Estímulo ES el Concepto:** Si el estudiante comete un error en física de estructuras, el estímulo visual no debe ser un mensaje *"Incorrecto"*, sino la animación física de las vigas doblándose y cambiando de color verde a rojo en el punto exacto de tensión estática.

---

## 3. SISTEMA DE RECOMPENSAS SIGNIFICATIVAS Y MOTIVACIÓN

Para evitar el **Efecto de Sobrejustificación (*Overjustification Effect*)** —donde las recompensas extrínsecas excesivas matan el interés genuino por aprender—, el sistema de recompensas debe basarse en la **Teoría de la Autodeterminación (SDT)**.

### 3.1 Pilares de Recompensa SDT

| Pilar SDT | Tipo de Recompensa en el Minijuego | Ejemplo Práctico |
| :--- | :--- | :--- |
| **Autonomía** | Libertad de rutas de solución | Permitir soluciones ineficientes pero funcionales. Otorgar estrellas extra solo si el estudiante decide voluntariamente *optimizar* su código/diseño. |
| **Competencia** | Desbloqueo de herramientas conceptuales | Recompensar al estudiante no con "monedas", sino con acceso a nuevas herramientas lógicas (ej. desbloquear el bloque "Bucle For" o el sensor "Masa"). |
| **Relación / Reconocimiento** | Insignias de dominio compartibles | Galardones que reconocen estilos de pensamiento (ej. *"Insignia de Arquitecto Resiliente"* por probar 5 hipótesis complejas). |

### 3.2 Ritmo de Entrega de Recompensas (Schedules of Reinforcement)
*   **Incentivos Fijos (Predecibles):** Otorgar una insignia al completar una unidad o módulo temático.
*   **Incentivos Variables / Sorpresa:** Desbloquear "meta-niveles" o secretos visuales cuando el estudiante experimenta con rutas no convencionales (*transgressive play*). Las recompensas inesperadas generan mayor liberación de dopamina y sostienen el compromiso a largo plazo.

---

## 4. SISTEMA DE PROGRESO, ANDAMIAJE Y PACING

La progresión dentro de los minijuegos debe estar diseñada para evitar la fatiga de la memoria de trabajo y mantener una curva de aprendizaje fluida.

```
DIFICULTAD
  ^
  |        [Zona de Ansiedad]
  |       /  (Demasiado difícil -> Se activa DDA para dar pistas)
  |      /
  |     /   ZONA DE FLUJO (FLOW)
  |    /   ====================> [Nivel 1: Concreto] -> [Nivel 2: Variables] -> [Nivel 3: Simbólico]
  |   /
  |  /  [Zona de Aburrimiento]
  | /   (Demasiado fácil -> Se acelera la progresión)
  +-----------------------------------------------------------> TIEMPO / HABILIDAD
```

### 4.1 Micro-Retos y Gestión del Tiempo
*   **Duración de Niveles:** Cada nivel o micro-puzle debe completarse en ventanas de **3 a 8 minutos**.
*   **Gestión de Fatiga Cognitiva:** Tras 30-40 minutos de interacción continua en la plataforma, el sistema debe sugerir pausas breves mediante animaciones relajantes o cambio de actividad.

### 4.2 Progresión en 3 Fases: De lo Concreto a lo Simbólico
1.  **Fase 1 (Intuición Concreta / Manipulación Espacial):**
    *   Interactuar únicamente con objetos físicos (balanzas, agua, bloques de peso, engranajes). Sin números ni ecuaciones en pantalla.
2.  **Fase 2 (Aislamiento de Variables e Identificación de Reglas):**
    *   Introducción de restricciones de espacio, límites de piezas y balance de pesos.
3.  **Fase 3 (Representación Simbólica Formal):**
    *   Transición paulatina donde los objetos físicos revelan superpuesta la notación matemática o algorítmica ($x, y$, ecuaciones, funciones).

### 4.3 Psicología del "Failing Forward" (Normalización del Error)
*   **Reinicio Instantáneo ($\Delta t \to 0$):** Inclusión de un botón de deshacer fácil (`Ctrl+Z` o ícono de rebobinar) que tome menos de 100 ms.
*   **Cero Pérdida de Progreso:** La falla en una hipótesis no resta puntos ni quita "vidas". Se analiza la prueba y se permite reintentar inmediatamente.

---

## 5. ACCESIBILIDAD, RESPONSIVE LAYOUT Y PANTALLAS DE BAJA GAMA

Dado que los minijuegos se ejecutarán en tabletas entregadas por el Estado y teléfonos móviles heterogéneos, el diseño de la interfaz debe seguir estrictos estándares táctiles y de rendimiento.

### 5.1 Zonas de Toque Táctil (Touch Targets)
*   **Tamaño Mínimo:** Todos los elementos interactivos (botones, bloques arrastrables) deben tener un tamaño mínimo de **$48 \times 48\text{ px}$** ($9 \times 9\text{ mm}$ físicos).
*   **Separación:** Mantener un margen mínimo de **$8\text{ px}$** entre elementos accionables para evitar clics accidentales en pantallas táctiles de baja precisión.

```
       +-----------------------+       +-----------------------+
       |   Botón Accionable    |       |   Botón Accionable    |
       |     48px x 48px       | <---> |     48px x 48px       |
       +-----------------------+  8px  +-----------------------+
                                Margen
```

### 5.2 Interfaz Libre de Sobrecarga (*Clutter-Free UI*)
*   **Máximo 3 Elementos de Estado Visibles:** Durante el juego activo, solo deben estar visibles:
    1.  El área de trabajo central (90% del espacio).
    2.  Un botón discreto de "Pista / Ayuda".
    3.  Un indicador de progreso o botón de "Simular".
*   Prescindir de contadores de tiempo regresivo, marquesinas animadas o puntuaciones gigantes en pantalla mientras se resuelve un problema.

### 5.3 Inclusión para Educación Básica Especial (EBE / NEE)
*   **Pictogramas Universales:** Toda herramienta gráfica debe contar con un ícono claro e intuitivo que no dependa exclusivamente de la lectura de texto.
*   **Ajuste de Velocidad de Simulación:** Permitir pausar o ralentizar la velocidad de animación de la simulación física para estudiantes que requieran mayor tiempo de procesamiento visual o motor.
*   **Soporte de Lectura de Texto:** Permitir que los textos explicativos opcionales puedan ser escuchados mediante síntesis de voz local.

---

## 6. CHECKLIST DE CONTROL DE CALIDAD DE UI/UX PARA DESARROLLADORES

Antes de publicar cualquier minijuego STEAM en el entorno de **AprenderIA**, el equipo de desarrollo debe verificar los siguientes puntos:

- [ ] **WCAG Contraste:** ¿El texto y los botones tienen contraste suficiente bajo luz solar?
- [ ] **Performance de Renderizado:** ¿El minijuego corre a $60\text{ fps}$ sostenidos en un navegador móvil sin sobrecalentar el dispositivo?
- [ ] **Touch Target:** ¿Todos los botones miden al menos $48 \times 48\text{ px}$?
- [ ] **Velocidad de Reinicio:** ¿El botón de deshacer / reintentar tarda menos de $100\text{ ms}$ en limpiar el escenario?
- [ ] **Disonancia Ludonarrativa:** ¿El minijuego carece de pop-ups de preguntas académicas desvinculadas de la simulación?
- [ ] **Telemetría Oculta:** ¿Se envían correctamente los eventos de latencia cognitiva, rage clicks y árbol lógico en formato JSON al finalizar la partida?

---

*Documento aprobado como guía técnica oficial para el desarrollo de minijuegos del Ecosistema AprenderIA & EducarIA.*
