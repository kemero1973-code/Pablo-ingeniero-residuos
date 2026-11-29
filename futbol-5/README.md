# Fútbol 5 — prototipo

Prototipo 3D de fútbol 5 vs 5 (Three.js r128, un solo archivo HTML). Cámara lateral elevada que sigue la pelota, muñecos animados por código (después se reemplazan por un modelo de Blender + Mixamo) y física arcade de pelota.

Abrí `index.html` en el navegador (necesita internet para cargar Three.js desde cdnjs).

## Controles

**Teclado** (hacé clic en la cancha primero)

| Tecla | Acción |
|---|---|
| Flechas | Moverse |
| A (mantener) | Sprint |
| S | Pase: toque = corto · doble = por el aire · sostenido = filtrado. Sin pelota: quite/presión cerca de un rival, o cambiar de jugador |
| D | Tiro: toque = a colocar · doble = globo · sostenido = pelotazo. Sin pelota: de primera si te llega un pase, o barrida cerca de un rival |
| Q | Cambiar de jugador |

Shift, Espacio/J y K siguen funcionando como alternativa.

**Gambeta:** con la pelota, un cambio brusco de dirección (más de 70°) hace un quiebre: giro instantáneo con impulso y los rivales cercanos quedan a contrapié medio segundo.

**Celular:** joystick a la izquierda (al borde = sprint, doble toque = cambiar de jugador) y botones Pase y Tiro a la derecha.

## Reglas y mecánicas incluidas

- Partido de 2 minutos (el reloj marca 90'), marcador arriba.
- Comba al patear de costado (palo según hacia dónde mirás; flecha arriba/abajo justo después de patear cambia el palo).
- Arquero con IA: achica, sale a los pies, atajada en dos tiempos, estirada, se adelanta cuando la jugada está en campo rival, regla de los 6 segundos con tu arquero.
- Pelota parada: saque del medio (solo pase), saque de arco, córner y saque de banda.
- Equipo ordenado: al atacar uno acompaña y dos cuidan la mitad; al defender uno presiona, otro marca y otro cubre.

## Valores para ajustar (al principio del script)

`TIME_SCALE` (velocidad del juego), `SPEED`, `CARRY` (más lento con pelota), `CUBE`/`PR` (tamaño de los jugadores), `G` (gravedad), `POKE_OK`, `DOUBLE_TAP`, `HOLD_AT`, `AFTERTOUCH`, `PASS_ARRIVE`, `CLOCK_RATE`.
