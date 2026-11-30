# 🧪 PRODUCT REQUIREMENTS DOCUMENT (PRD)
## Minijuego STEAM: "Enlace Crush — El Laboratorio Molecular de Chancay"
### Gamificación Intrínseca por Grupos Químicos de la Tabla Periódica

> **Código de Módulo:** `NOMAD-STEAM-CHEM-01`  
> **Versión del Documento:** `1.0.0`  
> **Target Audiencia:** Estudiantes de 10 a 14 años (5to/6to Primaria y 1ro/2do Secundaria EBR - Ciclos V y VI)  
> **Stack Técnico:** HTML5 Canvas 2D nativo / Vanilla JavaScript (ES6+)  
> **Modo de Operación:** 100% Offline (Servidor Local NOMAD / Tabletas de 1GB-2GB RAM)  
> **Mecánica Base:** Match-3 Molecular con Físicas de Valencia y Polaridad Electroquímica  

---

## 1. INTRODUCCIÓN Y VISIÓN DEL PRODUCTO

### 1.1 El Problema Pedagógico
En la educación secundaria y primaria del Perú, la **química inorgánica y la tabla periódica** se enseñan tradicionalmente mediante memorización pasiva: listas de símbolos, memorización mecánica de números de valencia y configuración electrónica abstracta. Esto genera dos barreras críticas:
1. **Ansiedad y Abstracción Vacía:** El estudiante no visualiza *por qué* dos elementos se atraen o se repelen.
2. **"Gamificación Superficial":** Los videojuegos educativos convencionales suelen ser trivias donde responder una pregunta teórica permite reventar un caramelo genérico ("brócoli con chocolate").

### 1.2 La Solución: Enlace Crush
**Enlace Crush** transforma la tabla periódica en un rompecabezas táctil y cinético de **Match-3 Molecular**:
* Las fichas del tablero **SON ÁTOMOS REALES** con electrones de valencia tangibles en sus bordes.
* Para limpiar fichas, el alumno no junta tres colores iguales al azar: **debe satisfacer enlaces químicos reales (covalentes e iónicos)** uniendo átomos que completen la **Regla del Octeto** o la estabilidad molecular.
* El avance del juego está estructurado rigurosamente por **Grupos Químicos de la Tabla Periódica**: desde los no metales biogénicos ($H, O, C, N$) hasta los metales alcalinos ($Li, Na, K$), halógenos ($F, Cl$), alcalinotérreos ($Mg, Ca$) y gases nobles ($He, Ne, Ar$).

---

## 2. MARCO CURRICULAR (MINEDU CNEB)

* **Competencia:** *Explica el mundo físico basándose en conocimientos sobre los seres vivos, materia y energía, biodiversidad, Tierra y universo.*
* **Capacidad Clave:** Comprende y usa conocimientos sobre la estructura atómica, los modelos de enlace y la formación de compuestos químicos cotidianos.
* **Estándar de Aprendizaje Evaluado:** Justifica que la formación de compuestos depende de la configuración electrónica de valencia y de la atracción electrostática o compartición de electrones entre átomos.

---

## 3. DISEÑO PEDAGÓGICO POR GRUPOS QUÍMICOS

Cada grupo químico de la tabla periódica introduce una regla mecánica intuitiva dentro del tablero:

```
+=============================================================================+
|             TAXONOMÍA DE FICHAS ATÓMICAS EN "ENLACE CRUSH"                  |
+----------------------+-----------+-------+------------+---------------------+
| GRUPO QUÍMICO        | SÍMBOLOS  | COLOR | VALENCIA   | COMPORTAMIENTO LÚDICO|
+----------------------+-----------+-------+------------+---------------------+
| No Metales (Gas)     | H, O, N   | 🔵🔴🟣 | 1, 2, 3    | Enlace Covalente    |
| No Metales (Carbono) | C         | ⚫    | 4 enlaces  | Enlaces Múltiples/T |
| Metales Alcalinos    | Li, Na, K | 🟣    | +1 Catión  | Atracción Iónica +  |
| Halógenos            | F, Cl, Br | 🟢    | -1 Anión   | Atracción Iónica -  |
| Alcalinotérreos      | Mg, Ca    | 🟡    | +2 Divalente| Puentes Dobles     |
| Gases Nobles         | He, Ne, Ar| ⚪✨  | 0 (Octeto) | Comodines / Plasma  |
+----------------------+-----------+-------+------------+---------------------+
```

### 3.1 Grupo I: No Metales Biogénicos ($H, O, N, C$) — El Reino Covalente
* **Propiedad Química:** Compartición de pares de electrones.
* **Mecánica en el Tablero:**
  * **Hidrógeno ($H$):** Ficha azul celeste con **1 conector magnético**.
  * **Oxígeno ($O$):** Ficha roja carmesí con **2 conectores magnéticos** en ángulo de $104.5^\circ$.
  * **Nitrógeno ($N$):** Ficha azul profunda con **3 conectores**.
  * **Carbono ($C$):** Ficha grafito oscura con **4 conectores en cruz**.
* **Condición de Éxito:** Al deslizar un Oxígeno entre dos Hidrógenos, los tres se fusionan formando una molécula de **Agua ($H_2O$)**, se ilumina el enlace covalente, la molécula se eleva como vapor y libera espacio en el tablero.

### 3.2 Grupo II: Metales Alcalinos (Grupo 1) & Halógenos (Grupo 17) — La Fuerza Iónica
* **Propiedad Química:** Transferencia completa de electrones y atracción electrostática por diferencia de cargas ($+1 / -1$).
* **Mecánica en el Tablero:**
  * **Metales Alcalinos ($Na^+, K^+, Li^+$):** Tienen un conector positivo saliente ($+$) brillante.
  * **Halógenos ($Cl^-, F^-, Br^-$):** Tienen una ranura negativa receptora ($-$) cóncava.
  * **Atracción Magnética Inmediata:** Si un átomo de Sodio ($Na^+$) queda a 1 casilla de distancia de un Cloro ($Cl^-$), ambos átomos **se atraen físicamente por magnetismo simulado** en el Canvas, cerrando una red cristalina de **Sal de Mesa ($NaCl$)**.
  * **Repulsión:** Intentar juntar dos cationes alcalinos ($Na^+ + Na^+$) genera una vibración de rechazo con chispas de estática y un sonido grave de repulsión electrostática.

### 3.3 Grupo III: Metales Alcalinotérreos (Grupo 2: $Mg^{2+}, Ca^{2+}$) — Enlaces Divalentes
* **Propiedad Química:** Ceden 2 electrones de valencia a dos aniones monovalentes.
* **Mecánica en el Tablero:**
  * Un átomo de Calcio ($Ca^{2+}$) posee **2 polos positivos**.
  * Requiere enlazarse simultáneamente con **dos átomos de Cloro ($Cl^-$)** o **un átomo de Oxígeno ($O^{2-}$)** para neutralizar la carga:
    $$Ca^{2+} + 2Cl^- \implies CaCl_2 \quad (\text{Cloruro de Calcio - Cristales de Hielo})$$
    $$Ca^{2+} + O^{2-} \implies CaO \quad (\text{Cal Viva})$$

### 3.4 Grupo IV: Gases Nobles (Grupo 18: $He, Ne, Ar$) — Los Catalizadores de Plasma
* **Propiedad Química:** Tienen su última capa completa (regla del octeto satisfecha); no reaccionan químicamente.
* **Mecánica en el Tablero:**
  * Las fichas de Helio, Neón y Argón no tienen conectores ni enlaces libres. Son esferas luminosas translúcidas que funcionan como **obstáculos inertes o comodines especiales**:
  * **Alinear 3 Gases Nobles iguales:** Desata una **Descarga de Plasma Neón** que ioniza y limpia automáticamente toda la fila o columna donde se encuentren, liberando reactivos atascados.

---

## 4. CORE GAMEPLAY LOOP (EL BUCLE DE JUEGO)

```
        +--------------------------------------------------------+
        |                 1. ANÁLISIS DE LA CUADRÍCULA           |
        |       Identificar valencias libres y cargas opuestas    |
        +---------------------------+----------------------------+
                                    |
                                    v
        +--------------------------------------------------------+
        |            2. GESTO DE DESPLAZAMIENTO (SWIPE)          |
        |         Deslizar átomo hacia un vecino adyacente       |
        +---------------------------+----------------------------+
                                    |
                    +---------------+---------------+
                    |                               |
       ¿Combinación Químicamente Válida?            |
                    |                               |
                   SÍ                               NO
                    v                               v
  +-----------------------------------+  +------------------------------------+
  |      3A. FORMACIÓN MOLECULAR       |  |       3B. RECHAZO ELÁSTICO         |
  | - Fusión magnética (<80ms)        |  | - Vibración electrostática (<50ms) |
  | - Destello luminoso de síntesis   |  | - Rebote a casilla original        |
  | - Despeje de fichas + Cascada     |  | - Cero penalización (Failing Fwd)  |
  | - Nombre de molécula en pantalla  |  | - Pista sutil del Tutor Chancay    |
  +-----------------------------------+  +------------------------------------+
                    |                               |
                    +---------------+---------------+
                                    |
                                    v
        +--------------------------------------------------------+
        |            4. EVALUACIÓN TELEMÉTRICA SILENCIOSA        |
        |      Registrar latencia, acierto y concepto en EducarIA |
        +--------------------------------------------------------+
```

### 4.1 Físicas de Conexión y Animación "Juice"
* **Atracción Magnética (<60ms):** Cuando dos fichas válidas se aproximan, sus bordes se deforman suavemente (*Squish & Stretch*) como gotas líquidas uniéndose.
* **Etiqueta Molecular Flotante:** Al formarse una molécula, sobre la explosión de partículas aparece durante 1.2 segundos una tarjeta limpia con:
  * La fórmula química: **$H_2O$**
  * El nombre común y científico: **Agua (Monóxido de Dihidrógeno)**
  * La energía liberada: **$+100\text{ Intis } ☀️$**
* **Reacciones Especiales por Combinaciones Mayores:**
  * **Línea de 4 átomos de Hidrógeno:** Crea una molécula de gas $H_2$ comprimida que explota en línea horizontal al ser tocada.
  * **Combinación en "T" de Carbono y Oxígeno:** Forma un polímero de dióxido de carbono ($CO_2$) que limpia un radio de $3 \times 3$ casillas.

---

## 5. MAPA DE MUNDOS Y PROGRESIÓN PEDAGÓGICA (CAMPAÑA)

El juego cuenta con **un Mundo 0 de Iniciación más 5 Mundos temáticos contextualizados en el Perú rural**, estructurados pedagógicamente desde la pura intuición visual y clasificación por familias hasta la síntesis molecular avanzada:

```
+-----------------------------------------------------------------------------+
| MUNDO 0: "LA CANTERA DE LOS ELEMENTOS" (INICIACIÓN & FAMILIAS QUÍMICAS)     |
| -> Enfoque: Clasificación visual por Grupos (Alcalinos, Halógenos, Gases, No Metales) |
| -> Mecánica: Match-3 de Familias (Alinear Li-Na-K, F-Cl-Br, He-Ne-Ar)       |
| -> Reto Pedagógico: Reconocer símbolos y colores de cada grupo sin enlaces aún |
+-----------------------------------------------------------------------------+
                                       |
                                       v
+-----------------------------------------------------------------------------+
| MUNDO 1: "EL MANANTIAL DE LA CORDILLERA" (NO METALES BÁSICOS: H, O)         |
| -> Enfoque: Formación de moléculas de Agua (H2O) y Gas Oxígeno (O2)         |
| -> Reto Pedagógico: Comprender que 1 Oxígeno necesita exactamente 2 Hidrógenos |
+-----------------------------------------------------------------------------+
                                       |
                                       v
+-----------------------------------------------------------------------------+
| MUNDO 2: "LAS SALINAS DE MARAS" (ALCALINOS & HALÓGENOS: Na, K, Cl, F)       |
| -> Enfoque: Enlaces Iónicos y formación de sales (NaCl, KCl, LiF)           |
| -> Reto Pedagógico: Atracción de cargas opuestas (+/-) y repulsión (+/+)    |
+-----------------------------------------------------------------------------+
                                       |
                                       v
+-----------------------------------------------------------------------------+
| MUNDO 3: "EL ALIENTO DEL VOLCÁN" (CARBONO Y ENLACES MÚLTIPLES: C, O, N)     |
| -> Enfoque: Enlaces dobles (CO2) y triples (N2)                             |
| -> Reto Pedagógico: El átomo de Carbono tetravalente (4 enlaces en cruz)   |
+-----------------------------------------------------------------------------+
                                       |
                                       v
+-----------------------------------------------------------------------------+
| MUNDO 4: "LAS CAVERNAS DE GAS NOBLE" (GASES INERTES: He, Ne, Ar)            |
| -> Enfoque: Estabilidad por octeto completo y descargas de plasma catalítico|
| -> Reto Pedagógico: Reconocer por qué los gases nobles no forman moléculas  |
+-----------------------------------------------------------------------------+
                                       |
                                       v
+-----------------------------------------------------------------------------+
| MUNDO 5: "LAS MINAS DE CALIZA ANDINA" (ALCALINOTÉRREOS: Mg, Ca, O, Cl)      |
| -> Enfoque: Enlaces divalentes complejos (CaCl2, MgO, CaCO3)                |
| -> Reto Pedagógico: Balance estequiométrico con átomos de valencia +2       |
+-----------------------------------------------------------------------------+
```

### 5.1 Detalle Didáctico de Mundo 0: "La Cantera de los Elementos" (Iniciación y Familias)
* **Objetivo de Aprendizaje:** Familiarizar al estudiante con los símbolos químicos, sus colores característicos y su pertenencia a las 4 familias químicas elementales **antes de introducir valencias o enlaces complejos**.
* **Mecánica Lúdica (Match-3 de Familias Químicas):**
  * Las fichas atómicas se presentan como gemas elementales puras (con su símbolo en el centro y su halo de color de familia).
  * **Regla de Emparejamiento:** El jugador puede formar tríos de dos maneras:
    1. *Por Elemento Idéntico:* Alinear tres átomos iguales (ej. $Na - Na - Na$ o $Cl - Cl - Cl$).
    2. *Por Familia Química Completa (Combo Familiar):* Alinear tres elementos diferentes que pertenezcan al mismo grupo:
       * 🟣 **Trío Alcalino:** $Li + Na + K$ ➔ Chancay exclama: *"¡Metales Alcalinos! Son tan blandos que se cortan con cuchillo y reaccionan violentamente con el agua."*
       * 🟢 **Trío Halógeno:** $F + Cl + Br$ ➔ Chancay exclama: *"¡Halógenos! Forman las sales de nuestros mares y de las salinas de Maras."*
       * ✨ **Trío Gas Noble:** $He + Ne + Ar$ ➔ Chancay exclama: *"¡Gases Nobles! Tienen su capa electrónica completa, por eso son estables e inertes."*
       * 🔵 **Trío No Metal:** $H + C + O$ ➔ Chancay exclama: *"¡No Metales Biogénicos! Son los bloques fundamentales de la vida y el aire."*
* **Misión de Desbloqueo hacia Mundo 1:**
  * El tablero muestra 4 frascos recolectores en la parte superior. Al completar la recolección de 3 tríos de cada familia, el laboratorio emite un destello sonoro triunfal y Chancay anuncia:
    > *"¡Excelente trabajo, Mateo! Ya reconoces a las grandes familias químicas de la Tierra. Ahora es momento de activar los conectores de valencia y hacerlos reaccionar en el Mundo 1."*
* **Beneficio Pedagógico:** Elimina la sobrecarga cognitiva en los primeros minutos de juego. El estudiante domina el control táctil y el vocabulario visual de la tabla periódica con cero frustración.

---

## 6. ESPECIFICACIONES DE UI / UX Y ADAPTABILIDAD TÁCTIL

Conforme a la [`docs/microcapsulas/GUIA_UIUX_MINIJUEGOS.md`](file:///home/laptop/Documentos/mvp-hackaton-minedu/docs/microcapsulas/GUIA_UIUX_MINIJUEGOS.md):

### 6.1 Paleta de Color (Regla 60-30-10)
* **60% Fondo:** Pizarra neutra `#0F172A` (Modo Laboratorio) que maximiza el contraste bajo luz solar rural y reduce el consumo de batería.
* **30% Estructura:** Azul Mondrian `#1E5ABA` en el marco de la cuadrícula y las barras de energía.
* **10% Acento:** 
  * Átomos reactivos con colores según el estándar internacional **CPK / IUPAC**:
    * Hidrógeno: `#38BDF8` (Azul cielo brillante)
    * Oxígeno: `#EF4444` (Rojo intenso)
    * Cloro: `#22C55E` (Verde esmeralda)
    * Sodio: `#A855F7` (Púrpura alcalino)
    * Carbono: `#334155` (Gris grafito con borde luminoso)
    * Gases Nobles: `#F59E0B` (Dorado neón resplandeciente)

### 6.2 Zonas Táctiles y Ergonomía
* **Tamaño de Casilla:** Mínimo **$52 \times 52\text{ px}$** por ficha atómica en pantalla de tableta.
* **Hitbox Generosa:** Tolerancia de arrastre de $12\text{ px}$ fuera de la celda para evitar que el dedo resbale en pantallas táctiles de baja sensibilidad.
* **Clutter-Free:** Durante la partida activa solo se muestran 3 indicadores:
  1. Contador de Intis / Puntos moleculares.
  2. La comanda o fórmula objetivo (ej. *"Sintetiza 3 $H_2O$"*).
  3. Botón de ayuda/pista discreto de Chancay.

---

## 7. ARQUITECTURA TÉCNICA (VANILLA JS CANVAS 2D)

### 7.1 Módulos de Código en el Cliente
El juego se implementará en un único archivo modular o script empaquetado sin dependencias externas:

```text
public/aprender-ia/juegos/enlace-crush/
├── index.html           # Shell HTML con responsive viewport
├── js/
│   ├── EnlaceCrush.js   # Motor principal, GameLoop y StateMachine
│   ├── ChemistryEngine.js # Validador estequiométrico y valencias
│   ├── GridRenderer.js  # Dibujado de átomos en Canvas 2D a 60 FPS
│   └── SoundSynthesizer.js # Web Audio API procedural (cero MP3s)
└── assets/
    └── sprites/         # Spritesheets optimizados en PNG comprimido
```

### 7.2 Validador Estequiométrico (`ChemistryEngine.js`)
Lógica pura de validación sin frameworks:

```javascript
class ChemistryEngine {
  static checkReaction(atomsArray) {
    // Cuenta la frecuencia de cada elemento en la selección
    const counts = atomsArray.reduce((acc, atom) => {
      acc[atom.symbol] = (acc[atom.symbol] || 0) + 1;
      return acc;
    }, {});

    // 1. Caso Agua: 2 Hidrógenos + 1 Oxígeno
    if (counts['H'] === 2 && counts['O'] === 1 && atomsArray.length === 3) {
      return { valid: true, formula: 'H2O', name: 'Agua', type: 'COVALENT', energy: 100 };
    }

    // 2. Caso Sal Común: 1 Sodio + 1 Cloro
    if (counts['Na'] === 1 && counts['Cl'] === 1 && atomsArray.length === 2) {
      return { valid: true, formula: 'NaCl', name: 'Sal Común', type: 'IONIC', energy: 120 };
    }

    // 3. Caso Dióxido de Carbono: 1 Carbono + 2 Oxígenos
    if (counts['C'] === 1 && counts['O'] === 2 && atomsArray.length === 3) {
      return { valid: true, formula: 'CO2', name: 'Dióxido de Carbono', type: 'COVALENT_DOUBLE', energy: 150 };
    }

    // Combinación no válida
    return { valid: false, reason: 'VALENCY_MISMATCH' };
  }
}
```

### 7.3 Síntesis de Sonido Procedural (Web Audio API)
* **Enlace Covalente:** Arpegio senoidal de campana: $523.25\text{Hz} (C_5) \to 659.25\text{Hz} (E_5) \to 783.99\text{Hz} (G_5)$.
* **Enlace Iónico:** Sonido de chasquido magnético mediante modulación de pulso corto de $40\text{ms}$.
* **Repulsión Electrostática:** Zumbido de frecuencia baja en onda triangular de $110\text{Hz}$ con caída rápida.

---

## 8. SISTEMA DE TELEMETRÍA OCULTA (STEALTH ASSESSMENT)

Conforme a [`docs/microcapsulas/CONSIDERACIONES_MINIJUEGOS.md`](file:///home/laptop/Documentos/mvp-hackaton-minedu/docs/microcapsulas/CONSIDERACIONES_MINIJUEGOS.md):

### 8.1 Métricas Capturadas en Tiempo Real
1. **`latency_to_first_valid_bond_ms`:** Tiempo que tarda el estudiante en encontrar el primer enlace viable tras cargar el tablero.
2. **`ionic_misconceptions_count`:** Intentos de emparejar dos iones de la misma carga (ej. $Na^+ + K^+$ o $Cl^- + F^-$).
3. **`covalent_overload_count`:** Intentos de conectar más átomos de los que permite la valencia (ej. intentar ponerle 3 Hidrógenos a 1 solo Oxígeno).
4. **`rage_clicks_detected`:** Clics compulsivos en menos de $1.5\text{s}$.

### 8.2 Payload JSON Enviado a `/api/telemetry`
```json
{
  "session_id": "SESS-MATEO-2026-10",
  "student_id": "estudiante_01",
  "student_name": "Mateo Rossi",
  "game_id": "enlace-crush-quimica",
  "level_id": "mundo_02_salinas_ionicas",
  "time_elapsed_ms": 28400,
  "errors_count": 2,
  "rage_clicks": 0,
  "status": "completed",
  "timestamp": "2026-10-01T20:45:00.000Z",
  "metrics": {
    "chemical_group_evaluated": "ALCALINOS_HALOGENOS",
    "bonds_formed": ["NaCl", "KCl", "NaCl"],
    "misconceptions": {
      "same_charge_ionic_attempts": 1,
      "valency_overflow_attempts": 1
    },
    "average_bond_latency_ms": 3200
  },
  "semaforo_calc": "VERDE"
}
```

### 8.3 Diagnóstico Pedagógico Automático para EducarIA
* Si `same_charge_ionic_attempts >= 3` ➔ El semáforo del docente se ilumina en **🟡 Amarillo**. Alerta sugerida a la profesora Elena:  
  *"Mateo intenta enlazar metales con metales. Sugerencia: Recordar la ley de cargas opuestas (positivo atrae negativo)."*
* Si `rage_clicks >= 2` o `time_elapsed_ms > 45000` ➔ Semáforo **🔴 Rojo**. Chancay interviene en la tablet con un mensaje sereno:  
  *"¡Tomemos aire, Mateo! Mira los polos luminosos: busca un conector (+) y uno (-) para formar sal."*

---

## 9. CRITERIOS DE ACEPTACIÓN (DEFINITION OF DONE)

- [ ] **Rendimiento 60 FPS:** El tablero de $6\times 6$ se mueve a 60 FPS estables sin tirones durante las cascadas de gemas moleculares.
- [ ] **100% Offline:** Se ejecuta cargando directamente en el navegador sin conexión a internet ni dependencias externas.
- [ ] **Validación Estequiométrica Exacta:** Respeta las valencias de los grupos químicos (1 para $H, Na, K, Cl$; 2 para $O, Mg, Ca$; 3 para $N$; 4 para $C$; 0 para $He, Ne$).
- [ ] **Failing Forward:** Los errores rebotan suavemente en $<80\text{ms}$; el alumno nunca pierde vidas ni ve pantallas de Game Over punitivas.
- [ ] **Telemetría Conectada:** Al completar el objetivo, envía el JSON telemétrico a `POST /api/telemetry` y se visualiza en [EducarIA](file:///home/laptop/Documentos/mvp-hackaton-minedu/public/educar-ia/index.html).
- [ ] **Acceso en el Menú de Juegos:** Se accede desde [`public/aprender-ia/juegos.html`](file:///home/laptop/Documentos/mvp-hackaton-minedu/public/aprender-ia/juegos.html).
