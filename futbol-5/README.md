# Fútbol 5 — prototipo

Prototipo 3D de fútbol 5 vs 5 (Three.js r128, un solo archivo HTML). Cámara lateral elevada que sigue la pelota, muñecos animados por código (después se reemplazan por un modelo de Blender + Mixamo) y física arcade de pelota.

Abrí `index.html` desde un servidor web (por ejemplo `python3 -m http.server` dentro de esta carpeta) para que cargue el modelo `jugador.glb`. Si se abre como archivo suelto, el navegador bloquea la carga del modelo y se ven los muñecos armados por código. Necesita internet para cargar Three.js.

## Modelo 3D

`jugador.glb` tiene el modelo (piezas `Pajaro`, `Pelo`, `Remera`, `Pantalon`, `Medias`, `Botines`) y 16 animaciones de Mixamo: idle, run, kick, pass, slide, fall, rise, gkIdle, sidestep, diveR, diveL, catch, dropKick, throw, header, headJump. Se armó a partir de los FBX de la carpeta `Futbol/` de la rama principal. Los colores de cada pieza los pone el juego.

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

**Gambeta** (con la pelota):
- **Quiebre:** cambio brusco de dirección (más de 70°). Los rivales cercanos quedan a contrapié.
- **Amague:** quebrar y volver enseguida (menos de 0,3 s). El rival se tira para el lado falso.
- **Frenar pisando la pelota:** soltar la dirección yendo rápido.
- **Pelota larga:** soltar y volver a apretar A rápido (o doble toque del joystick). La pelota queda suelta unos metros adelante.
- **Caño:** quebrar justo cuando un rival se tira a barrer o a quitar.

**Celular:** joystick a la izquierda (al borde = sprint, doble toque = cambiar de jugador) y botones Pase y Tiro a la derecha.

## Reglas y mecánicas incluidas

- Partido de 4 minutos (el reloj marca 90'), marcador arriba.
- Comba al patear de costado (palo según hacia dónde mirás; flecha arriba/abajo justo después de patear cambia el palo).
- Arquero con IA: achica, sale a los pies, atajada en dos tiempos, estirada, se adelanta cuando la jugada está en campo rival, regla de los 6 segundos con tu arquero.
- Pelota parada: saque del medio (solo pase), saque de arco, córner, saque de banda y tiro libre.
- Falta: barrida de atrás que pega en el jugador (no en la pelota) → tiro libre.
- Cabezazo: con la pelota a la altura de la cabeza (0,95 a 2,4 m) y al alcance, Tiro cabecea al arco y Pase cabecea a un compañero; apretado antes queda guardado. Sin apretar, la pelota sigue de largo. La IA cabecea al arco atacando y despeja defendiendo.
- De primera: Pase o Tiro apretado antes de recibir se ejecuta apenas llega la pelota (toque, doble o sostenido).
- Al cambiar de jugador, el nuevo va solo hacia la pelota medio segundo antes de tomar el control.
- Equipo ordenado: al atacar uno acompaña y dos cuidan la mitad (y se desmarcan buscando la línea de pase libre); al defender uno presiona, otro marca y otro cubre. Los que están lejos de la jugada solo se reacomodan cuando su lugar cambia de verdad.

## Valores para ajustar (al principio del script)

`TIME_SCALE` (velocidad del juego), `SPEED`, `CARRY` (más lento con pelota), `CUBE`/`PR` (tamaño de los jugadores), `G` (gravedad), `POKE_OK`, `DOUBLE_TAP`, `HOLD_AT`, `AFTERTOUCH`, `PASS_ARRIVE`, `CLOCK_RATE`.
