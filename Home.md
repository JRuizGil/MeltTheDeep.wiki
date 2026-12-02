# Melt the Deep

Incremental en 3D y en primera persona, hecho en Unity con C#. Proyecto de Proyectos IV, Grado en Diseño y Desarrollo de Videojuegos, EUNEIZ, curso 2026-27.

José Ramón Ruiz Gil

## De qué va

Un asteroide ha sacado a la Tierra de su órbita y el planeta se ha congelado. La piscina más profunda del mundo sirvió de refugio a especies de agua dulce, y los peces atrapados en el hielo guardan su ADN. Para recuperarlos tengo que derretirla entera.

Llevo una pistola de agua con dos modos: un chorro caliente que funde el hielo y una aspiradora que recoge el agua en forma de bolitas con física. Cuando se acaba el agua caliente o se llena el tanque, subo, vendo, mejoro el equipo y vuelvo a bajar, cada vez más rápido.

Dentro del hielo hay cuevas que cambian en cada partida, con vetas de minerales para las mejoras avanzadas. Por la piscina están repartidos los huesos de un plesiosaurio fósil que monto en un taller de la superficie.

## Ficha

| | |
| --- | --- |
| Género | Incremental 3D de derretir, recoger y explorar |
| Motor y lenguaje | Unity 6 LTS (6000.3.23f1, URP) · C# |
| Sonido | FMOD Studio |
| Plataforma | PC (Windows) |
| Cámara | Primera persona |
| Entrega final | Vertical slice con los dos primeros módulos y el ciclo completo; los diez primeros minutos, pulidos |
| Referencias | Slime Rancher, PowerWash Simulator, A Game About Digging A Hole, Deep Rock Galactic |
| Pilares técnicos | Hielo que se funde en tiempo real con marching cubes, cuevas por semilla con minerales y cientos de bolitas con física a 60 FPS |

El 9 de octubre dejé la segunda propuesta, Piece by Piece, y empecé Melt the Deep de cero con código propio. De Piece by Piece me quedo con la mecánica de encajar piezas, que aquí sirve para montar el fósil.

## Cómo está organizada

El **GDD** cuenta qué es el juego y cómo se juega. El **TDD** explica cómo lo construyo. En **Seguimiento** están el calendario, el diario con el progreso, las entregas y el uso de IA. Todo está en la barra lateral.
