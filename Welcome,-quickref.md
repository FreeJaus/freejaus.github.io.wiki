Por orden recomendado de lectura:

- [Contributing Code with Pull Requests](http://marlinfw.org/docs/development/getting_started_pull_requests.html): una muy didáctica información sobre cómo contribuir/colaborar en GitHub. El ejemplo es para Marlin, pero se puede aplicar a cualquier repositorio.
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
- [MiniDeskBot](https://github.com/FreeJaus/ardupi/blob/master/_hugo/content/notebook/tfg/minideskbot.md)
- [freejaus.github.io/note](http://freejaus.github.io/note/) (las fuentes están en [github.com/FreeJaus/freejaus.github.io/tree/master/_hugo](https://github.com/FreeJaus/freejaus.github.io/tree/master/_hugo))
  - Redecentralize
  - Libre DeskBot / Pick-and-place
  - Distributed Manufacturing: maquetas didácticas impresas en 3D.
    - Industria 4.0
    - Domótica
    - Aerogeneración
    - Energía mareomotriz (tanque de olas)
    - Tren de engranajes parametrizado (caja de cambios)
    - Levitación magnética:
      - http://www.rentec.in/mlkit.html
      - http://www.arttec.net/Levitation/index.html
      - [Diy ups levitación magnética equipo de enseñanza aprendizaje kit de suspensión suspensión magnética](https://es.aliexpress.com/store/product/DIY-UPS-magnetic-levitation-teaching-equipment-learning-kit-suspension-magnetic-suspension/815142_32812396107.html?ws_ab_test=searchweb0_0,searchweb201602_1_10065_10344_10068_10547_10342_10343_10340_10548_10341_10084_10083_10618_10307_10301_10303_10313_10059_5722311_10184_10534_100031_10103_441_10624_442_10623_10622_10621_10620_10142,searchweb201603_25,ppcSwitch_2&algo_expid=6ba68139-b875-437b-ae7b-95935b8af88d-4&algo_pvid=6ba68139-b875-437b-ae7b-95935b8af88d&priceBeautifyAB=0)
    - Filament factory
      - http://www.instructables.com/id/Build-your-own-3d-printing-filament-factory-Filame/
      - Filafab
        - http://d3dinnovations.com/filafab/
      - Felfil
        - https://www.kickstarter.com/projects/948513712/felfil-evo-a-filament-extruder-for-3d-printers-mad
        - https://felfil.com/shop
        - https://github.com/CollettivoCocomeri/Felfil-Evo
    - Multi-filament printing
      - https://www.mosaicmanufacturing.com/blogs/news/multi-material-printing-with-palette-plus
  - Driving Motors
    - Control/regulación: balancin, ballbeam, péndulo invertido...
    - BLDC (potencia)
  - Embedded GNU/Linux
  - NFC/RFID
  - FJKB: Libre DIY Mechanical Keyboard
- ECG, iotpower...
- Soldadura de componentes SMD por reflow con un grill, una sonda y un arduino.
  - https://www.youtube.com/watch?v=JA-vi2iQ5vA
  - https://www.youtube.com/watch?v=rZyP5G4Wfm0
  - https://github.com/kalanda/arduino-reflow-oven-controller
  - https://github.com/0xPIT/reflowOvenController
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
