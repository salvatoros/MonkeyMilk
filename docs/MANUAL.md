# Manual de MonkeyMilk

Guía de uso, de arriba abajo. Para el teclado y la Mikro mira [ATAJOS.md](ATAJOS.md).

- [1. La pantalla](#1-la-pantalla)
- [2. Proyectos](#2-proyectos)
- [3. Cargar clips en los pads](#3-cargar-clips-en-los-pads)
- [4. Samplear de YouTube](#4-samplear-de-youtube)
- [5. El panel del pad](#5-el-panel-del-pad)
- [6. Cortar un clip](#6-cortar-un-clip)
- [7. Batería y ritmos](#7-batería-y-ritmos)
- [8. Secuenciador y piano roll](#8-secuenciador-y-piano-roll)
- [9. Patrones y canción](#9-patrones-y-canción)
- [10. Tempo y tono](#10-tempo-y-tono)
- [11. Acordes y melodías sugeridas](#11-acordes-y-melodías-sugeridas)
- [12. Separar con IA](#12-separar-con-ia)
- [13. Visuales y efectos](#13-visuales-y-efectos)
- [14. Exportar](#14-exportar)
- [15. Créditos de lo sampleado](#15-créditos-de-lo-sampleado)
- [16. Problemas comunes](#16-problemas-comunes)

---

## 1. La pantalla

- **Barra de arriba:** transporte (▶, ■, ● grabar), BPM, Tap, compás, Swing, Metro(nomo), los patrones A–P, DJ, *Cambio a tiempo*, el medidor de carga y el volumen general. Debajo están el nombre del proyecto, Guardar, la lista de proyectos, Nuevo, Bajar, Archivo, Subir, el estado del autoguardado, el estado de la Mikro, Calibrar pads, Escenario y Deshacer/Rehacer.
- **Izquierda:** el escenario (la imagen que se ve), el estilo visual y los efectos de video y audio.
- **Centro:** los 16 pads, la batería (8 pads) y los patrones.
- **Derecha:** el panel del pad elegido, con las pestañas **Clip**, **Tocar** y **Efectos**.
- **Biblioteca:** la pestaña lateral de la izquierda. Tiene clips del proyecto, sonidos y kits; se arrastran a los pads.

Cuando todo está en pausa y no suena nada, el escenario muestra el logo.

## 2. Proyectos

- **Guardar** guarda el proyecto con su nombre en este navegador. Además hay **autoguardado** continuo: al recargar vuelves donde estabas, incluido el último patrón y el pad elegido.
- **Nuevo** empieza de cero. La lista desplegable abre los proyectos guardados.
- **Bajar** descarga un archivo `.golpe` con todo dentro, clips incluidos. **Subir** lo abre.
- **Archivo** vincula un archivo de tu disco (por ejemplo dentro de Google Drive u OneDrive), y cada Guardar lo actualiza.

## 3. Cargar clips en los pads

Elige un pad y, en la pestaña **Clip**, sección *Origen*:

- **Cargar clip:** MP4, WebM, MOV, MP3, WAV… También puedes arrastrar el archivo encima del pad.
- **Sonidos:** sinte incorporado y sonidos de la librería.
- **Clips usados:** cualquier clip que ya pasó por el proyecto, incluido el original completo de un clip recortado.
- **Cámara:** la cámara en vivo como si fuera un clip.

En los patrones **B a P**, lo que cargues o cambies en un pad queda solo en ese patrón. El patrón **A** es la base que comparten todos. El botón **Solo en X** muestra si el pad tiene su propia versión en el patrón actual.

## 4. Samplear de YouTube

![Ventana YouTube aquí](img/youtube-aqui.png)

Pulsa **YouTube aquí**, pega el link y pulsa **Abrir**. Mueve el video con los controles de abajo (▶ y la barra).

La ventana esconde el título, el canal, los botones y el logo de YouTube, así que en la grabación solo queda el video. **Recortar** te deja elegir un recuadro más pequeño. Doble clic en el video vuelve al video entero.

Hay dos formas de grabar:

**Grabar un pad.** Pulsa **Grabar este video** y en el aviso de Chrome elige *esta pestaña* con el audio activado. Luego mantén pulsado un pad: el video arranca solo y se guarda en ese pad al soltar.

**Grabar en cortes (como una MPC).**
1. Elige el pad donde se va a guardar todo.
2. Pon el video donde quieres empezar y pulsa **En cortes**.
3. El video suena seguido. Cada pad que tocas marca dónde empieza **su** corte: el pad 1 es el corte 1, el pad 4 el corte 4. Cada corte dura hasta que tocas el siguiente pad.
4. Termina con la **barra espaciadora**, con el botón Stop de la Mikro (ver [ATAJOS.md](ATAJOS.md)) o con **Terminar**. El último corte acaba en ese momento.
5. Toca el pad y se abre con tus cortes en las posiciones donde los marcaste.

Si tocas el mismo pad dos veces, se queda con la última. Mientras grabas en cortes, los pads no suenan: solo marcan.

Al empezar a grabar, el video arranca casi 2 segundos antes del punto elegido. Así no se graba el ícono de pausa que pone YouTube al dar play.

El audio se graba tal cual, en estéreo y a 320 kbps, sin la cancelación de eco ni la supresión de ruido que Chrome aplica a las llamadas.

**Grabar de pestaña** sirve para cualquier otra pestaña, no solo YouTube.

## 5. El panel del pad

**Clip**
- *Al tocar:* **Mantener** (suena mientras lo pulsas), **Loop**, **Mute**, **Solo**.
- *Imagen y sonido:* **Mueve video** (si el pad muestra su imagen; los pads de batería vienen apagados), **Sin sonido**, **Sin imagen** y **Sidechain** (este pad baja el volumen de lo demás al sonar).
- *Patrón y Mikro:* **Solo en X**, **Pad de la Mikro** (asignar un pad físico) y **Perilla de la Mikro** (asignar una perilla a cualquier control).
- *Herramientas:* **Cortar**, **Separar IA**, **Diagnóstico** y **Vaciar**. Con un pad que tiene cortes aparecen también **Cortes al azar**, con su intensidad, y **Quitar cortes**.
- Nombre, volumen, inicio y fin.

**Tocar:** tono, BPM del clip y **Ajustar al tempo**, reversa, paneo, arpegio (acordes y escalas, dirección), gate y duración de nota.

**Efectos:** efectos de audio y de video solo para este pad, y su estilo visual propio.

## 6. Cortar un clip

**Cortar** abre la onda del clip.

- **Por golpes** pone cortes en los ataques del sonido; la **Sensibilidad** decide cuántos. **Partes iguales** reparte la cantidad que elijas.
- Las **líneas verdes** son los cortes: arrástralas para moverlas, toca la onda para poner una y toca una línea para quitarla.
- Los **bordes blancos** recortan el inicio y el final.
- **Mientras arrastras oyes lo que queda:** el inicio suena hacia adelante y el final suena lo que queda justo antes. Si el clip es un video en pausa, la imagen salta a ese punto.

Luego elige qué hacer:
- **Guardar dentro del pad:** los cortes quedan como pads internos. Al tocar el pad se abre su banco y el pad 16 es *Salir*.
- **Solo recortar:** el pad suena solo el tramo elegido.
- **Repartir en pads:** cada corte va a un pad seguido.

En los videos grabados, al recortar se vuelve a grabar solo el tramo elegido, para que la imagen empiece donde cortaste. Aparece "Preparando la imagen del recorte…". El clip completo queda en *Clips usados*.

## 7. Batería y ritmos

La batería tiene 8 pads propios (Bombo, Caja, Hat, Hat abierto, Palma, Tom, Bajo, Acorde) con varios sets (**Cambiar set…**).

**Ritmos listos** escribe un patrón entero y carga el set que le va si los pads están libres. Hay más de 40 estilos: rock, pop, balada, disco, house, techno, electro, boom bap, lo‑fi, trap, funk, breakbeat, drum and bass, reggae, afrobeat, reggaetón, dembow, perreo, moombahton, dancehall, milonga, salsa, son (clave 3‑2 y 2‑3), mambo, cha‑cha‑chá, guaguancó, timba, merengue, bachata, cumbia, vallenato, champeta, calipso, plena, bomba, bossa nova, samba, baião…

## 8. Secuenciador y piano roll

![Secuenciador](img/secuenciador.png)

Abre el secuenciador grande con **Abrir secuenciador**.

- Clic en una celda vacía pone una nota. Arrastra al ponerla, o arrastra su borde derecho, para alargarla. Arrastra una nota para moverla y haz clic en ella para quitarla.
- **Rejilla**, **Ajustar a la rejilla**, **Acorde**, **Repetir** (redobles), **Variar** y **Zoom**.
- **Carril:** debajo de las notas se edita la **fuerza** de cada nota o la automatización de una perilla.
- **Piano roll** abre el teclado del pad elegido: cada fila es una nota, para escribir bajos y melodías. La nota original del pad se marca en verde.
- Clic derecho y arrastrar selecciona varias notas, que se mueven juntas y se borran con Suprimir.
- **Ver todos los pads** muestra todas las filas a la vez.

Con ● grabas en vivo lo que tocas encima de lo que suena, cuantizado si está activado el ajuste a la rejilla.

## 9. Patrones y canción

- Hay 16 patrones, **A a P**. Las flechas de la barra de arriba pasan de página. Doble clic en un patrón le pone nombre. Al pasar el ratón ves cómo es.
- **Duplicar** copia el patrón actual. **Borrar** lo vacía.
- **Compases:** 1, 2 o 4 por patrón.
- **Cambio a tiempo:** si está encendido, el cambio de patrón espera al final del compás.
- **Canción:** enciéndela con **Canción**; **Añadir** e **Insertar** ponen patrones en orden; se arrastran para reordenarlos. Con la canción encendida, ▶ la toca entera.

## 10. Tempo y tono

- **BPM**, **Tap** (marca el tempo con golpes) y **Swing**.
- Cada clip tiene su **BPM del clip**, medido al cargarlo escuchando sus golpes. Si no te convence, escríbelo a mano.
- **Ajustar al tempo** hace que el clip vaya al tempo del proyecto **sin cambiar el tono**. Debajo dice a qué velocidad va, por ejemplo "va a ×1.15, mismo tono".
- El **tono** sube o baja en semitonos.
- Para que un loop entre a tiempo, el **inicio** tiene que caer en un golpe. Muévelo con el cortador mientras escuchas.

### Voz a notas

Como el *Pitch to MIDI* de la MPC: en la pestaña **Tocar**, **Voz a notas** abre **MonkeyPitch**. Canta, silba o toca la guitarra por el micrófono o la interfaz de audio, y el pad elegido suena siguiendo tus notas, una a la vez.

- Elige la **entrada** arriba. El botón redondo enciende o apaga la escucha.
- La pantalla muestra la nota, los Hz y cuánto estás desafinado.
- **Sensible** decide desde qué volumen escucha. **Estable** espera un poco antes de cambiar de nota, para que no salte. **Octava** sube o baja todo. **Volumen** deja oír la entrada en la mezcla.
- Con **●** grabando y el proyecto sonando, cada nota queda escrita en el piano roll del pad, con su tono y su largo.

## 11. Acordes y melodías sugeridas

En el pad elegido, el menú **Sugerir que pegue…** escribe una **Melodía**, **Acordes** o un **Bajo** que pegan con lo que ya suena. Analiza las notas del patrón y, si hay clips, también su sonido: la tonalidad y los acordes de cada tramo. También tienes **Acordes listos…** (progresiones conocidas) y **Acordes al azar**.

## 12. Separar con IA

**Separar IA** divide el clip en **voz, batería, bajo y otros** con HT‑Demucs, dentro del navegador, sin subir nada.

- La primera vez se bajan unos 166 MB del modelo, que quedan guardados.
- Procesa hasta 40 s por clip. Tarda unos segundos por cada tramo de 8 s.
- Cada stem va a un pad libre. Si el original es un video, el stem muestra la imagen del video al tocarlo.
- Los stems llevan el tempo del clip original.
- En los patrones B–P, los stems quedan solo en ese patrón.

## 13. Visuales y efectos

- **Estilo visual** (general y por pad): Normal, Rastreo, Trama, Contornos, ASCII, Ondas, Cromo líquido, Partículas, Infinito, Aura de colores, Periódico y Reacción. **Fuerza** controla cuánto se nota.
- **Texto** encima del video, con estilos animados, a tiempo con el sonido.
- **Al cambiar patrón:** transición de imagen.
- **Efectos de video:** Glitch, RGB, Espejo, Pixel, Feedback, Color, Glow y Codificado (como un canal de cable bloqueado), más *Sin fondo* por pad. El botón **Audio** hace que el efecto se mueva con el volumen de lo que suena.
- **Efectos de audio** (generales y por pad), inspirados en los que trae FL Studio: Filtro, Delay (las repeticiones pierden agudos), Reverb (estéreo con pre‑retardo), Distorsión, **Pasa altos**, **Graves**, **Brillo**, **Bits**, **Compresor**, **Chorus**, **Phaser**, **Auto‑pan** (a tiempo con el tema) y **Estéreo**. Por pad también hay Flanger, Gater y Sidechain. Los presets incluyen Radio vieja, Ancho y brillante, Bombeo, Avión y Cassette.
- **Encuadrar** mueve y acerca el video del pad elegido: arrastra, usa la rueda, y doble clic para centrar. El formato del video puede ser 16:9, 9:16 (móvil), 1:1 o 4:5.
- **Escenario** abre una ventana solo con la imagen, para un proyector o una segunda pantalla.

### Tambores venezolanos

**Tambores**, en la barra de arriba, abre **MonkeyTambó**, un motor de percusión aparte con su propia ventana. Trae 10 ritmos de tambor de la costa: Cumboto, Quichimba, Caraballeda, Aragüa, Veleño, San Millán, Sangueo, Tarma, Patanemo y Macizón (Perra).

- Cinco voces fabricadas en el programa: **Cumaco** (el grave), **Tapao** (golpe seco), **Repique** (el agudo), **Palos** (en la madera) y **Maracas**.
- **Con el proyecto** suena con el Play y al tempo del proyecto. Si lo apagas, ▶ lo toca solo, a su **tempo propio**.
- Toca una celda para poner un golpe y otra vez para acentuarlo; una tercera lo quita. **M** silencia una voz y **Original** devuelve el ritmo como venía.
- **Sabor** corre un poco las notas de cada grupo, como cuando se toca a mano. **Humano** varía la fuerza y el tiempo. **Sala** da ambiente.
- Suena por la mezcla general, así que pasa por los efectos y el master, sale al exportar y mueve los visuales.

Los patrones se sacaron escuchando un video de estos ritmos; son una aproximación para tocar, no una transcripción exacta.

### Masterizador

**Master**, en la barra de arriba, abre **MonkeyMaster**, una ventana con cara de plugin para dejar la canción lista para publicar.

- **Escuchar y ajustar:** con la canción sonando, oye la mezcla 8 segundos, compara su balance con una curva de referencia, mide el volumen y la dinámica, pone cada perilla y luego afina el volumen durante 4 segundos más para llegar al objetivo.
- **Estilo:** Equilibrado, Fuerte · club, Cálido o Abierto · brillante. Cambia la curva de referencia y cuánto pegamento, calor y ancho se usan.
- **Volumen final:** Streaming −14 LUFS, YouTube fuerte −11, Club −9 o Suave −16.
- **Módulos:** Ecualizador (graves, medios, agudos), Pegamento (compresor de bus, cantidad y golpe), Cinta (calor), Estéreo (ancho) y Limitador (volumen y techo).
- **Pantalla:** espectro de lo que entra con la curva de referencia punteada, más los volúmenes de entrada y salida, el pico y cuánto se está comprimiendo.
- **A/B** compara con el sonido sin masterizar, el botón redondo enciende o apaga el master y **Plano** lo deja neutro.
- Queda guardado en el proyecto y también se aplica al exportar.

## 14. Exportar

En la canción, elige **Video** o **Audio WAV** y pulsa **Exportar**. Se toca la canción entera y al final se descarga el archivo. **Terminar** corta antes.

## 15. Créditos de lo sampleado

Cada vez que grabas de YouTube se apunta el título, el autor, el enlace y el minuto. **Créditos** abre la lista, deja añadir otros a mano y **Copiar todo** la deja lista para pegar en la descripción de tu video.

## 16. Problemas comunes

| Problema | Qué hacer |
|---|---|
| No veo los últimos cambios | Recarga con **Ctrl + Shift + R**. GitHub Pages puede tardar unos minutos. |
| Dice "Sin Mikro" | Pulsa **Conectar Mikro** una vez. Si ya diste permiso, se conecta sola al abrir. |
| Dice "Conectada" pero los pads no suenan | Pon la Mikro en modo MIDI y cierra el programa Maschine. Usa **Calibrar pads** si los pads salen cambiados de orden. |
| Al grabar de YouTube sale el título o los botones | Vuelve a grabar con la versión actual. Los clips viejos ya traen las letras dentro de la imagen. |
| El video de un pad empieza desde el principio aunque lo recortaste | Vuelve a darle a **Solo recortar**: se rehace la imagen del tramo. |
| La grabación suena "acuosa" | Vuelve a abrir la captura (**En cortes** o **Grabar este video**) para que Chrome la pida sin filtros. |
| Un clip no va a tiempo | Revisa su **BPM del clip**, enciende **Ajustar al tempo** y pon el inicio en un golpe. |
| Algo raro con un pad | **Diagnóstico** muestra su estado completo, y **Copiar** lo copia para pasarlo. |
