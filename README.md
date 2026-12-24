# md2win Netplay 0.2 — flujo sala primero (sobre web 3.33, sin subir)

2 jugadores: el segundo mando es otra persona. Rollback con delay local
de 2 frames, predicción del input remoto y resimulación al corregirlo.
Cada uno selecciona su copia de la misma ROM dentro de la sala: se
compara el hash y el anfitrión envía solo el estado inicial, nunca la ROM.

## Cómo jugar
1. **Paso 1 — Sala:** uno pulsa **Crear sala** (jugador 1) y el otro
   **Unirse** (jugador 2).
2. **Paso 2 — ROM:** dentro de la sala, cada uno pulsa
   **Seleccionar ROM** y elige la misma ROM.
3. **Paso 3 — Conexión:** el anfitrión pulsa **Generar código de sala**,
   lo copia y se lo pasa al invitado; el invitado lo pega, pulsa
   **Generar respuesta** y se la devuelve; el anfitrión la pega y pulsa
   **Aceptar respuesta**. A jugar.
- **Prueba local:** dentro de la sala, desplegable «Prueba local
  (2 pestañas)»: una pestaña crea sala y la otra se une, misma ROM.

Sin cuentas ni servidor: señalización manual copiar/pegar, STUN público
de Google solo para descubrir la IP.

## Probado (2026-12-24, Chromium headless, 2 instancias, Golden Axe)
- Flujo nuevo: Crear sala/Unirse sin ROM → sala (jugador 1/2) →
  Seleccionar ROM dentro → conexión local con 80 ms simulados.
- ~460-490 frames, rollbacks reales en ambas (1 y 2; 19 y 137 frames
  resimulados), confirmado siguiendo al frame, **desync 0**.
- Capturas móvil 430×932: paso 1 y sala del anfitrión.

## Límites
Igual que 0.1: código largo manual (sala con código corto necesita
servicio gratuito con cuenta de Efren), sin TURN (NAT estricto puede
fallar), solo probado Mega Drive 2P, sin reconexión/espectadores/chat.
