---
name: papers-a-video
description: Úsala cuando el usuario quiera convertir un artículo científico, un paper de arXiv, un PDF técnico, una norma o un capítulo en videos explicativos animados (estilo pizarra matemática, con Manim y voz), o en una página que se lee por secciones con los videos incrustados. Lee el documento, elige los conceptos que vale la pena animar, arma el guion, genera el código Manim y lo pasa por 4 revisiones (sintaxis, encuadre, narración y ejecución) antes de renderizar. Todo gratis: Claude escribe, Manim anima, la voz es local o gratuita.
---

# Papers a video

Convierte un documento técnico en videos cortos que explican sus ideas clave. Flujo inspirado en arXivisual (github.com/rajshah6/arXivisual), escrito desde cero: no usa su código ni servicios de pago.

Si el proyecto tiene reglas propias (voz oficial, GPU, auditoría de videos, formatos de entrega, marca), mandan esas. Para dudas de Manim, apoyarse en la skill `ecc:manim-video` si está instalada.

## 1. Leer (ingesta)

- arXiv: con el ID (`2303.08774`) bajar `https://arxiv.org/pdf/<id>`; si la red lo bloquea, pedir el PDF.
- PDF: `pdftotext -layout archivo.pdf -` o la skill `pdf`. Fórmulas: conservar el LaTeX si viene en la fuente (`https://arxiv.org/e-print/<id>`).
- Partir en secciones (título, texto, ecuaciones, figuras). Guardar en `trabajo/<id>/secciones.md`.

## 2. Analizar

Por sección, elegir de 0 a 2 conceptos que **ganan al moverse**: un proceso por pasos, una ecuación que se construye, una comparación, una arquitectura, una curva que crece, un antes y después. Saltar lo que es solo texto, agradecimientos o trabajo relacionado. Máximo 6 conceptos por documento salvo que pidan más.

Mostrar la lista al usuario (concepto, sección, por qué se anima) antes de seguir si el documento es largo.

## 3. Guion (storyboard)

Por concepto, un guion de 30 a 90 s en tiempos (*beats*). Cada beat = una frase de narración (máx. ~25 palabras, en el idioma del usuario, para su público) + lo que pasa en pantalla. Reglas:
- Lo que se dice es lo que se ve en ese momento.
- Nada que el documento no diga; las cifras, tal como vienen y con la sección o tabla de donde salen.
- Un concepto por video; cerrar con una frase que resuma.

Guardar en `trabajo/<id>/guiones/<concepto>.md`.

## 4. Generar el código Manim

Manim Community (`pip install manim`, gratis; en Windows trae todo; en Linux antes `apt-get install libpango1.0-dev` y Python 3.12 si 3.13 no compila `manimpango`). Si `MathTex` hace falta, instalar LaTeX (MiKTeX o TeX Live). Una `Scene` por concepto en `trabajo/<id>/escenas/<concepto>.py`.
- Cada beat: animaciones con `run_time` que sumen la duración de su narración.
- Texto con `Text` (fuente legible, tamaño ≥ 28); fórmulas con `MathTex` solo si hay LaTeX instalado, si no `Text`.
- Colores con contraste sobre el fondo; máximo 3 colores de acento.
- Llamar `revisar_encuadre(self)` al final de cada beat (ver 5.2).

**Voz** (elegir la primera que aplique):
1. La voz del proyecto si existe (p. ej. la voz clonada del profe): generar un WAV por beat, medir su duración y usar `self.add_sound(wav)` + animaciones de esa duración.
2. `manim-voiceover` con `GTTSService` (gratis, necesita internet).
3. Sin voz: subtítulos en pantalla y `self.wait()`.

## 5. Las 4 revisiones (antes de entregar)

Si una falla, corregir con el error exacto y repetir. Máximo 3 vueltas por escena; si sigue fallando, simplificar la escena y decirlo.

1. **Sintaxis:** `python -m py_compile escena.py`.
2. **Encuadre:** nada se sale del cuadro. Pegar en la escena:
   ```python
   from manim import config
   def revisar_encuadre(scene, margen=0.2):
       w, h = config.frame_width / 2 - margen, config.frame_height / 2 - margen
       for m in scene.mobjects:
           if m.get_left()[0] < -w or m.get_right()[0] > w or m.get_bottom()[1] < -h or m.get_top()[1] > h:
               raise ValueError(f"Fuera de cuadro: {type(m).__name__}")
   ```
   Lo que se encime con otra cosa se ve en los cuadros de la revisión 4.
3. **Narración:** releer el guion contra el documento: cada afirmación tiene respaldo, cada frase cabe en su beat, nada inventado, el tono es el del proyecto.
4. **Ejecución:** `manim -ql escena.py Clase` termina sin error; revisar 2 o 3 cuadros (`-s` guarda el último) para ver que se lee y que nada se encima.

## 6. Renderizar y entregar

- Final: `manim -qh` (1080p). Vertical para redes: `-r 1080,1920`. Si el proyecto pide GPU o un códec, reencodar con ffmpeg como diga el proyecto (Manim dibuja con Cairo en la CPU).
- Entregar: un MP4 por concepto + `trabajo/<id>/fuentes.md` con el documento citado (APA 7).
- Opcional, si piden "leerlo como página": una página que muestra el documento por secciones (resumen corto, fórmulas con KaTeX) con cada video en su sección; publicarla como artefacto.
- Decir al final qué se revisó, qué no y cuánto dura cada video.
