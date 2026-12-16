# Diario de desarrollo

Lo que hago en cada sesión, de lo más reciente a lo más antiguo. Los fallos y cómo los arreglé están al final.

## 16 de diciembre de 2026 · Modelos y assets dentro del proyecto

He metido en el proyecto todo el arte que faltaba: 25 FBX, 72 materiales y 109 texturas, más los materiales del chorro y un shader. Lo he repartido así:

- `Art/Imported`: el buzo con sus animaciones, la pistola, los fósiles, el pez, las vetas de cobalto, cobre e iridio, las paredes y los carámbanos de hielo, el borde de la piscina, la estación del tanque, el banco de mejoras, el carrete de la manguera y el recolector.
- `Art/Balneario`: la cabina del ascensor y sus props, el botín, los azulejos de los diez módulos y la interfaz.
- `Art/VFX` y `Art/Shaders`: el núcleo del chorro, las salpicaduras, el vapor y `TiledTriplanar`, para que los azulejos no se estiren en las paredes curvas.

Cada modelo tiene su carpeta con el FBX y sus materiales URP Lit al lado. La escena `DeepDive_Piscina` ya usa el ascensor nuevo.

<img src="imagenes/2026-12-16-buzo-casco.jpg" width="270" alt="Casco del buzo con linterna y bandas naranjas">
<img src="imagenes/2026-12-16-estacion-tanque.jpg" width="270" alt="Depósito azul a presión con tapón rojo y tubería">
<img src="imagenes/2026-12-16-boquilla-chorro.jpg" width="270" alt="Boquilla de la pistola de agua">
<img src="imagenes/2026-12-16-veta-cobalto.jpg" width="270" alt="Cristales de cobalto sobre la roca">
<img src="imagenes/2026-12-16-veta-cobre.jpg" width="270" alt="Variante de cobre de la veta de mineral">
<img src="imagenes/2026-12-16-ascensor-reja.jpg" width="270" alt="Esquina de la cabina del ascensor con salvavidas y semáforo">

## 3 de diciembre de 2026 · Planos del nivel

He pasado todo el entorno a planos en 2D con draw.io: emplazamiento, planta baja, entreplanta, sótano, una sección y la piscina por módulos, con leyenda y a escala de 1 m por cuadro. Están en [[Planos del nivel|Planos-del-nivel]], con el archivo editable.

## 3 de diciembre de 2026 · La forma de la piscina

La piscina ya no es una caja. Cada módulo lee su forma de un `PoolModuleShape`, un ScriptableObject con la caja de 16 × 16 (o un pozo redondo) y sus nichos. Con una distancia con signo saco el hielo y, con la misma función invertida, una cáscara de roca de 1 m que no se funde. Hice los diez módulos: calle hundida, plaza y biblioteca, apartamentos, árbol, apartamento rosquilla, salón recreativo, garaje y pozo de ladrillo hasta el fondo. El suelo de roca se queda: entre módulos se baja en el ascensor. El chorro ahora funde el volumen que golpea, y la roca devuelve 0.

Lo que aprendí:

- Unir formas es el `max` de sus distancias y cortarlas es el `min`. Con eso, añadir un nicho es una línea.
- La roca tiene que usar la forma sin tapa, o rellena el aire que hay encima del hielo.
- Si la superficie cae justo en un punto de la rejilla salen triángulos sin área, y PhysX se queja al crear el collider.

## 3 de diciembre de 2026 · Escenario y paso a URP

Ya tengo el edificio que rodea la piscina: Deep Dive Dubai abandonado y helado, con la concha reconocible por fuera y todo roto por dentro. Está modelado en Blender por módulos y exportado en 12 FBX, con 44.700 triángulos y 16 materiales. Deja libre un hueco de 16 × 16 × 60 m para la piscina, que sigue siendo cosa del código. Bakeé las luces fijas, pasé el proyecto a URP en la rama `urp-migration` y junté la sandbox de la piscina con el escenario en `DeepDive_Piscina`. La probé jugando: el jugador, el hielo y el chorro funcionan dentro del edificio. Los detalles y las medidas están en [[Escenario: Deep Dive congelado|Escenario-Deep-Dive-congelado]].

<img src="imagenes/2026-12-03-escenario-piscina-anden.jpg" width="600" alt="La piscina de hielo dentro del edificio">

Lo que aprendí:

- URP no es más rápido por sí solo. Con MSAA 4x, HDR y sombras de 4096 iba peor que Built-in en una gráfica integrada. Ajustando los perfiles pasó de 103 a 143 FPS en Ultra.
- Al bakear, la nieve que se ilumina con sondas cogía el ámbar de las luces de emergencia. La dejé solo con la luz ambiente.
- La primera build en URP tarda unos 35 minutos por las variantes de shader; las siguientes, unos 2.

## 2 de diciembre de 2026 · El chorro ya funde

`JetTool` lanza un rayo desde la cámara que solo choca con la capa `Ice` y llama a `IceVolume.Melt`. `Melt` baja la densidad en una esfera, con más fuerza en el centro que en el borde para que el cráter salga redondo, y multiplica por `Time.deltaTime` para que funda igual a 30 que a 120 fps. Nunca baja de 0 y cuenta lo que quita de verdad: cada unidad de densidad son 15,625 litros. Al terminar marca los chunks afectados una sola vez.

<img src="imagenes/2026-12-03-crater-chorro.jpg" width="600" alt="Cráter abierto en el hielo con el chorro">

<img src="imagenes/2026-12-02-tuneles-chorro.jpg" width="600" alt="Túneles abiertos en el hielo con el chorro">

Arreglarlo me llevó más que hacerlo:

- **Grietas en las fronteras.** Con el tope de 2 chunks por frame, los vecinos se rehacían en frames distintos y quedaban a alturas distintas. Los chunks que comparten un cambio se tienen que rehacer juntos.
- **Tirones.** Rehacerlo todo junto con chunks de 16 era demasiado. Bajo a chunks de 8 (11 veces menos cubos cada uno) y subo el tope a 27, los que puede tocar un fundido (3×3×3).
- **Láminas de hielo flotando.** Lo que mide menos de un vóxel no se dibuja bien, así que `Melt` limpia los puntos que se quedan sin vecinos y los suma como agua.
- **La cámara cortaba la malla.** Plano cercano a 0,05.
- **Rendijas según el ángulo.** Un 6 % de triángulos de casos ambiguos salían girados. El material del hielo pasa a un shader que dibuja las dos caras; la luz no cambia porque sale de las normales del gradiente.

Apuntes de la sesión:

<img src="imagenes/2026-12-02-apuntes-melt-estructura.jpg" width="270" alt="Apuntes: estructura de Melt, del clic al Spawn, y el digOffset">
<img src="imagenes/2026-12-02-apuntes-puntos-recorridos.jpg" width="270" alt="Apuntes: qué puntos recorre el cuadro envolvente y cuáles caen dentro de la esfera">
<img src="imagenes/2026-12-02-apuntes-melt-pasos.jpg" width="270" alt="Apuntes: pasos de Melt (coordenadas locales, índices, Floor y Ceil) y la atenuación">
<img src="imagenes/2026-12-02-apuntes-crater.jpg" width="270" alt="Apuntes: cómo se abre el cráter con el tiempo">
<img src="imagenes/2026-12-02-apuntes-hielo-flotando-lag.jpg" width="270" alt="Apuntes: hielo flotando de un punto de grosor y el lag por chunks grandes">
<img src="imagenes/2026-12-02-apuntes-chunks-culling.jpg" width="270" alt="Apuntes: chunks de 8, tope de 27 reconstrucciones y back-face culling">

## 27 de noviembre de 2026 · Hielo partido en chunks

Antes, fundir un punto recalculaba la malla entera. Ahora el volumen está partido en chunks de 16×16×16 cubos y solo se rehace el que cambia. Con 40×24×40 cubos salen 3×2×3 = 18 chunks (`Mathf.CeilToInt(cubos / 16)` por eje).

Los puntos de la frontera no se duplican: el punto 16 lo leen el chunk 0 y el chunk 1. Por eso, al cambiar la densidad de un punto, `MarkDirtyPoints` marca todos los chunks que lo leen: uno si está dentro, dos si está en una cara y hasta cuatro (ocho en 3D) si está en una esquina.

Los chunks marcados van a una cola FIFO con una bandera `IsQueued`, así un chunk que recibe diez cambios se rehace una sola vez. Cada frame se rehacen como mucho 2 chunks, en orden de llegada, salvo al arrancar, que se construyen todos.

<img src="imagenes/2026-11-27-chunks-gizmos.jpg" width="420" alt="Los 18 chunks del hielo dibujados en verde sobre la piscina">
<img src="imagenes/2026-11-27-chunks-piscina.jpg" width="420" alt="Piscina con la malla del hielo y la rejilla de chunks">

Apuntes de la sesión:

<img src="imagenes/2026-11-27-apuntes-icechunk.jpg" width="270" alt="Apuntes: reparto en chunks y puntos de frontera compartidos">
<img src="imagenes/2026-11-27-apuntes-dirty-points.jpg" width="270" alt="Apuntes: MarkDirtyPoints y chunks afectados por punto">
<img src="imagenes/2026-11-27-apuntes-dirty-queue.jpg" width="270" alt="Apuntes: cola de chunks sucios y límite de 2 rebuilds por frame">

## 13 de noviembre de 2026 · AE2

Entrego la presentación y el documento de estado. Están en [[Entrega AE2|Entrega-AE2]].

## 8 de noviembre de 2026 · Pruebas de un solo cubo

Pruebo el marching cubes con un volumen de 2×2×2 puntos, con tres casos lanzados desde el menú contextual de `IceVolume`. Una esquina dentro da un triángulo; dos contiguas, un cuadrilátero; las ocho, nada. Todo correcto.

La piscina completa da 13.256 triángulos y 39.768 vértices (aún sin compartir). El frame tarda 1,38 ms de CPU, mis scripts 0,048 ms, y no hay reservas del recolector por frame.

<img src="imagenes/2026-11-08-cubo-esquina-gizmos.jpg" width="300" alt="Volumen de un cubo con la esquina (0,0,0) en rojo">
<img src="imagenes/2026-11-08-cubo-esquina-triangulo.jpg" width="200" alt="Triángulo con una sola esquina dentro del hielo">
<img src="imagenes/2026-11-08-cubo-dos-esquinas.jpg" width="300" alt="Dos esquinas contiguas y su cuadrilátero">
<img src="imagenes/2026-11-08-profiler-gc.jpg" width="500" alt="Profiler con 1,38 ms de CPU y sin GC por frame">

## 6 de noviembre de 2026 · Primera malla del hielo

Marching cubes propio: el hielo ya sale como malla con material, normales suaves y colisión. Las tablas (las de Paul Bourke, adaptadas a mi orden de esquinas) van en `MarchingCubesTables` y el mallado en `MarchingCubesMesher`. Por cubo: leo 8 esquinas, saco el índice 0-255, interpolo cada arista activa una sola vez y monto los triángulos. También arreglé la gravedad del jugador.

<img src="imagenes/2026-11-06-densidad-gizmos.jpg" width="380" alt="Puntos de densidad dibujados con gizmos">
<img src="imagenes/2026-11-06-malla-hielo.jpg" width="380" alt="Malla del hielo con marching cubes">

Apuntes de la sesión: cómo recorre el algoritmo cada cubo y saca su índice (versión 2D con 16 casos), el umbral `iso` y la interpolación en las aristas cortadas, y la normal a partir del gradiente.

<img src="imagenes/2026-11-06-apuntes-marching-cubes.jpg" width="270" alt="Apuntes: Build, recorrido de los cubos, casos en 2D y normales">
<img src="imagenes/2026-11-06-apuntes-iso-aristas.jpg" width="270" alt="Apuntes: umbral iso, aristas cortadas e interpolación con Lerp">
<img src="imagenes/2026-11-06-apuntes-gradiente.jpg" width="270" alt="Apuntes: ComputeGradient con los vecinos y normal interpolada">

## 23 de octubre de 2026 · Campo de densidad

Rejilla con vóxel de 0,25 m y la piscina rellena de hielo. La densidad va en un `float[]` con la superficie en 0,5; como todo pasa por métodos, cambiar luego a `NativeArray<byte>` no toca el resto. C# plano, sin Jobs ni Burst hasta que el Profiler lo pida. La vista previa marca en rojo lo que no es capa exterior. 168 KB, 1 ms en inicializar.

<img src="imagenes/2026-10-23-volumen-preview-1.jpg" width="380" alt="Preview del volumen de hielo">
<img src="imagenes/2026-10-23-volumen-preview-2.jpg" width="380" alt="Preview con lo que no es capa exterior en rojo">

## 16 de octubre de 2026 · Jugador

Primera persona con `CharacterController` y el Input System nuevo. Primera versión de `IceVolume` con un gizmo para ver la densidad.

## 9 de octubre de 2026 · Empiezo de cero

Me quedo solo con Melt the Deep y lo empiezo con código propio. Añado cuevas, minerales, FMOD y el fósil.

## Problemas y soluciones

| Fallo | Causa | Arreglo |
| --- | --- | --- |
| Huecos y triángulos sueltos | A la tabla de aristas le faltaba una fila (248 de 256) | Compruebo que las dos tablas tienen 256 casos |
| `[Physics.PhysX] cleaning the mesh failed` al arrancar | La cara de la piscina cae justo en un punto de la rejilla (densidad 0,5 exacta) y un chunk solo tenía triángulos sin área | El mesher descarta los triángulos con área casi cero |
| No salía la roca | El volumen de roca no tenía su `PoolModuleShape` y `Awake` seguía aunque `Initialize` fallara | Asset asignado; `Initialize` devuelve `bool` y, si falla, el componente se desactiva |
| El chorro avisaba con 0 litros | Al cambiar a «el volumen que golpea» se perdió la comprobación | Vuelvo a salir si no se ha quitado nada |
| Malla cuatro veces más grande | Interpolaba coordenadas de rejilla, no posiciones | Interpolo entre `GetLocalPosition(a)` y `(b)` |
| Hielo oscuro, del revés | El gradiente apunta hacia dentro y el orden de índices estaba invertido | Gradiente con signo cambiado e índices al revés |
| Más de 65.535 vértices | Formato de índices por defecto | `IndexFormat.UInt32` |
| El jugador atravesaba el hielo | El `MeshCollider` seguía con la malla vieja | Una malla con `sharedMesh`; collider a `null` y reasignado en cada remallado |
| Normales que no cuadraban | Lista estática en el mesher que no se vaciaba | Listas en `IceVolume`, vaciadas antes de cada `Build` |
| Mesher atado a un singleton | `InterpolateEdge` usaba `IceVolume.Instance` | Recibe el volumen por parámetro |
| Esfera de prueba abierta | Tocaba los bordes del volumen | Radio menos dos vóxeles |
| Caída cada vez más rápida | La velocidad multiplicaba también la Y y la gravedad se acumulaba en el suelo | Velocidad solo en X/Z; en el suelo, Y = -2 |
