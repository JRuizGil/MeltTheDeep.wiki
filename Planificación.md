# Planificación

## Método

Trabajo en iteraciones de dos semanas. Dispongo de 4 horas a la semana en clase y de una hora diaria en casa, y cada iteración termina con un build probado en el PC de clase. Del 9 de octubre al 4 de junio son 34 semanas, unas 17 iteraciones.

Empiezo por lo que más puede salir mal: el hielo y las cuevas antes que la tienda y la economía. Si el campo de densidad, el mallado o la generación no caben en el presupuesto de fotograma, lo quiero saber en octubre y no en mayo. Llevo las tareas en un tablero Kanban.

Una tarea está terminada cuando funciona en el build, cabe en el presupuesto de fotograma, tiene un test si es lógica pura y está documentada en esta wiki.

## Calendario

| Periodo | Entregables | Hito |
| --- | --- | --- |
| Octubre | Proyecto nuevo desde cero. Jugador en primera persona. Campo de densidad con su vista previa | |
| Noviembre (hasta el 13) | Marching cubes propio con la primera malla del hielo | AE2: estado del proyecto, 13 de noviembre de 2026 |
| Diciembre y enero | Remallado por chunk y fundido gradual con el chorro. Bolitas con pool y fusión. Generador de cuevas con tests. Pistola con los dos modos y tanques | AE3: examen de autoría individual, 15 de enero de 2027 |
| Febrero y marzo | Minerales (vetas y minado). Bucle de superficie con venta, tienda, mejoras y ascensor. Taller del fósil y catálogo de especies | |
| Abril y mayo | FMOD con los eventos principales. Guardado, hoja de balance, arte, pulido y optimización con capturas | |
| Junio | Vertical slice con dos módulos | AE4: defensa, 4 de junio de 2027 |

En noviembre rehíce el calendario. Voy algo por detrás de lo que planteé en octubre: el marching cubes me ha llevado más de lo previsto, y el fundido, las bolitas, las cuevas y la pistola pasan a diciembre y enero. No cambio el orden, porque lo más arriesgado, el hielo, sigue siendo lo primero que ataco. El alcance de lo que entra en el slice está en [[Alcance y riesgos|Alcance-y-riesgos]], y cada sistema tiene su página técnica empezando por [[Arquitectura]].

## Registro de medidas

*Aquí anotaré cada captura del Profiler: fecha, cambio realizado y milisegundos antes y después.*

## Registro de cambios

- 9 de octubre de 2026: me quedo solo con Melt the Deep y lo empiezo de cero con código propio. Añado cuevas pregeneradas, minerales, FMOD y el fósil.
- 16 de octubre de 2026: jugador en primera persona con `CharacterController` y el Input System nuevo, con movimiento, cámara y gravedad. Primera versión de `IceVolume` con la densidad y un gizmo para verla.
- 23 de octubre de 2026: termino el campo de densidad de la base y ya se ve el volumen en la escena. Es una rejilla con vóxel de 0,25 m y chunks de 16×16×16, con la piscina rellena de hielo. En esta primera versión guardo la densidad en un `float[]` con la superficie en 0,5, y todo el acceso va por métodos, así que pasar más adelante al `NativeArray<byte>` con la superficie en 128 que describo en Sistema de hielo no obliga a tocar el resto del código. Por ahora es C# plano, sin Jobs ni Burst; los añadiré cuando la base funcione y el Profiler lo pida. El volumen tiene un preview de la malla que configuro desde el Inspector y que marca en rojo lo que no es una capa exterior del módulo. Con el tamaño actual la malla entera ocupa 168 KB y se inicializa en 1 ms.

  <img src="imagenes/2026-10-23-volumen-preview-1.jpg" width="380" alt="Preview del volumen de hielo en la escena de Unity">
  <img src="imagenes/2026-10-23-volumen-preview-2.jpg" width="380" alt="Preview del volumen con lo que no es capa exterior en rojo">
- 6 de noviembre de 2026: tengo mi propio marching cubes y por primera vez el hielo sale como malla en la escena, con material, normales suaves y colisión. Las tablas de aristas y triángulos son las de Paul Bourke, adaptadas a mi orden de esquinas, y viven en `MarchingCubesTables`, separadas del mallado, que va en `MarchingCubesMesher`. Por cada cubo leo las 8 esquinas, saco el índice de 0 a 255, interpolo el punto de cada arista activa y monto los triángulos. Cada vértice de arista se calcula una sola vez por cubo y se reutiliza en todos sus triángulos. De momento mallo el volumen entero de golpe; el remallado por chunk es lo siguiente. Ese día también arreglé la gravedad del jugador. Fue un día de muchas pruebas y casi todo lo que falló está en el apartado de abajo.

  <img src="imagenes/2026-11-06-densidad-gizmos.jpg" width="380" alt="Puntos de densidad de la piscina y de la esfera de prueba dibujados con gizmos (rejilla de 41×25×41, 42.025 puntos)">
  <img src="imagenes/2026-11-06-malla-hielo.jpg" width="380" alt="Malla del hielo generada con marching cubes, en alambre en la escena y con material en la vista de juego">
- 8 de noviembre de 2026: pruebo el marching cubes con un volumen de un solo cubo (2×2×2 puntos). Añadí a `IceVolume` tres entradas de menú contextual para lanzar los casos desde el Inspector: una esquina, dos esquinas contiguas y las ocho. Con solo la esquina (0,0,0) dentro del hielo sale un único triángulo que corta esa esquina, que es justo lo que tiene que pasar. Con dos esquinas contiguas sale un cuadrilátero de dos triángulos. En la primera captura se ve la esquina en rojo y el resto en azul; en la segunda, el triángulo sin los gizmos; en la tercera, el caso de dos esquinas, con un duplicado del volumen a la derecha donde el cuadrilátero se ve sin gizmos encima.

  <img src="imagenes/2026-11-08-cubo-esquina-gizmos.jpg" width="380" alt="Volumen de un cubo con la esquina (0,0,0) en rojo y las demás en azul">
  <img src="imagenes/2026-11-08-cubo-esquina-triangulo.jpg" width="250" alt="Triángulo generado por marching cubes con una sola esquina dentro del hielo">
  <img src="imagenes/2026-11-08-cubo-dos-esquinas.jpg" width="380" alt="Dos esquinas contiguas en rojo y el cuadrilátero de dos triángulos que generan">

  Con las ocho esquinas dentro no sale malla, como debe ser. La piscina completa da 13.256 triángulos y 39.768 vértices, tres por triángulo porque todavía no comparto vértices. Desde dentro del volumen la malla no se ve, así que el orden de los triángulos está bien, y el jugador camina sobre el hielo sin hundirse. En el Profiler el frame tarda 1,38 ms de CPU, de los que mis scripts son 0,048 ms, y no hay ninguna reserva de memoria del recolector por frame.

  <img src="imagenes/2026-11-08-profiler-gc.jpg" width="600" alt="Profiler de Unity con 1,38 ms de CPU por frame y sin reservas de GC en el frame">

## Problemas y soluciones

Aquí apunto lo que se me ha atascado y cómo lo he resuelto, para no volver a caer en lo mismo.

### Marching cubes (6 de noviembre de 2026)

- Huecos y triángulos sueltos en la malla. Al pasar la tabla de aristas a C# se me quedó fuera una fila entera: tenía 248 valores en vez de 256, así que a partir de ese punto cada índice leía la entrada de otro caso. Ahora compruebo que las dos tablas tienen 256 casos antes de dar nada por bueno.
- La malla salía cuatro veces más grande. Interpolaba entre las coordenadas de la rejilla y no entre posiciones reales. Con un vóxel de 0,25 m todo quedaba multiplicado por cuatro. Lo resolví interpolando entre `GetLocalPosition(a)` y `GetLocalPosition(b)`.
- El hielo se veía oscuro, como del revés. La normal sale del gradiente de la densidad, y el gradiente apunta hacia donde hay más hielo, o sea hacia dentro. Basta con usar el gradiente cambiado de signo. También tuve que invertir el orden en que añadía los índices de cada triángulo, porque las caras se veían por detrás.
- Más de 65.535 vértices. Con el formato de índices por defecto la malla no cabe. Creo la malla con `IndexFormat.UInt32`.
- El jugador atravesaba el hielo. Creaba una malla nueva en cada remallado con `meshFilter.mesh` y el `MeshCollider` seguía con la anterior. Ahora la malla se crea una vez, se asigna con `sharedMesh`, y en cada remallado pongo el collider a `null` y le vuelvo a dar la malla para que se recalcule.
- Normales que no cuadraban con los vértices. Las normales iban a una lista estática dentro del mesher que nunca se vaciaba. Ahora las tres listas (vértices, normales y triángulos) son de `IceVolume`, se vacían antes de cada `Build` y se pasan como parámetro.
- El mesher dependía de un singleton. `InterpolateEdge` sacaba el volumen de `IceVolume.Instance`. Ahora recibe el volumen como parámetro, y el mesher no tiene estado global, que es lo que necesito cuando haya varios chunks.
- La esfera de prueba quedaba abierta. El relleno en esfera tocaba los bordes del volumen y la malla salía cortada. Le resto dos vóxeles al radio y queda cerrada.

### Jugador (6 de noviembre de 2026)

- La caída era demasiado rápida y cada vez peor. Multiplicaba todo el vector de movimiento por la velocidad, también la parte vertical, y la gravedad se seguía acumulando con el jugador en el suelo. Ahora la velocidad solo afecta a X y Z, y al tocar el suelo dejo la velocidad vertical en -2 para que se quede pegado.
