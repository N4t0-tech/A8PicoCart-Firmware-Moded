# A8PicoCart (UnoCart en un clon de Raspberry Pi Pico) - mod AUTORUN

Este es un fork modificado del [A8PicoCart de Robin Edwards](https://github.com/robinhedwards/A8PicoCart). Añade una función:
**AUTORUN.XEX**: si en la raíz del cartucho hay un archivo llamado `AUTORUN.XEX`, se ejecuta automáticamente al encender
en lugar de mostrar el menú. Ver [AUTORUN.XEX](#autorunxex) más abajo. Todo lo demás funciona igual que en el original.

El A8PicoCart es un multicartucho para Atari de 8 bits (XL/XE) que puedes fabricar en casa con conocimientos básicos de soldadura.
Está basado en el diseño anterior UnoCart (del autor original), pero usa un clon muy barato de Raspberry Pi Pico (2-3 £) para que el montaje sea sencillo.

Conectado a un PC por USB se comporta como un dispositivo de almacenamiento masivo, para copiar al cartucho archivos ROM/CAR/XEX y ATR.
Conectado a un Atari, esos archivos aparecen en el menú y el cartucho emula el tipo de cartucho seleccionado o
actúa como cargador de archivos XEX. También tiene un soporte (muy) limitado de archivos ATR, que permite programar algo y guardar
el trabajo en un archivo ATR.

Este repositorio contiene todo lo necesario para construir el proyecto: el firmware para grabar en el clon morado de Pico, los archivos de diseño de la PCB en KiCad y los archivos de impresión 3D para una carcasa. También está aquí el código fuente de todo, y un manual con todas las capacidades del cartucho.

Si construyes un A8PicoCart, puedes hacer una donación al autor original para apoyar este y sus futuros proyectos:

<a href="https://www.paypal.com/donate/?hosted_button_id=L92YLK2PJH4Z2" target="_blank"><img src="./images/githubbutton_pp.svg" height="30px"/></a>

<img src="./images/800xl.jpg" alt="A8PicoCart con carcasa en un 800XL" width="600">
<img src="./images/menu.jpg" alt="Menú del A8PicoCart" width="600">

## Inicio rápido

Consigue un clon morado de Raspberry Pi Pico (ver [este hilo](https://forums.raspberrypi.com/viewtopic.php?t=337976) para más detalles) y encarga una PCB con los archivos de KiCad incluidos. Hay dos diseños de PCB: el diseño XE es para usar sin carcasa, con la Pico en la cara superior. La versión XL/XE está pensada para montarse en una carcasa (aunque también se puede usar sin ella), con la Pico en la cara inferior/trasera. Con la Pico y la PCB, suelda la Pico como en las fotos de abajo, según tu versión de PCB. Para grabar el firmware, mantén pulsado BOOTSEL en la placa, conéctala por USB al PC y arrastra el firmware (archivo UF2) a la unidad que aparece. Después se volverá a montar como A8-PICOCART y podrás copiarle archivos CAR y XEX de Atari. Desmóntala, conéctala al Atari y a jugar. Opcionalmente puedes soldar un botón de reset para volver al menú.

**Nota**: este proyecto no funciona con la Raspberry Pi Pico oficial (verde). Aunque la placa oficial tiene el mismo
número de pines físicos (y por tanto encaja en la PCB), las funciones de los pines son distintas e intentar usarla
puede dañar la Pico y/o tu Atari. Los clones morados son más baratos y tienen más pines GPIO utilizables,
algo necesario para que funcione la emulación del puerto de cartucho.

**Aviso**: desconecta siempre el cartucho del PC/USB antes de enchufarlo al Atari, o podrías dañar el Atari y/o el PC. Este aviso
se aplica sobre todo a la versión XE (sin carcasa) de la PCB. La versión más reciente de la placa XL/XE hace físicamente imposible conectar el USB
con el cartucho insertado en el Atari.

<img src="./images/pcbs2.jpg" alt="Pico morada montada en las PCB" width="600">
<img src="./images/USB_mode.png" alt="Modo almacenamiento masivo USB" width="600">

## AUTORUN.XEX

Copia un archivo XEX a la **raíz** del cartucho (por USB) con el nombre `AUTORUN.XEX`. Al encender, el cartucho lo carga y lo ejecuta directamente, sin pasar por el menú.

* **Para entrar al menú**: mantén pulsado el botón de disparo del joystick al encender. Primero aparece la pregunta habitual de
  borrar la flash (contesta que no para conservar tus archivos) y después el menú, sin ejecutar AUTORUN.XEX.
* Si no existe `AUTORUN.XEX`, se muestra el menú normal.
* Si `AUTORUN.XEX` no se puede cargar, se muestra el error y se vuelve al menú.
* El nombre debe ser exactamente `AUTORUN.XEX` y el archivo debe estar en la carpeta raíz, no en una subcarpeta.

El firmware ya compilado con esta función está en `firmware/a8_pico_cart.uf2`.

## Compilar desde el código fuente

* ROM de arranque del Atari: ensambla `source/Atari Boot ROM/A8PicoCart.asm` con [MADS](https://github.com/tebe6502/Mad-Assembler) y convierte el resultado a `rom.h` con `xxd -i`.
* Firmware de la Pico: `source/Pico VSCode Project/a8_pico_cart` es un proyecto CMake normal del Pico SDK
  (`mkdir build && cd build && cmake .. && make`, con `PICO_SDK_PATH` definido). El resultado es `build/a8_pico_cart.uf2`.

## Insertar el cartucho

Según la PCB que elijas, el clon de Pico puede ir montado en la cara delantera o trasera de la PCB. Al insertar
el cartucho en el Atari, asegúrate de que la cara "S..A" del borde del cartucho (NO la cara "1..15") mira hacia arriba (XE) o hacia ti (XL).

## Clones morados de Pico

El firmware está diseñado para los clones morados de Pico con conector USB-C, 16 MB de flash y un único botón (BOOTSEL).
Se han visto estas placas con dos tipos distintos de chip de flash SPI: Winbond y Z-bit (más lento). El firmware se ha probado con ambos.

El proyecto define una placa personalizada con un valor más alto de PICO_FLASH_SPI_CLKDIV para soportar la flash Z-bit, más lenta.

Ten en cuenta que puede tocarte una placa con otro tipo de chip de flash que no se haya probado.

## Botón de reset

Puedes soldar un pulsador al cartucho para volver al menú y no desgastar el interruptor de encendido del Atari.
Al resetear el cartucho el Atari se colgará: pulsa reset en el propio Atari para volver al menú.

El botón es un pulsador táctil momentáneo de 6x6 mm para montaje pasante. Si vas a imprimir una carcasa, sirve uno de 9 mm o más de altura.
Al soldar el botón a la PCB, asegúrate de que los dos agujeros inferiores de la PCB solo quedan unidos cuando el botón está pulsado.

Funciona simplemente llevando a masa el pin RUN del clon de Pico para resetearlo.

## Archivos de impresión 3D

Los archivos STL sirven para imprimir una carcasa de 3 piezas (frontal, trasera y logo). El logo en dos colores se consigue
cambiando de filamento a la altura z adecuada al imprimir a8pico_logo.stl. También necesitarás dos tornillos M3 de 15 mm.

<img src="./images/3d_print_case_v2.jpg" alt="A8PicoCart con carcasa" width="480">
<img src="./images/3d_print_case_v2_end.jpg" alt="A8PicoCart con carcasa" width="480">

## Historial de cambios

* 7 oct 2023 - Nuevos diseños de PCB y carcasa que hacen imposible conectar el USB con el cartucho en el Atari. Soporte para cartuchos Microcart (tipo CAR 52). Manual actualizado.
* 29 oct 2023 - 3 nuevos tipos de cartucho (gracias a ascrnet).
* dic 2026 - (este fork) AUTORUN.XEX: ejecuta /AUTORUN.XEX al encender; disparo pulsado para ir al menú.

## Créditos

* Diseño, hardware y firmware de Robin Edwards (electrotrains en AtariAge)
* Cargador XEX y modificaciones del SO de Jonathan Halliday (flashjazzcat en AtariAge)
* Altirra LLE OS usado con permiso de Avery Lee (phaeron en AtariAge)
* Mod AUTORUN.XEX de Renato Campos
