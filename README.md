# El Juego de los Números Uniformes

Trabajo final de **Taller de Resolución de Problemas III** (2026).

**Autora:** Victoria Marull

Dos jugadores sacan un número al azar entre 0 y 1 y pueden plantarse, quedarse con el complemento o tirar de nuevo. Cada uno anuncia qué opción eligió, pero no su número, y gana el número más alto. El objetivo es encontrar la estrategia óptima de cada jugador y ver quién tiene ventaja.

## Resultado

- **Jugador 1:** se queda con el mayor entre su número y el complemento; si es menor que 0,6 (aprox.), tira de nuevo.
- **Jugador 2:** hace lo mismo, pero si el Jugador 1 se quedó, tira de nuevo cuando tiene menos de 0,7 (aprox.), y si el Jugador 1 tiró, nunca tira.
- El **Jugador 2 tiene ventaja**: gana alrededor del 51,5% de las partidas.

## Contenido

- `juego_numeros_uniformes.ipynb`: resolución completa por simulación, con el camino seguido, los resultados, los problemas análogos y las conclusiones.
- `imagenes/`: diagramas de flujo con la estrategia de cada jugador.

## Cómo correrlo

Solo necesita Python 3 (usa la librería `random`, que viene incluida). Abrir el notebook y correr todas las celdas en orden. Las celdas que buscan las mejores reglas tardan un rato porque juegan muchas partidas.
