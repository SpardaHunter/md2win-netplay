# md2win netplay 0.1 — prototipo separado (sobre web 3.33, no la toca)

2 jugadores: el segundo mando es otra persona. Rollback con delay local
de 2 frames, predicción del input remoto y resimulación al corregirlo.
Cada uno abre su copia de la misma ROM: se compara el hash y el
anfitrión envía solo el estado inicial (217 KB troceado), nunca la ROM.

## Cómo probar
- **Local (2 pestañas):** abre el HTML en dos pestañas, misma ROM en
  ambas, una Anfitrión y otra Invitado, pulsa «Prueba local» en las dos.
- **Internet/LAN (WebRTC, señalización manual):** anfitrión pulsa
  «1. Crear código» y pasa el texto al invitado (WhatsApp, etc.);
  invitado lo pega, pulsa «2. Responder código» y devuelve su texto;
  anfitrión lo pega y pulsa «3. Aceptar respuesta». Sin cuentas ni
  servidor: STUN público de Google solo para descubrir la IP.

## Probado (2026-12-24, Chromium headless, 2 instancias, Golden Axe)
- Determinismo del núcleo: dos runs de 900 frames con mismos inputs =
  mismo hash de estado; rollback a mitad y resimulación = mismo hash.
- 2 instancias con 80 ms de latencia simulada en ambos sentidos:
  ~640 frames, rollbacks reales en ambas (2 y 1, 87 y 8 frames
  resimulados), confirmado siguiendo al frame, **desync 0** por hash
  de framebuffer cada 30 frames.
- Captura móvil 430×932 con panel y juego en marcha.

## Límites / qué falta para internet real
- Señalización manual (copiar/pegar código largo). Para sala con código
  corto hace falta un servicio gratuito con cuenta de Efren
  (Cloudflare Workers/Durable Objects, Supabase o Firebase free tier):
  no se ha creado ninguna cuenta.
- Sin TURN: con NAT estricto de algunos operadores la conexión directa
  puede fallar; TURN gratuito es limitado, de pago el fiable.
- Rendimiento: guardar estado completo (217 KB MD) cada frame cuesta;
  en la máquina compartida headless iba por debajo de 60 fps. En un
  móvil real hay que medirlo; optimización posible: estado parcial.
- Solo probado Mega Drive 2P local; no Mega-CD/32X (estados mayores,
  CD no determinista entre copias), ni reconexión, ni espectadores,
  ni chat. Audio: cada lado oye el suyo, puede desfasarse al resimular.
- Referencias ssega/rebit/vizzed: solo estudiadas como concepto
  (sala + WebRTC), sin copiar código.
