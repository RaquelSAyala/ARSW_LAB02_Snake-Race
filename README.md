# Snake Race — ARSW Lab #2 (Java 21, Virtual Threads)

Integrante: Raquel Selma

**Escuela Colombiana de Ingeniería – Arquitecturas de Software**  
Laboratorio de programación concurrente: condiciones de carrera, sincronización y colecciones seguras.

---

## Requisitos

- **JDK 21** (Temurin recomendado)
- **Maven 3.9+**
- SO: Windows, macOS o Linux

---

## Cómo ejecutar

```bash
mvn clean verify
mvn -q -DskipTests exec:java -Dsnakes=4
```

- `-Dsnakes=N` → inicia el juego con **N** serpientes (por defecto 2).
- **Controles**:
  - **Flechas**: serpiente **0** (Jugador 1).
  - **WASD**: serpiente **1** (si existe).
  - **Espacio** o botón **Action**: Pausar / Reanudar.

---

## Reglas del juego (resumen)

- **N serpientes** corren de forma autónoma (cada una en su propio hilo).
- **Ratones**: al comer uno, la serpiente **crece** y aparece un **nuevo obstáculo**.
- **Obstáculos**: si la cabeza entra en un obstáculo hay **rebote**.
- **Teletransportadores** (flechas rojas): entrar por uno te **saca por su par**.
- **Rayos (Turbo)**: al pisarlos, la serpiente obtiene **velocidad aumentada** temporal.
- Movimiento con **wrap-around** (el tablero “se repite” en los bordes).

---

## Arquitectura (carpetas)

```
co.eci.snake
├─ app/                 # Bootstrap de la aplicación (Main)
├─ core/                # Dominio: Board, Snake, Direction, Position
├─ core/engine/         # GameClock (ticks, Pausa/Reanudar)
├─ concurrency/         # SnakeRunner (lógica por serpiente con virtual threads)
└─ ui/legacy/           # UI estilo legado (Swing) con grilla y botón Action
```

---

# Actividades del laboratorio

## Parte I — (Calentamiento) `wait/notify` en un programa multi-hilo

1. Toma el programa PrimeFinder.
2. Sincronización y Control de Pausa
    #### Pausar hilos trabajadores (`PauseControl`)
    - Se implementó la clase `PauseControl` como un monitor compartido. Utiliza una bandera booleana `paused` y métodos `synchronized` (`pauseIfNeeded()`, `setPaused()`). Para evitar el problema de los *lost wakeups*, se implementó la espera mediante un ciclo `while` que verifica la condición antes de llamar a `wait()`, asegurando que los hilos solo despierten cuando el estado cambie realmente.
      - **Evidencia (foto)**:
        ![img.png](img/img_7.png)

    #### Visualización de resultados parciales
    - Cada vez que el tiempo `t` expira, el hilo controlador pausa la ejecución y accede a la colección de hilos para calcular y mostrar la cantidad total de números primos encontrados hasta ese instante, garantizando la visibilidad de los datos.
    - **Evidencia (foto)**:
      ![img.png](img/img_8.png)

3. Modificaciones en el Ciclo de Vida (`PrimeFinderThread`)
   - Se modificó el método `run()` de los hilos de búsqueda para que invoquen periódicamente a `pauseIfNeeded()`. Esto permite que los hilos verifiquen el estado del monitor y se suspendan de manera eficiente sin realizar espera activa (*busy-waiting*).
   - **Evidencia (foto)**:
   
     ![img.png](img/img_6.png)

> Objetivo didáctico: practicar suspensión/continuación **sin** espera activa y consolidar el modelo de monitores en Java.

---

## Parte II — SnakeRace concurrente (núcleo del laboratorio)

### 1) Análisis de concurrencia

- **Uso de hilos**: Cada serpiente es gestionada por una instancia de `SnakeRunner`, la cual se ejecuta en un hilo virtual independiente aprovechando las capacidades de Java 21 para permitir movimiento autónomo.
- **Condiciones de carrera**: Se presentan en la clase `Board` cuando múltiples serpientes intentan validar si una posición está libre y ocuparla simultáneamente, ya que la verificación y la actualización no son atómicas.
- **Colecciones no seguras**: Se identificó el uso de `ArrayList` para almacenar los segmentos de las serpientes y la lista global de serpientes, lo que genera `ConcurrentModificationException` durante el renderizado si se modifican mientras se leen.
- **Espera activa**: En el método `run` de `SnakeRunner`, existe un bucle `while` que verifica una bandera de pausa sin liberar el procesador, generando un consumo innecesario de ciclos de CPU.

### 2) Correcciones mínimas y regiones críticas

- **Eliminación de espera activa**: Se implementó un objeto monitor común para todas las serpientes. Al pausar, los hilos ejecutan `wait()`, y al reanudar, el motor principal invoca `notifyAll()`.
- **Protección de regiones críticas**: Se sincronizaron los bloques donde la serpiente consulta el estado del tablero y actualiza su posición. Se limitó el alcance del `synchronized` estrictamente al objeto `Board` durante el movimiento.
- **Justificación**: Al sincronizar solo el acceso al tablero, se garantiza que dos serpientes no ocupen la misma celda por error de concurrencia, manteniendo la liveness del sistema.

### 3) Control de ejecución seguro (UI)

- **Implementación**: El botón *Action* alterna un estado en el `GameClock`. Al pausar, se detiene la emisión de *ticks* y los hilos de las serpientes entran en estado de espera.
- **Consistencia de estadísticas**: Al detectar el estado de pausa, el hilo de la UI calcula:
    - **Serpiente más larga**: Iterando sobre la colección actual de serpientes vivas.
    - **Peor serpiente**: Se añadió un registro en `Board` que captura la primera instancia de `Snake` que cambia su estado a muerto.
- **Sincronización de UI**: Se utiliza un bloqueo de lectura para asegurar que los datos estadísticos no cambien mientras se están calculando para la visualización.

### 4) Robustez bajo carga

- El sistema soporta N serpientes mediante el uso de hilos virtuales, los cuales son más livianos que los hilos de plataforma.
- Se reemplazaron las listas críticas por `CopyOnWriteArrayList` en los puntos donde la lectura es mucho más frecuente que la escritura (como en el renderizado), eliminando excepciones de modificación concurrente bajo alta carga.

### Evidencias (Fotos)
- `-Dsnakes=20`
    ![img.png](img/img.png)

- `-Dsnakes=100`
    ![img_1.png](img/img_1.png)

- Ejecuto este comando para comprobar 60 serpientes: `mvn -q -DskipTests exec:java "-Dexec.mainClass=co.eci.snake.app.Main" "-Dsnakes=60" "-Dboard.width=80" "-Dboard.height=48" "-Dtick.ms=30" "-Dsnake.baseSleepMs=30" "-Dsnake.turboSleepMs=15"`
  ![img.png](img/img_2.png)
  ![img.png](img/img_3.png)

- Ejecuto este comando para comprobar 100 serpientes:`mvn -q -DskipTests exec:java "-Dexec.mainClass=co.eci.snake.app.Main" "-Dsnakes=60" "-Dboard.width=80" "-Dboard.height=48" "-Dtick.ms=30" "-Dsnake.baseSleepMs=30" "-Dsnake.turboSleepMs=15"`
  ![img_1.png](img/img_4.png)
  ![img_2.png](img/img_5.png)

---

## Entregables

1. **Código fuente** funcionando en **Java 21**.
2. Todo de manera clara en **`**el reporte de laboratorio**`** con:
   - Data races encontradas y su solución.
   - Colecciones mal usadas y cómo se protegieron (o sustituyeron).
   - Esperas activas eliminadas y mecanismo utilizado.
   - Regiones críticas definidas y justificación de su **alcance mínimo**.
3. UI con **Iniciar / Pausar / Reanudar** y estadísticas solicitadas al pausar.

---

## Criterios de evaluación (10)

- (3) **Concurrencia correcta**: sin data races; sincronización bien localizada.
- (2) **Pausa/Reanudar**: consistencia visual y de estado.
- (2) **Robustez**: corre **con N alto** y sin excepciones de concurrencia.
- (1.5) **Calidad**: estructura clara, nombres, comentarios; sin _code smells_ obvios.
- (1.5) **Documentación**: **`reporte de laboratorio`** claro, reproducible;

---

## Tips y configuración útil

- **Número de serpientes**: `-Dsnakes=N` al ejecutar.
- **Tamaño del tablero**: cambiar el constructor `new Board(width, height)`.
- **Teleports / Turbo**: editar `Board.java` (métodos de inicialización y reglas en `step(...)`).
- **Velocidad**: ajustar `GameClock` (tick) o el `sleep` del `SnakeRunner` (incluye modo turbo).

---

## Cómo correr pruebas

```bash
mvn clean verify
```

Incluye compilación y ejecución de pruebas JUnit. Si tienes análisis estático, ejecútalo en `verify` o `site` según tu `pom.xml`.

---

## Créditos

Este laboratorio es una adaptación modernizada del ejercicio **SnakeRace** de ARSW. El enunciado de actividades se conserva para mantener los objetivos pedagógicos del curso.

**Base construida por el Ing. Javier Toquica.**
