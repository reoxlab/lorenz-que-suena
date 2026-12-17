# Serie «La física suena» — SPEC (interno)

Aprobada por Francisco 2026-12-15 (reel compartido esa noche).
Referencia interna únicamente: reel https://www.instagram.com/reel/DfH2tEYj1py/
(física sonificada: altura de curva = tono, púlsar, doble rendija,
duplicación de periodo, atractor de Lorenz, traza tipo osciloscopio).
Sin leyenda de crédito pública; sistemas, simulaciones, mapeos sonoros y
síntesis propios, sin copiar funciones ni música del autor.

Distinta de «Una función, un instrumento» (18–19 may 2027, familias de
funciones como instrumentos) y de `ecuaciones-que-suenan` (17 may 2027):
aquí **un sistema físico real simulado por nosotros se sonifica**; la
altura de la curva/variable simulada manda en el tono, como un voltaje en
un osciloscopio, y el sonido es consecuencia de la física, no una melodía
compuesta encima.

## Molde común (7 vídeos, 45 s, 1080×1920, 30 fps, marca Reox Lab)

- Gancho 0–3 s: el sistema suena antes de explicarse; pregunta con promesa
  («¿Cómo suena un púlsar de verdad?»).
- Simulación en movimiento llenando el 9:16, logo v2 en cabecera, traza
  tipo osciloscopio de la variable sonificada sincronizada con el audio.
- Una cifra medida por plano, de la simulación y verificada en el WAV
  final (FFT/conteo de eventos), no solo de la fórmula.
- Contraste con bucle abierto breve que el contraste cumple; fragmento de
  código breve a mitad (1–6 líneas), archivo completo en repo.
- Síntesis propia por código en Magi (Python/NumPy/SciPy), −14 LUFS; el
  sonido del sistema es la música (sin tema CC0 encima que lo tape).
  Herramientas citadas en pantalla. Tarjeta de suscripción solo al final.
- Todo en español y sistema métrico. 5 redes sincronizadas 19:00 CST +
  TikTok en tanda; textos por aprobar antes de programar.

## Los 7

| # | Fecha 19:00 CST | Slug | Sistema → sonido | Cifra a medir |
|---|---|---|---|---|
| 1/7 | mié 19 may 2027 16:00 | pulsar-que-suena | Púlsar simulado: haz que barre como faro, cada pulso = golpe; al acelerar la rotación el ritmo se vuelve tono | periodo entre pulsos medido en el WAV y frecuencia resultante al cruzar ~20 Hz (ritmo → tono) |
| 2/7 | jue 20 may 2027 09:00 | doble-rendija-suena | Doble rendija: patrón de interferencia recorrido como altura = tono; donde hay franja oscura, silencio | separación entre franjas Δy = λL/d medida en la simulación y nº de silencios por barrido |
| 3/7 | jue 20 may 2027 13:00 | lorenz-que-suena | Atractor de Lorenz (σ=10, ρ=28, β=8/3): la coordenada z manda en el tono, cada cambio de lóbulo se escucha | exponente de Lyapunov medido (≈0,9 por unidad de tiempo) y tiempo medio entre cambios de lóbulo |
| 4/7 | jue 20 may 2027 16:00 | pendulo-doble-suena | Péndulo doble caótico: ángulo del segundo brazo = tono; dos copias casi iguales divergen y desafinan | tiempo de divergencia medido con Δθ₀=10⁻⁶ rad hasta separarse 1 rad |
| 5/7 | jue 20 may 2027 19:00 | kepler-que-suena | Órbita kepleriana excéntrica: velocidad orbital = tono, el perihelio «grita» y el afelio susurra | razón de velocidades perihelio/afelio medida contra (1+e)/(1−e) y periodo contra la 3.ª ley de Kepler |
| 6/7 | vie 21 may 2027 09:00 | cuerda-que-suena | Onda estacionaria en cuerda fija: se suman armónicos uno a uno y la cuerda «aprende» su timbre | frecuencias f, 2f, 3f… medidas por FFT del WAV (±1 Hz) y nodo/antinodo contados en pantalla |
| 7/7 | vie 21 may 2027 16:00 | duplicacion-periodo-suena | Mapa logístico x→rx(1−x): al subir r el ritmo se duplica (1, 2, 4, 8…) hasta el caos sonoro, clímax de la serie | valores de r de cada duplicación medidos en la simulación (3; 3,449; 3,544; 3,564…) y razón de Feigenbaum estimada |

Cierre de serie (7/7): montaje de las 7 firmas sonoras en 7 s + pregunta
«¿Qué sistema falta?». Palabra clave opcional para automatización de
comentarios en la tarjeta final.

## Construcción (cuando toque, no ahora)

Un repo por vídeo (Gitea privado + GitHub público, dev), tests de la
simulación y de la síntesis (cifra del WAV dentro de tolerancia de la
teórica), render en Magi, verificación de fotogramas y de audio antes de
crons. Agendado-con-SPEC: sin construir ni publicar todavía.
