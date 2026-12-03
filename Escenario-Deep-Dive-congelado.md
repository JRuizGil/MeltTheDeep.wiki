# Escenario: Deep Dive congelado

*GDD y TDD · El edificio que rodea la piscina*

<img src="imagenes/2026-12-03-escenario-exterior.jpg" width="760" alt="Exterior del edificio congelado, con la cubierta en forma de concha y las terrazas heladas">

## La idea

La superficie del juego es el edificio de Deep Dive Dubai años después del impacto, abandonado y helado. Por fuera mantengo lo que lo hace reconocible: la cubierta en forma de concha de ostra, la fachada de cristal curva y las terrazas escalonadas con cascadas. Por dentro está roto. El contraste entre una instalación de lujo blanca y su estado actual es lo que le da carácter al mapa.

## Qué hay del edificio real

Del Deep Dive real solo hay datos sueltos: la forma de ostra, unos 1.500 m², 60,02 m de profundidad y 14 millones de litros. Tiene ventanas de observación, un restaurante sobre la piscina, lucernarios y una cámara hiperbárica. Lo diseñó Pascall+Watson, con Jacobs Middle East en los interiores. No he encontrado planos publicados, así que la distribución está reconstruida a partir de fotos y adaptada al juego. No es un plano oficial.

## Cómo encaja con la historia

- **Por qué está helado:** el mundo se enfrió tras el impacto y, sin calefacción, el agua se congeló de arriba abajo.
- **El refugio de especies:** se nota en los tanques de cuarentena con hielo, las neveras de muestras, los catres y las cajas de un traslado con prisa.
- **Se evacuó:** no hay cuerpos.
- **Lo que sigue funcionando:** un generador de emergencia en el sótano mantiene el ascensor, la pantalla de la tienda y la luz ámbar de los pasillos. Es lo que el juego necesita en la superficie.
- **Lo que se rompió:** el frío reventó la mitad del cristal de la fachada y las tuberías del sótano. El peso de la nieve hundió una punta de la concha y dos lucernarios, por donde entran nieve y luz.

## Distribución

Los planos a escala de cada planta, la sección y la piscina por módulos están en [[Planos del nivel|Planos-del-nivel]].


| Zona | Qué tiene |
| --- | --- |
| Exterior | Plaza nevada, pasarela sobre una lámina de agua helada, terrazas con cascadas congeladas y la punta de la concha caída en la nieve |
| Vestíbulo | Recepción, catres del refugio y la entrada principal medio enterrada. Se entra por una brecha de la fachada |
| Sala de la piscina | Techo de membranas onduladas (dos rasgadas), cajón de focos, tiras de luz con carámbanos, andenes nevados y barandilla alrededor del hueco |
| Pasarelas | A 6 m por los dos lados, con escaleras hasta la entreplanta |
| Entreplanta | El antiguo restaurante, con cristalera hacia la sala |
| Planta baja norte | Almacén con estanterías y el taller de paleontología, con hueco para el armazón del fósil |
| Laterales | Centro de buceo con taquillas, y sala hiperbárica con cajas |
| Sótano | Sala técnica (filtros, reactores UV, bombas, cuadros eléctricos, generador), pasillo de mantenimiento y sala de cuarentena |

<img src="imagenes/2026-12-03-escenario-aerea.jpg" width="375" alt="Vista aérea del edificio"> <img src="imagenes/2026-12-03-escenario-piscina-pasarela.jpg" width="375" alt="La piscina vista desde la pasarela">

## La piscina

La piscina no forma parte del escenario: la genera el código. El edificio le deja un hueco de **16 × 16 × 60 m**, centrado en el origen, desde el suelo de la sala (Y = 0) hacia abajo. Ninguna malla del escenario entra en ese volumen; lo comprueba un script tanto en Blender como en Unity.

El primer módulo empezó siendo un `IceVolume` de 16 × 6 × 16 en (−8, −6, −8), con el hielo a ras del suelo. Ahora cada módulo tiene la forma del vaso real (ver [[Sistema de hielo|Sistema-de-hielo]]): nichos que se abren a los lados en los siete primeros y un pozo redondo de 10 m en los tres últimos. Con los nichos y su pared de roca, cada módulo ocupa 28 × 6 × 28 m y va en (−14, −6·n, −14). El sótano del edificio queda fuera: el módulo 1 solo abre nichos hacia la fachada y hacia el este.

Se baja por el hueco que deja la barandilla en el lado norte, que es donde va el ascensor. Al lado quedan reservados el sitio de la pantalla de la tienda y, en el taller, el del armazón del fósil.

| Módulo | Tema | Nichos |
| --- | --- | --- |
| 1 | Calle hundida | Escaparates, parada de bus |
| 2 | Plaza y biblioteca | Biblioteca, quiosco |
| 3 | Apartamentos | Salón, cocina |
| 4 | El árbol | Jardín |
| 5 | Apartamento rosquilla | Apartamento |
| 6 | Salón recreativo | Recreativas, billar y futbolín |
| 7 | Garaje | Coche y moto, taller |
| 8-10 | Pozo de ladrillo y fondo | Pozo redondo de 10 m, sin nichos |

Los temas salen de lo que hay en el vaso real: un paseo por una ciudad hundida a 4 m, un árbol con raíces hasta 25 m, un apartamento a 28 m, el coche, la moto y las recreativas a 40 m, y un pozo de ladrillo con grafitis hasta el fondo. Aquí todo está congelado: los decorados quedan atrapados en el hielo y aparecen al fundirlo, igual que los peces.

<img src="imagenes/2026-12-03-escenario-vista-jugador.jpg" width="375" alt="Vista desde el jugador al empezar"> <img src="imagenes/2026-12-03-escenario-piscina-anden.jpg" width="375" alt="La piscina desde el andén">

## Cómo está hecho

- **Modelado en Blender** por módulos y exportado en 12 FBX: terreno, exterior, estructura, interior, pasarelas, cristal, maquinaria, props, hielo y nieve, detalles, luminarias y colisiones.
- **44.700 triángulos y 16 materiales compartidos.** Lo repetido son instancias de la misma malla: 94 props salen de 12 mallas.
- **Texturas** generadas por código: color, normal y rugosidad de 512 px, repetibles cada 2 m. Un solo material transparente para el cristal.
- **Colisiones** con cajas sencillas y rampas en las escaleras, separadas de la malla visual.

## Iluminación

Las 14 luces que no se mueven están bakeadas: emergencia ámbar, salidas rojas y los haces de los lucernarios. Van en un lightmap y 659 sondas de luz. El sol queda en Mixed (Shadowmask), así que el jugador y el hielo siguen haciendo sombra en tiempo real. La nieve y el hielo sueltos no usan sondas, porque cogían el ámbar de la emergencia y se veían naranjas.

<img src="imagenes/2026-12-03-escenario-sala-tecnica.jpg" width="375" alt="Sala técnica del sótano con el generador encendido"> <img src="imagenes/2026-12-03-escenario-pasillo-sotano.jpg" width="375" alt="Pasillo de mantenimiento del sótano">

## Paso a URP

El proyecto estaba en el pipeline integrado (Built-in) y lo he pasado a URP con Forward+ en la rama `urp-migration`. Hay tres perfiles según el nivel de calidad:

| Perfil | Calidad | Ajustes |
| --- | --- | --- |
| Performance | Very Low, Low | Sombras cortas, render al 85 %, sin MSAA ni HDR |
| Balanced | Medium | Sin MSAA ni HDR, sombras de 1024 |
| HighFidelity | High, Very High, Ultra | MSAA 2x, HDR, sombras suaves de 2048 |

Opaque Texture y Depth Texture están apagadas hasta que algo las use, como la refracción del hielo o el SSAO: cuestan una copia por fotograma. `M_Ice` pasa a URP Lit con *Render Face: Both*, que hace lo mismo que el shader de doble cara. El archivo `IceDoubleSided.shader` sigue en el proyecto, pero ya no lo usa nada. La primera build tarda mucho, unos 35 minutos, porque compila todas las variantes de shader; las siguientes, unos 2.

## Rendimiento

Mido un recorrido fijo de 7 paradas en una build sin VSync, con solo el escenario. Gráfica integrada Intel UHD a 1080p, en FPS medios:

| Calidad | Built-in | Built-in con luces bakeadas | URP | Zona más lenta en URP |
| --- | --- | --- | --- | --- |
| Ultra | 78 | 103 | **143** | Pasarela, 8,9 ms |
| Medium | 173 | 226 | **250** | Pasarela, 5,3 ms |

En Medium el escenario cabe en los 6 ms de render del [[presupuesto de fotograma|Arquitectura]]. En Ultra se pasa, así que en equipos de gama baja el juego arrancará en Medium. Mi primer intento en URP iba más lento que Built-in, por el MSAA 4x, el HDR, las sombras de 4096 y las copias de textura. Con los ajustes de arriba URP gana.

## Escenas y herramientas

| Escena | Para qué sirve |
| --- | --- |
| `DeepDiveFrozen_Test` | Solo el escenario, para revisar el arte y medir |
| `DeepDive_Piscina` | El escenario con la piscina de pruebas, el jugador y el chorro |

El menú **Tools > Deep Dive Frozen** reimporta el escenario, vuelve a bakear las dos escenas y junta otra vez la sandbox de la piscina con el escenario. Los datos de las luces y de los huecos reservados están en `lights_and_placeholders.json`.

## Pendiente

- Más detalle de cerca: cables, conductos, señalización y grietas con decals.
- LODs, si el Profiler los pide cuando esté el juego completo.
- Medir el rendimiento con el hielo fundiéndose, no solo con el escenario.
