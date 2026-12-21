<p align="center"><img src="logo.png" width="180" alt="MonkeyMilk"></p>

<h1 align="center">MonkeyMilk</h1>

<p align="center">Sampler de audio y video para hacer canciones con visuales, tocado con 16 pads.<br>
Por <b>Salvatoros</b>.</p>

<p align="center"><a href="https://salvatoros.github.io/MonkeyMilk/"><b>Abrir MonkeyMilk</b></a> · <a href="docs/MANUAL.md">Manual</a> · <a href="docs/ATAJOS.md">Atajos y Mikro</a> · <a href="CHANGELOG.md">Cambios</a> · <a href="CREDITS.md">Créditos</a></p>

![MonkeyMilk tocando un clip de video con la batería en reggaetón](docs/img/principal.png)

## Qué es

MonkeyMilk es un sampler como una MPC o una Maschine, pero más simple, y que además samplea **video**. Cada pad guarda un clip de audio o de video. Al tocarlo suena y su imagen sale en el escenario con efectos al estilo VJ. Con el secuenciador y la canción de patrones se arma un tema completo, y se exporta como video o como WAV.

Funciona entero en el navegador. Es un solo archivo (`index.html`), sin servidor y sin instalar nada. Está hecho para tocarse con una **Native Instruments Maschine Mikro MK3**, pero también funciona con el teclado y el ratón.

## Lo principal

| | |
|---|---|
| **16 pads + 8 de batería** | Cada pad guarda audio o video, con recorte, tono, volumen, paneo, reversa, loop, mantener, arpegio y efectos propios. La batería trae sus propios sonidos y sets. |
| **Samplear de YouTube** | *YouTube aquí* abre el video dentro del programa y graba solo la imagen, sin los títulos ni los botones de YouTube. Puedes grabar un pad mientras lo mantienes pulsado, o grabar **en cortes** como en una MPC: el video sigue sonando y cada pad que tocas marca un corte. |
| **Cortador** | Corta por golpes o en partes iguales. Mientras arrastras el inicio o el final oyes lo que queda. Los cortes se guardan dentro del pad o se reparten en los pads siguientes. |
| **Secuenciador** | 16 patrones (A–P), hasta 4 compases, compases 4/4, 3/4, 6/8, 2/4 y 2/2. Tiene piano roll con teclas, duración, acordes, repeticiones, swing, ajuste a la rejilla y automatización de perillas. |
| **Canción** | Encadena patrones y exporta el tema como video (WebM/MP4) o como audio WAV. |
| **Ritmos listos** | Más de 40 estilos: rock, pop, house, techno, trap, reggaetón, dembow, salsa, son, cumbia, merengue, bachata, samba, bossa nova y más. |
| **Visuales** | 12 estilos de imagen (Trama, Contornos, ASCII, Ondas, Cromo líquido, Partículas, Infinito, Aura de colores, Periódico, Reacción…) y efectos que reaccionan al audio: glitch, RGB, espejo, pixel, feedback, color, glow, *Codificado* y *Sin fondo*. |
| **Separar con IA** | Separa voz, batería, bajo y otros (HT‑Demucs) dentro del navegador. Cada stem queda en un pad y sigue mostrando la imagen del video original. |
| **Armonía** | Sugiere acordes y melodías en la tonalidad de tus clips. El tempo de cada clip se mide escuchando sus golpes, y se ajusta al del proyecto sin cambiar el tono. |
| **Créditos** | Lleva la cuenta de cada video de YouTube que sampleas, con autor, enlace y minuto, listo para copiar al publicar. |

## Cómo empezar

1. Abre **https://salvatoros.github.io/MonkeyMilk/** en **Chrome de escritorio**.
2. Conecta la Mikro en modo MIDI. Si Chrome ya dio permiso de MIDI, se conecta sola; si no, pulsa **Conectar Mikro**.
3. Carga un clip en un pad (**Cargar clip**, arrastrar un archivo, o **YouTube aquí**) y tócalo.
4. Pon un ritmo en **Batería → Ritmos listos**, dale a **▶** y graba con **●**.

La guía completa está en el [manual](docs/MANUAL.md).

## Requisitos

- **Chrome o Edge de escritorio**, actualizados. Web MIDI, la captura de pestaña con recorte y WebGL funcionan mejor ahí.
- La página tiene que abrirse por **https** (GitHub Pages ya lo hace) para que funcionen la Mikro y la captura.
- Para separar con IA, la primera vez se bajan unos **166 MB** del modelo; después quedan guardados en el navegador.

## Dónde se guardan las cosas

Los proyectos y los clips se guardan **en el navegador de quien lo usa** (IndexedDB y localStorage), no en este repositorio ni en ningún servidor. Hay autoguardado. Para pasar un proyecto a otra computadora usa **Bajar** (descarga un archivo `.golpe` con todo) y **Subir** en la otra.

Si borras los datos del sitio en Chrome, se borran los proyectos. Baja una copia de los importantes.

## Estructura del repositorio

```
index.html        el programa completo (HTML, CSS y JavaScript en un archivo)
logo.png          logo e ícono
docs/MANUAL.md    guía de uso
docs/ATAJOS.md    teclado y Maschine Mikro
docs/img/         capturas
CHANGELOG.md      historial de cambios
CREDITS.md        créditos y componentes de terceros
```

## Publicarlo

GitHub → **Settings → Pages** → *Deploy from a branch* → rama `main`, carpeta `/ (root)`. Queda en `https://salvatoros.github.io/MonkeyMilk/`. Cada `push` a `main` actualiza la página en un par de minutos. Después de un cambio, recarga con **Ctrl + Shift + R**.

## Uso del contenido sampleado

MonkeyMilk solo graba lo que suena en tu pestaña. Los derechos de los videos y canciones que samplees son de sus autores. Usa la lista de **Créditos** para acreditarlos, y respeta las condiciones de YouTube y las licencias de cada obra cuando publiques algo.

---

Interfaz revisada con [unslop](https://github.com/heydamir/unslop) de Damir Sokolovsky ([@heydamir](https://x.com/heydamir)), CC BY 4.0. Más en [CREDITS.md](CREDITS.md).
