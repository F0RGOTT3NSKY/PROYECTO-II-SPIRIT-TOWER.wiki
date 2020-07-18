# Jugador

# Enemigos
## Field of View
La clase de campo de visión se encarga de verificar en cada frame si el jugador se encuentra en el área cercana al enemigo para enviar a la clase de Pathfinding los parámetros del jugador.

# Escenario
## Traps
Las clases de Traps:
* FireTrap
* TaserTrap
* SpikeTrap
Se encargan de activar las animaciones de las trampas y su respectivo sonido, además si se detecta la colisión del jugador con la trampa se envían parámetros a la clase Jugador para que se le quite vida o muera.


