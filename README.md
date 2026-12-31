# Last Space War

Arcade espacial de desplazamiento vertical para **Android**, desarrollado en **Java con libGDX**. La nave dispara automáticamente. El reto consiste en colocarte en la trayectoria de los enemigos, destruirlos a tiempo y evitar que uno solo cruce el borde inferior de la pantalla.

<p align="center">
  <img src="docs/capturas/menu.jpg" width="29%" alt="Menú principal con las opciones Jugar, Récord, Opciones y Salir">
  <img src="docs/capturas/partida.jpg" width="29%" alt="Nave del jugador frente a una formación enemiga durante una partida">
  <img src="docs/capturas/dificultad.jpg" width="29%" alt="Selector de dificultad con los modos fácil, normal y difícil">
</p>
<p align="center"><sub>Menú principal · Partida · Dificultad</sub><br><sub>Capturas del manual original de 2021</sub></p>

## Cómo jugar

1. Pulsa **Empezar**. En **Opciones → Dificultad** puedes ajustar el número de naves enemigas. El modo fácil utiliza 6, el normal 10 y el difícil 15.
2. Selecciona **Jugar → Nivel 1**. Desliza el dedo para dirigir la nave y alinear los disparos. Al levantarlo, la nave deja de desplazarse.
3. Suma puntos mientras sobrevives y consigue **50 puntos adicionales** por cada enemigo destruido. La partida termina si chocas con una nave o si alguna consigue pasar.

El juego guarda la dificultad y la mejor puntuación en el dispositivo. Consulta tu marca desde **Récord** en el menú principal.

> **Alcance de la versión académica**  
> El nivel 1 es jugable en las tres dificultades. Los niveles 2 y 3 aparecen en el selector, pero quedaron pendientes de desarrollo.

## Arquitectura

El proyecto separa las reglas del juego del código que inicia la aplicación en cada plataforma. La interfaz utiliza Scene2D de libGDX para organizar los elementos de la pantalla y gestionar los eventos de los menús.

| Módulo | Responsabilidad |
| --- | --- |
| [core](core/) | Lógica de la partida, pantallas, controles y detección de colisiones. |
| [android](android/) | Lanzador de Android, manifiesto y configuración en orientación vertical. |
| [desktop](desktop/) | Lanzador auxiliar con LWJGL. La interfaz está diseñada para pantallas de móvil en vertical. |

### Del gesto a la puntuación

[InputHandler](core/src/com/mygdx/game/Helpers/InputHandler.java) interpreta la dirección del arrastre y actualiza el movimiento de la nave. [ScrollHandler](core/src/com/mygdx/game/Objects/ScrollHandler.java) desplaza el fondo y comprueba las colisiones. Cuando un disparo alcanza a un enemigo, el juego reutiliza esa nave y la sitúa por encima de la pantalla para iniciar otro descenso.

[GameScreen_Lvl1](core/src/com/mygdx/game/Screens/GameScreen_Lvl1.java) coordina los disparos, actualiza el marcador y compara el resultado con el récord local al terminar la partida. [AssetManager](core/src/com/mygdx/game/Helpers/AssetManager.java) carga los atlas de sprites, la tipografía, el fondo y la música desde [android/assets](android/assets/).

## Ejecutar en Android

El proyecto conserva las versiones de su entorno académico. Utiliza **JDK 11** para ejecutar Gradle e instala **Android SDK Platform 30** y **Build Tools 30.0.2** desde el SDK Manager. El repositorio incluye el wrapper de Gradle 6.7.1 y utiliza Android Gradle Plugin 4.2.0 y libGDX 1.9.14.

```bash
git clone https://github.com/SergiCandela/LastSpaceWar.git
cd LastSpaceWar
```

Abre la carpeta que contiene `settings.gradle` en Android Studio, configura la ruta del SDK y selecciona JDK 11 como JVM de Gradle. La primera sincronización requiere conexión a Internet para descargar las dependencias.

Inicia un emulador en orientación vertical o conecta un dispositivo con depuración USB. Ejecuta el módulo **android** desde el IDE o utiliza estos comandos en PowerShell para compilar e instalar la aplicación.

```powershell
.\gradlew.bat :android:assembleDebug
.\gradlew.bat :android:installDebug
```

En macOS o Linux, utiliza `./gradlew` en lugar de `.\gradlew.bat`. El APK de depuración se genera en `android/build/outputs/apk/debug/`.

## Autor

**[Sergi Candela i Martin](https://github.com/SergiCandela)** · Proyecto final de ciclo formativo de grado superior · 2021
