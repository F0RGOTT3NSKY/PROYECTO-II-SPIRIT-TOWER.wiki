# Jugador
El jugador se mueve a través del escenario de forma animada usando las teclas de dirección, además puede usar su espada para atacar a los espectros, ojos y ratascon la tecla V , bloquear ataques y bolas de fuego con la tecla C y puede correr con la tecla B.
# Enemigos
Los enemigos tienen una ruta de patrullaje al cual recorren en cierto orden, cuando el jugador entra en sus zona de visión, estos lo perseguirán utilizando pathfinding. Si el jugador se encuentra en una zona segura, estos no pueden acceder y volveran a sus rutas de patrullaje.

## Espectro Gris
Este espectro es el predeterminado, no tiene nada en especial.

## Espectro rojo
Este puede iluminar zonas oscuras y lanzar bolas de fuego utilizando animaciones y métodos para realizar daño.

## Espectro azul
Este puede teletransportarse cerca de un ojo espectral seleccioando un punto al azar (válido).

## Ratas
Las ratas caminan por el escenario haciendo pathfinding entre diversos puntos del mapa de forma aleatoria. Posee animaciones para caminar y morir. El daño que causan las ratas al jugador lo hacen por medio de contacto y no por ataque
## Ojos Espectrales
Los ojos espectrales son vigías estáticos con un rango de visión (Field of View) que, al ser cruzado, activa una alarma sonora que provoca que los espectros azules se teletransporten a él. No posee animaciones
## Field of View
La clase de campo de visión se encarga de verificar en cada frame si el jugador se encuentra en el área cercana al enemigo para enviar a la clase de Pathfinding los parámetros del jugador.

# Escenario
## Traps
Las clases de Traps:
* FireTrap
* TaserTrap
* SpikeTrap
Se encargan de activar las animaciones de las trampas y su respectivo sonido, además si se detecta la colisión del jugador con la trampa se envían parámetros a la clase Jugador para que se le quite vida o muera.

## Nivel Finalizado

Cuando el jugador consigue los 3 cofres de un piso el nivel se considera completado y se abre la puerta para que el jugador pueda pasar a la siguiente zona.


