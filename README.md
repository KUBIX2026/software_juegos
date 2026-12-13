# Software de juegos KUBIX
## Presentación
https://canva.link/52dbn06ooll7m37

Repositorio del software de juegos desarrollado para KUBIX, una plataforma retro basada en un sistema con CPU, memoria, pantalla, controles y audio.

Este repositorio contiene:

- Juegos desarrollados para el proyecto.
- Prototipos y juegos en desarrollo.
- Assets gráficos y de audio.
- Simuladores para probar la lógica antes de usar la FPGA.
- Documentación de la lógica del menú y de los juegos.

> En esta etapa, algunos juegos funcionan como prototipos independientes y todavía no están integrados completamente con el hardware KUBIX.

---

## Índice: todo desde esta página

- [Diagramas de bloques](#diagramas-de-bloques)
- [Diagramas de flujo](#diagramas-de-flujo)
- [Archivos de cada juego](#archivos-de-cada-juego)
- [Herramientas y otros archivos](#herramientas-y-otros-archivos)


## Diagramas de bloques

### Software: del control a la pantalla

```mermaid
flowchart LR
  C["Control NES o teclado"] --> HAL
  subgraph APP["Programa"]
    MENU["menu: selector"] --> J["Juego elegido"]
    J --> L["Lógica: reglas, colisiones, puntajes"]
    J --> D["Dibujo: sprites RGB565 y texto"]
    J --> S["Sonido"]
  end
  HAL["HAL (hal.h)"] --> MENU
  HAL --> J
  D --> HAL2["HAL: dibujar"]
  S --> HAL2
  HAL2 --> PC["PC: ventana y audio SDL2"]
  HAL2 --> FPGA["Consola: panel HUB75 64x64 y audio I2S"]
```

### Consola KUBIX (hardware sobre el que corre)

```mermaid
flowchart LR
  FLASH["Flash SPI: programa"] --> CPU["CPU FemtoRV32 (RV32I)"]
  RAM["RAM"] <--> CPU
  NES["Control NES"] --> CPU
  KB["Teclado PS/2"] --> CPU
  MOUSE["Mouse PS/2"] --> CPU
  CPU --> HUB["Panel HUB75 64x64"]
  CPU --> I2S["Audio I2S"]
  CPU --> MAX["Matriz LED MAX7219"]
  CPU --> M5["Pantallas M5Stack"]
  CPU <--> EEPROM["EEPROM I2C: puntajes"]
```

El código de la consola está en [KUBIX2026/KUBIX](https://github.com/KUBIX2026/KUBIX).

## Diagramas de flujo

### Ciclo principal de cada juego

```mermaid
flowchart TD
  A["Iniciar ventana y cargar sprites"] --> B["Leer controles"]
  B --> C{"Pantalla actual"}
  C -->|Menú| D["Mover el cursor o elegir"]
  C -->|Partida| E["Actualizar reglas y colisiones"]
  C -->|Pausa o fin| F["Esperar Start, A o B"]
  D --> G["Dibujar el cuadro y sonar"]
  E --> G
  F --> G
  G --> H{"¿Salir?"}
  H -->|No| B
  H -->|Sí| I["Volver al menú general"]
```

### Menú de la consola

```mermaid
stateDiagram-v2
  [*] --> Espera
  Espera --> Selector: A o Start
  Selector --> Selector: flechas
  Selector --> Espera: B
  Selector --> Juego: A o Start
  Juego --> Selector: el juego se cierra
  Selector --> Aviso: juego sin compilar
  Aviso --> Selector: A, B o Start
```

### Pong

```mermaid
stateDiagram-v2
  [*] --> Submenu
  Submenu --> Tutorial: Tutorial
  Submenu --> Puntajes: Scores
  Tutorial --> Submenu: A, B o Start
  Puntajes --> Submenu: A, B o Start
  Submenu --> [*]: Exit o B
  Submenu --> Dificultad: Singleplayer
  Dificultad --> Listo: A o Start
  Dificultad --> Submenu: B
  Submenu --> Listo: Multiplayer con 2 controles
  Submenu --> FaltanControles: Multiplayer sin 2 controles
  FaltanControles --> Submenu: A, B o Start
  Listo --> Submenu: B
  Listo --> Partida: Start
  Partida --> Pausa: Start
  Pausa --> Partida: Start
  Pausa --> Submenu: B
  Partida --> Fin: termina la partida
  Fin --> Partida: Start (revancha)
  Fin --> Submenu: B
```

### Snake, Breakout y Space Invaders

```mermaid
stateDiagram-v2
  [*] --> Submenu
  Submenu --> Tutorial: Tutorial
  Submenu --> Puntajes: Scores
  Tutorial --> Submenu: A, B o Start
  Puntajes --> Submenu: A, B o Start
  Submenu --> [*]: Exit o B
  Submenu --> Listo: Singleplayer
  Submenu --> Listo: Multiplayer con 2 controles
  Submenu --> Aviso: Multiplayer sin 2 controles
  Aviso --> Submenu: A, B o Start
  Listo --> Submenu: B
  Listo --> Partida: Start
  Partida --> Pausa: Start
  Pausa --> Partida: Start
  Pausa --> Submenu: B
  Partida --> Fin: termina la partida
  Fin --> Listo: Start
  Fin --> Submenu: B
```

### Tetris

```mermaid
stateDiagram-v2
  [*] --> Submenu
  Submenu --> Tutorial: Tutorial
  Submenu --> Puntajes: Scores
  Tutorial --> Submenu: A, B o Start
  Puntajes --> Submenu: A, B o Start
  Submenu --> [*]: Exit o B
  Submenu --> Listo: Singleplayer
  Listo --> Submenu: B
  Listo --> Partida: Start
  Partida --> Pausa: Start
  Pausa --> Partida: Start
  Pausa --> Submenu: B
  Partida --> Fin: termina la partida
  Fin --> Partida: Start
  Fin --> Submenu: B
```

### Road Fighter

```mermaid
stateDiagram-v2
  [*] --> Submenu
  Submenu --> Tutorial: Tutorial
  Submenu --> Puntajes: Scores
  Tutorial --> Submenu: A, B o Start
  Puntajes --> Submenu: A, B o Start
  Submenu --> [*]: Exit o B
  Submenu --> Carrera: Singleplayer
  Carrera --> Pausa: Start
  Pausa --> Carrera: A
  Pausa --> Submenu: B
  Carrera --> Meta: distancia completa
  Meta --> Submenu: A o B
```

## Archivos de cada juego

### Menú

| Qué | Enlace |
|---|---|
| Documentación | [README](<./menu/README.md>) · [guía de compilación](<./menu/forDev.md>) |
| Código | [main.c](<./menu/src/main.c>) |
| Encabezados | [assets.h](<./menu/include/assets.h>) · [basic_font.h](<./menu/include/basic_font.h>) · [hal.h](<./menu/include/hal.h>) |
| Compilación | [CMakeLists.txt](<./menu/CMakeLists.txt>) |
| Capturas | [assets_menu.png](<./menu/img/assets_menu.png>) · [espera.png](<./menu/img/espera.png>) · [menu.png](<./menu/img/menu.png>) · [no_compilado.png](<./menu/img/no_compilado.png>) · [selector.png](<./menu/img/selector.png>) · [selector2.png](<./menu/img/selector2.png>) · [menu_demo.gif](<./menu/img/menu_demo.gif>) |
| Sprites y sonidos | [carpeta assets](<./menu/assets>) |

### Road Fighter

| Qué | Enlace |
|---|---|
| Documentación | [README](<./roadFighter/README.md>) · [guía de compilación](<./roadFighter/forDev.md>) |
| Código | [main.c](<./roadFighter/src/main.c>) |
| Encabezados | [assets.h](<./roadFighter/include/assets.h>) · [basic_font.h](<./roadFighter/include/basic_font.h>) · [hal.h](<./roadFighter/include/hal.h>) |
| Compilación | [CMakeLists.txt](<./roadFighter/CMakeLists.txt>) |
| Capturas | [assets_road_fighter.png](<./roadFighter/img/assets_road_fighter.png>) · [fin.png](<./roadFighter/img/fin.png>) · [juego.png](<./roadFighter/img/juego.png>) · [menu.png](<./roadFighter/img/menu.png>) · [pausa.png](<./roadFighter/img/pausa.png>) · [road_fighter_demo.gif](<./roadFighter/img/road_fighter_demo.gif>) |
| Sprites y sonidos | [carpeta assets](<./roadFighter/assets>) |

### Tetris

| Qué | Enlace |
|---|---|
| Documentación | [README](<./Tetris/README.md>) · [guía de compilación](<./Tetris/forDev.md>) |
| Código | [main.c](<./Tetris/src/main.c>) · [tetris_logica.c](<./Tetris/src/tetris_logica.c>) |
| Encabezados | [assets.h](<./Tetris/include/assets.h>) · [basic_font.h](<./Tetris/include/basic_font.h>) · [hal.h](<./Tetris/include/hal.h>) · [tetris_logica.h](<./Tetris/include/tetris_logica.h>) |
| Pruebas | [tetris_tests.c](<./Tetris/tests/tetris_tests.c>) · [jugadores_bot.h](<./Tetris/tests/jugadores_bot.h>) |
| Compilación | [CMakeLists.txt](<./Tetris/CMakeLists.txt>) |
| Capturas | [assets_tetris.png](<./Tetris/img/assets_tetris.png>) · [fin.png](<./Tetris/img/fin.png>) · [inicio.png](<./Tetris/img/inicio.png>) · [juego.png](<./Tetris/img/juego.png>) · [menu.png](<./Tetris/img/menu.png>) · [pausa.png](<./Tetris/img/pausa.png>) · [tetris_demo.gif](<./Tetris/img/tetris_demo.gif>) |
| Sprites y sonidos | [carpeta assets](<./Tetris/assets>) |

### Breakout

| Qué | Enlace |
|---|---|
| Documentación | [README](<./breakout/README.md>) · [guía de compilación](<./breakout/forDev.md>) |
| Código | [main.c](<./breakout/src/main.c>) |
| Encabezados | [assets.h](<./breakout/include/assets.h>) · [basic_font.h](<./breakout/include/basic_font.h>) · [hal.h](<./breakout/include/hal.h>) |
| Compilación | [CMakeLists.txt](<./breakout/CMakeLists.txt>) |
| Capturas | [assets_breakout.png](<./breakout/img/assets_breakout.png>) · [fin.png](<./breakout/img/fin.png>) · [inicio.png](<./breakout/img/inicio.png>) · [juego.png](<./breakout/img/juego.png>) · [menu.png](<./breakout/img/menu.png>) · [pausa.png](<./breakout/img/pausa.png>) · [breakout_demo.gif](<./breakout/img/breakout_demo.gif>) |
| Sprites y sonidos | [carpeta assets](<./breakout/assets>) |

### Snake

| Qué | Enlace |
|---|---|
| Documentación | [README](<./snake/README.md>) · [guía de compilación](<./snake/forDev.md>) |
| Código | [main.c](<./snake/src/main.c>) |
| Encabezados | [assets.h](<./snake/include/assets.h>) · [basic_font.h](<./snake/include/basic_font.h>) · [hal.h](<./snake/include/hal.h>) |
| Compilación | [CMakeLists.txt](<./snake/CMakeLists.txt>) |
| Capturas | [assets_snake.png](<./snake/img/assets_snake.png>) · [fin.png](<./snake/img/fin.png>) · [inicio.png](<./snake/img/inicio.png>) · [juego.png](<./snake/img/juego.png>) · [menu.png](<./snake/img/menu.png>) · [pausa.png](<./snake/img/pausa.png>) · [snake_demo.gif](<./snake/img/snake_demo.gif>) |
| Sprites y sonidos | [carpeta assets](<./snake/assets>) |

### Space Invaders

| Qué | Enlace |
|---|---|
| Documentación | [README](<./space_invaders/README.md>) · [guía de compilación](<./space_invaders/forDev.md>) |
| Código | [main.c](<./space_invaders/src/main.c>) |
| Encabezados | [assets.h](<./space_invaders/include/assets.h>) · [basic_font.h](<./space_invaders/include/basic_font.h>) · [hal.h](<./space_invaders/include/hal.h>) |
| Compilación | [CMakeLists.txt](<./space_invaders/CMakeLists.txt>) |
| Capturas | [assets_space_invaders.png](<./space_invaders/img/assets_space_invaders.png>) · [fin.png](<./space_invaders/img/fin.png>) · [inicio.png](<./space_invaders/img/inicio.png>) · [juego.png](<./space_invaders/img/juego.png>) · [menu.png](<./space_invaders/img/menu.png>) · [pausa.png](<./space_invaders/img/pausa.png>) · [space_invaders_demo.gif](<./space_invaders/img/space_invaders_demo.gif>) |
| Sprites y sonidos | [carpeta assets](<./space_invaders/assets>) |

### Pong

| Qué | Enlace |
|---|---|
| Documentación | [README](<./pong/README.md>) · [guía de compilación](<./pong/forDev.md>) |
| Código | [main.c](<./pong/src/main.c>) · [pong_logica.c](<./pong/src/pong_logica.c>) |
| Encabezados | [assets.h](<./pong/include/assets.h>) · [basic_font.h](<./pong/include/basic_font.h>) · [hal.h](<./pong/include/hal.h>) · [pong_logica.h](<./pong/include/pong_logica.h>) |
| Pruebas | [pong_tests.c](<./pong/tests/pong_tests.c>) · [jugadores_bot.h](<./pong/tests/jugadores_bot.h>) |
| Compilación | [CMakeLists.txt](<./pong/CMakeLists.txt>) |
| Capturas | [assets_pong.png](<./pong/img/assets_pong.png>) · [fin.png](<./pong/img/fin.png>) · [inicio.png](<./pong/img/inicio.png>) · [juego.png](<./pong/img/juego.png>) · [menu.png](<./pong/img/menu.png>) · [pausa.png](<./pong/img/pausa.png>) · [pong_demo.gif](<./pong/img/pong_demo.gif>) |
| Sprites y sonidos | [carpeta assets](<./pong/assets>) |

Archivos sueltos de versiones anteriores: [snake/snake.c](<./snake/snake.c>) · [space_invaders/Space_Invaders.c](<./space_invaders/Space_Invaders.c>)

## Herramientas y otros archivos

| Archivo | Para qué |
|---|---|
| [TOOLS/README](<./TOOLS/README.md>) | Guía de las herramientas |
| [converter.py](<./TOOLS/converter.py>) | Convierte los PNG en `assets.h` (RGB565) |
| [generar_sonidos.py](<./TOOLS/generar_sonidos.py>) | Genera los efectos de sonido |
| [compilar_windows.bat](<./TOOLS/compilar_windows.bat>) · [compilar_windows.ps1](<./TOOLS/compilar_windows.ps1>) | Compilan todo en Windows |
| [KubixLauncher.cs](<./TOOLS/lanzador/KubixLauncher.cs>) | Aplicación de escritorio `KUBIX.exe` |
| [halSimulator](<./halSimulator/README.md>) | Capa de hardware simulada: [main.c](<./halSimulator/src/main.c>) · [hal.h](<./halSimulator/include/hal.h>) |

---

## Juegos del proyecto

| Juego | Carpeta | Estado |
|---|---|---|
| Road Fighter | [`roadFighter`](./roadFighter) | Prototipo funcional |
| Snake | [`snake`](./snake) | Prototipo funcional |
| Space Invaders | [`space_invaders`](./space_invaders) | Prototipo funcional |
| Pong | [`pong`](./pong) | Prototipo funcional |
| Breakout | [`breakout`](./breakout) | Prototipo funcional |
| Tetris | [`Tetris`](./Tetris) | Prototipo funcional |

---

## Menú principal

El menú de la consola está en [`menu`](./menu): muestra la pantalla de espera y el selector de juegos, y desde ahí abre Road Fighter, Space Invaders, Snake, Pong, Tetris o Breakout. Al compilarlo se compilan también todos los juegos:

```bash
cd menu
mkdir build && cd build
cmake ..
cmake --build .
./kubix
```
---

## Cómo correr los juegos en Windows (app de escritorio)

Para abrir cualquier juego con un clic, sin escribir comandos:

1. **Compilar (una sola vez):** doble clic en [`TOOLS/compilar_windows.bat`](./TOOLS/compilar_windows.bat). Compila los 6 juegos, el menú de KUBIX y la app **`KUBIX.exe`**. Necesita `gcc` (MinGW) y SDL2, pero no CMake. Si no encuentra SDL2 solo, se le indica la carpeta: `.\TOOLS\compilar_windows.ps1 -Sdl2Dir C:\ruta\SDL2-2.32.10`.
2. **Abrir:** doble clic en `KUBIX.exe` (en la carpeta del proyecto). Con `.\TOOLS\compilar_windows.ps1 -AccesoDirecto` también queda un icono **KUBIX** en el escritorio.
3. **Jugar:** un clic en la ficha del juego. Las teclas 1 a 6 y Enter también sirven. Al cerrar el juego, la ventana de KUBIX vuelve sola.

Otras formas de abrir un juego:

| Quiero | Cómo |
|---|---|
| El menú de la consola (selector con flechas y tecla A) | Botón **Menú KUBIX (consola)** de la app, o `menu\build\kubix.exe` |
| Un juego directo | `KUBIX.exe --lanzar pong` (claves: `roadfighter`, `spaceinvaders`, `snake`, `pong`, `tetris`, `breakout`, `menu`) |
| Un juego sin la app | `<juego>\build\<juego>.exe` (el de Tetris es `Tetris\build\tetris.exe`) |

Los controles del teclado equivalen al control NES: flechas, **Enter** = Start, tecla **A** y tecla **B**. El detalle de cada juego está en su README.

---

## Mapa de pantallas

![Mapa de pantallas de KUBIX](<./docs/diagramas/Mapa de pantallas.png>)

Maqueta visual de las pantallas de la consola: pantalla de espera, selector de juegos, menú de cada juego, partida y pausa (muestra Breakout, Road Fighter, Snake y Pong). Complementa al diagrama lógico de la sección siguiente.


---

## Arquitectura general

![Diagrama del menú e inicio de juego](<./docs/diagramas/Diagrama logica juegos.png>)

El diagrama reúne dos flujos conectados:

- **Diagrama 1, menú principal:** sirve para elegir uno de los 6 juegos. Los juegos se despliegan en la pantalla principal; con las flechas se mueve la selección, **A** abre el juego elegido y **B** no tiene efecto en este menú.
- **Diagrama 2, inicio de juego:** cubre el submenú del juego (Singleplayer, Multiplayer, Tutorial, Scores y Exit), la partida y el guardado del score. La flecha de **A** del Diagrama 1 llega a su inicio, y los conectores **M** (B en el submenú y Exit) regresan al **MENU** del Diagrama 1.

Detalles que fija el diagrama:

- Los sprites se cargan una sola vez, antes del ciclo de juego.
- En Multiplayer, quien envía el dato maneja el reloj.
- Cada juego define qué muestra la pantalla auxiliar (matriz LED 32×8 con MAX7219).
- El score se guarda en una EEPROM externa por I2C.
