# Atajos y Maschine Mikro

## Teclado

Los 16 pads siguen la forma de la Mikro, con el pad 1 abajo a la izquierda:

```
 1  2  3  4      →  pads 13 14 15 16
 Q  W  E  R      →  pads  9 10 11 12
 A  S  D  F      →  pads  5  6  7  8
 Z  X  C  V      →  pads  1  2  3  4
```

| Tecla | Hace |
|---|---|
| **Espacio** | Play / pausa. Durante una grabación **en cortes**, la termina. |
| **Ctrl + Z** | Deshacer |
| **Ctrl + Shift + Z** | Rehacer |
| **Esc** | Salir del banco de cortes de un pad, o cerrar el secuenciador grande |
| **Suprimir** | Borrar las notas elegidas en el secuenciador |
| **Enter** | Tocar el pad que tiene el foco |

Las teclas no tocan pads mientras escribes en un campo de texto o de número.

## Maschine Mikro MK3

### Conectar

1. Conecta la Mikro por USB y ponla en **modo MIDI**.
2. Cierra el programa Maschine si lo tienes abierto.
3. Abre MonkeyMilk en Chrome. Si ya diste permiso de MIDI alguna vez, se conecta sola. Si no, pulsa **Conectar Mikro** y acepta el permiso.
4. Arriba debe decir **Conectada: Maschine Mikro MK3**. Cuando llega una señal, ese letrero muestra qué fue (por ejemplo "Llega MIDI: nota 36"), y así sabes que la Mikro está mandando.

### Pads en su sitio

Por defecto, la nota 36 es el pad 1 y las siguientes van en orden. Si los pads salen cambiados, usa **Calibrar pads**: toca los 16 pads de la Mikro del 1 al 16 y quedan guardados.

Para asignar un pad suelto: elige el pad en pantalla, pulsa **Pad de la Mikro** y toca el pad físico.

### Perillas

Mueve cualquier control de la pantalla, pulsa **Perilla de la Mikro** y gira una perilla. Desde ahí esa perilla mueve ese control. Los movimientos se pueden grabar como automatización.

### Botón para terminar la grabación en cortes

Se enseña una sola vez y queda guardado en este navegador:

1. Haz clic en el letrero de la Mikro, arriba.
2. Elige **Elegir el botón que termina los cortes (Stop)**.
3. Pulsa **Stop** (o el botón que quieras) en la Mikro. Aparece *Listo*.

Si ese botón no manda nada en modo MIDI, el letrero no cambia. En ese caso prueba con otro botón.

### Menú de la Mikro

Clic en el letrero de la Mikro (o clic derecho en **Conectar Mikro**):

- **Luces RGB con el color de cada pad** (experimental, por WebHID)
- **Calibrar pads**
- **Elegir / Cambiar el botón que termina los cortes**
- **Olvidar el botón de terminar cortes**
- **Olvidar perillas asignadas**
- **Olvidar la calibración de pads**
