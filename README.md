# Galletas Locas de la Tontuna

Hay proyectos serios y luego está esto. Una pieza bizarra y absurda firmada por la inexistente Factoría Bisturí S.L., donde la única forma de entender qué ocurre es abrir una Galleta Loca de la Tontuna.

Entra aquí: usa el enlace de GitHub Pages que aparece en **About** (o visita directamente https://eceprian.github.io/las-galletas-locas-de-la-tontuna/).

## Finalidad
Ofrecer una experiencia web estática, rápida y sin registro para echar unas risas, consultar un augurio absurdo y moverlo por ahí.

## Acciones y flujos principales
1. **Explorar y activar audio:** pulsar `#musicBtn` para alternar la música de fondo (`musica-suave.mp3`).
2. **Masacrar una galleta:** tocar o hacer clic en cualquiera de las galletas flotantes en `#skyArea` para disparar la vibración, el crujido (`crujido.mp3`) y sumar al contador global.
3. **Leer augurio y reacción:** abrir `#fortuneModal` con `galleta-abierta.png`, el texto de `augurios.txt`, acompañante visual (`unicornio.png` o `oni.png`) y sonido reactivo (`aplauso.mp3` o `pedo.mp3`).
4. **Seguir rachas:** tras 3 o más resultados seguidos del mismo signo (o al romper una racha mala de 3+ con un positivo), aparece `#streakNote` con frases rotativas en *Special Elite*.
5. **Compartir o copiar:** envío directo por **WhatsApp** (desde el modal, con la racha activa si toca, o desde la portada) y **Copiar frase** (con respaldo de portapapeles) para pegar y compartir en otras redes o apps según el dispositivo.
6. **Repetir o cerrar:** pulsar **¡Masacrar otra galleta!**, clic fuera del modal o `Escape`.

## Estructura y dependencias
- `index.html`: interfaz, animaciones, mazo sin repetición inmediata, rachas y compartición.
- `augurios.txt`: banco de frases prefijadas con `(+) ` y `(-) ` (con respaldo interno si falla la carga).
- Recursos multimedia: `titulo.png`, `titulo-movil.png`, `galletita01.png`–`galletita04.png`, `galleta-abierta.png`, `unicornio.png`, `oni.png` y MP3 asociados.
- Contadores externos: Abacus (`factoriabisturi_galletastontuna` para `visitas` y `galletas`, con respaldo en `localStorage`).

## Mantenimiento
- **Añadir frases:** edita `augurios.txt` con una frase por línea usando `(+) ` para positivos y `(-) ` para negativos.
- **Orden y equilibrio:** mantén primero el bloque completo de `(+) ` y detrás el de `(-) `, procurando generar y conservar la misma cantidad de augurios positivos y negativos.
- **Probar antes de publicar:** ábrelo con un servidor local (no solo con doble clic) para comprobar bien la carga de `augurios.txt` y los audios.
- **Publicar:** haz commit del cambio y espera a que GitHub Pages actualice.
