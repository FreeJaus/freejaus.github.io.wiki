Por orden recomendado de lectura:

- [Contributing Code with Pull Requests](http://marlinfw.org/docs/development/getting_started_pull_requests.html): una muy didáctica información sobre cómo contribuir/colaborar en GitHub. El ejemplo es para Marlin, pero se puede aplicar a cualquier repositorio.
- https://learngitbranching.js.org/
- [ardupi/_hugo/content/notebook/refs/env.md](https://github.com/FreeJaus/ardupi/blob/master/_hugo/content/notebook/refs/env.md).
- [The Untold History of Arduino](https://arduinohistory.github.io/)
- Para cacharrear y aprender:
  - [Arduino USB: comunicación serie (RS232, USB, TTL) y programación (sketch, bootloader, ISP...)](https://github.com/FreeJaus/ardupi/wiki/Arduino-USB:-comunicaci%C3%B3n-serie-%28RS232,-USB,-TTL%29-y-programaci%C3%B3n-%28sketch,-bootloader,-ISP...%29)
  - [ardupi/_hugo/content/tut/timers.md](https://github.com/FreeJaus/ardupi/blob/master/_hugo/content/tut/timers.md)
  - [Unbrick FTDI Fix Prolific](https://github.com/FreeJaus/ardupi/wiki/Unbrick-FTDI---Fix-Prolific)
  - [ardupi/_hugo/content/tut/com.md](https://github.com/FreeJaus/ardupi/blob/master/_hugo/content/tut/com.md)
  - En [ardupi](https://github.com/FreeJaus/ardupi) hay material de charlas y talleres que se han organizado sobre Arduino a Raspberry Pi.
  - [arduinotaldea](https://github.com/arduinotaldea/refs)
    - Acher: prototipo de sistema de control de matrices de LEDs basado en el microcontrolador Atmega48. [Trabajo monográfico de Instrumentación Electrónica]
    - PID_TimerOne: ejemplo de integración de las librerías PID y TimerOne con el modo sleep (en Arduino y Matlab/Octave).
  - [Marlin](https://github.com/FreeJaus/Marlin) es un ejemplo de proyecto de software para placas tipo Arduino que incluye un fichero `.ino` para que sea programable desde el IDE de Arduino. Pero, si nos fijamos, está vacío. En realidad, todo está escrito en C.

Un listado de [hardware (lowcost)](https://github.com/FreeJaus/ardupi/wiki/Hardware-(lowcost)) que puede adquirirse a través de Aliexpress. Unos u otros disponemos de al menos una unidad de cada uno de los productos que aparecen. Por lo que, en caso de querer utilizarlos, podríamos cederlos a FreeJaus mientras se piden respuestos.

---

Posibles proyectos para empezar/continuar/probar:

- https://sites.google.com/site/geaarduino/: listado de TFGs ofrecido por Joseba hace un par de años.
- [Persistence of vision](https://github.com/FreeJaus/ardupi/blob/master/_hugo/content/notebook/thing/pov.md)
- [Radiocontrol (RC)](https://github.com/FreeJaus/ardupi/tree/master/_hugo/content/notebook/thing/rc)
- [freejaus.github.io/note](http://freejaus.github.io/note/) (las fuentes están en [github.com/FreeJaus/freejaus.github.io/tree/master/_hugo](https://github.com/FreeJaus/freejaus.github.io/tree/master/_hugo))
  - Redecentralize
  - Distributed Manufacturing:
    - Maquetas didácticas DIY: Industria 4.0, Domótica, Aerogeneración, energía undimotriz/mareomotriz (tanque de olas), tren de engranajes parametrizado (caja de cambios), levitación magnética...
    - Machines/bots: [MiniDeskBot](https://github.com/FreeJaus/ardupi/blob/master/_hugo/content/notebook/tfg/minideskbot.md), Libre DeskBot, pick-and-place, Libre ReflowBox, PCB factory, filament factory, multi-filament printing...
  - Driving Motors
    - Control/regulación: balancin, ballbeam, péndulo invertido...
    - BLDC (potencia)
  - Embedded GNU/Linux
  - NFC/RFID
  - FJKB: Libre DIY Mechanical Keyboard
- ECG, iotpower...
- Comunicación entre dos attiny mediante NRF24
  - Presentador para PC, emulando teclado y/o ratón. Mando a distancia, joystick para juegos...
  - RC (coche, avión, barco, dron...)
  - USB inalámbrico.
  - Sensor IoT.
- Marlin
  - Joystick
  - Bootscreen LCD
  - LCD menu customizer
- Arduino UNO + 2.8 TFT portable oscilloscope
- Dispositivo/consola portátil RPi (diseño de la carcasa) para gamificación.

---

Sobre cómo generar páginas web y PDF a partir de fuentes en Markdown (md) y/o reStructuredText (rst):

- https://github.com/FreeJaus/ardupi/blob/master/_hugo/content/notebook/refs/hugo.md
- https://github.com/buildthedocs/btd
- https://github.com/FreeJaus/ardupi/blob/master/_hugo/content/notebook/refs/pandoc.md

---

En el apartado de diseño de aplicaciones web:

- [1138-4EB/InBit](https://github.com/1138-4EB/InBit): un ejemplo sobre cómo utilizar Vue.js y golang para hacer una app web que interactúe con una placa (Arduino o Icestick).
- [FreeJaus/Sparkling](https://github.com/FreeJaus/Sparkling): plantilla utilizada en la instalación de WordPress (que dejó de estar online).
- [gea-webmod/wiki](https://github.com/FreeJaus/gea-webmod/wiki) y [freejaus.github.io/wiki](https://github.com/FreeJaus/freejaus.github.io/wiki): información sobre los servicios web que teníamos desplegados (algunos en el VPS), y qué funcionalidad cumplía cada uno: github pages, wordpress, dolibarr, landing, twitter, youtube, vimeo...
- Algunas ideas en esta línea: rellenar las plantillas/formularios en markdown, encuestas desde github pages, cuenta de correo UPV/EHU, lista(s) de distribución?...

---

Plantillas, imágenes y demás material para generar carteles y otros soportes: https://github.com/FreeJaus/design

---

Contenido en Google Drive:

- Guía FreeJaus
- Plantillas
  - Grupos de Experimentación Autónoma (GEAs)
  - Solicitud/propuesta de charla
  - Encuestas
- Ejemplo solicitud ayudas
