[English](Getting-Started) · [Deutsch](Getting-Started-de) · [Español (España)](Getting-Started-es) · **Español (Latinoamérica)** · [Français](Getting-Started-fr) · [Italiano](Getting-Started-it) · [Polski](Getting-Started-pl) · [Português (Brasil)](Primeiros-Passos) · [Русский](Getting-Started-ru) · [日本語](Getting-Started-ja) · [简体中文](Getting-Started-zhs) · [繁體中文](Getting-Started-zht)

# Primeros pasos

## Descargar

Descarga el **WOTH2-Toybox-<version>-windows-x86_64.zip** más nuevo desde la [página de Releases](https://github.com/mistersprinkles1/woth2-toybox/releases/latest). Pesa unos 160 MB y es gratis. Funciona en Windows 10 y 11. En Linux, descarga **WOTH2-Toybox-<version>-linux-x86_64.tar.gz** desde la misma página.

¿No tienes computadora o juegas en consola? Usa el sitio web: [woth2toybox.com](https://woth2toybox.com). Mira [Sitio web y consolas](Website-and-Consoles-la).

## Instalar

1. Clic derecho en el zip › **Extraer todo**.
2. Abre la carpeta y haz doble clic en **WOTH2 Toybox**.
3. Una ventana te pregunta **¿Instalar el Toybox?**
   - **INSTALAR** lo pone en tu menú Inicio y en tu Escritorio, como cualquier otro programa. Tarda unos segundos y luego el Toybox se vuelve a abrir. Después puedes borrar la carpeta que descargaste.
   - **AHORA NO** lo abre desde la carpeta esta vez y te vuelve a preguntar la próxima.
   - **DEJARLO AQUÍ** lo abre desde la carpeta y no te vuelve a preguntar.

Puedes desinstalarlo cuando quieras desde **Configuración de Windows › Aplicaciones › Aplicaciones instaladas**. Tus notas y ajustes se quedan de todas formas.

Funciona con el Control inteligente de aplicaciones de Windows 11 encendido. Los únicos programas del zip son los archivos oficiales de Godot y Node.js, los dos firmados por quienes los hacen. Todo lo demás son archivos de contenido.

**Linux:** descomprime el archivo y abre **WOTH2 Toybox**. No sale la ventana de instalar. Funciona desde la carpeta donde lo descomprimiste.

## La primera vez

**1. El aviso.** Un aviso grande dice que el Toybox es una herramienta no oficial hecha por fans. Presiona **ENTENDIDO**. Sale cada vez que lo abres hasta que marques **No volver a mostrar**. Puedes hacer que vuelva con **Ajustes › MOSTRAR EL AVISO OTRA VEZ**. **ÚNETE AL DISCORD** en el aviso abre el Discord de Toybox en tu navegador. El aviso se queda abierto.

![Aviso al abrir](images/notice.png)

**2. Encontrar tu partida.** El Toybox encuentra solo tu partida de Way of the Hunter 2, en:

```
%LOCALAPPDATA%\WOTH2\Saved\SaveGames\Account_<number>\SaveData.nrgs
```

Si en la computadora juega más de una cuenta de Steam, usa la partida de la cuenta que tiene la sesión abierta en Steam en ese momento.

Si no encuentra ninguna partida, te sale **No se encontró ningún archivo de guardado** con tres botones:
- **ELEGIR MI ARCHIVO DE GUARDADO…** elige una partida que está en otro lado (.nrgs o .bak).
- **JUEGO EN CONSOLA** úsalo sin partida: el mapa completo, todas las manadas y puntos de necesidad, tus notas y la enciclopedia.
- **REINTENTAR** busca otra vez.

**3. Encontrar el juego.** El Toybox lee los mapas y la enciclopedia de los propios archivos del juego, así que busca el juego en tus bibliotecas de Steam. Si no los encuentra, te sale **¿Dónde está el juego?** Presiona **BUSCAR LA CARPETA DEL JUEGO** y elige la carpeta que se llama "Way of the Hunter 2". Para ver dónde está: en Steam, clic derecho en el juego › Administrar › Explorar archivos locales.

**4. La primera vez en cada mapa.** La primera vez que abres un mapa dice *Primera vez en Nueva Laurencia: leyendo los archivos del juego* con una barra de carga. Solo pasa una vez. Después de una actualización del juego puede volver a pasar.

**5. Ventanas de una sola vez.** Puede que veas una ventana con las novedades y otra que se llama **Ayuda a mejorar las puntuaciones de trofeo**, que te pregunta si quieres compartir tus abatidos. Mira [Ajustes](Settings-la#ayuda-a-mejorar-las-puntuaciones-de-trofeo).

## La pantalla

La barra de arriba está en todas las páginas:

| Botón | Qué hace |
|---|---|
| **MAPA** | El mapa de caza. Mira [Mapa](Map-la). |
| **ESTADÍSTICAS** | Tu bitácora de caza en números y gráficas. Mira [Estadísticas](Stats-la). |
| **ENCICLOPEDIA** | El códice del juego y cómo funcionan los trofeos, las manadas y más. Mira [Enciclopedia](Encyclopedia-la). |
| **PARTIDAS** | Respaldos y copias de partidas. Mira [Partidas](Saves-la). |
| **DESAFÍOS** | Desafíos diarios y semanales y tus recompensas. Mira [Desafíos](Challenges-la). |
| **RANKING** | Compara tu caza con la de otros cazadores del Toybox. Mira [Ranking](Leaderboard-la). |
| **AJUSTES** | Todas las opciones. Mira [Ajustes](Settings-la). |
| **RECARGAR** | Vuelve a leer la partida (F5). No hay problema si el juego está abierto. |
| **NOVEDADES · v1.3.1** | Qué cambió, versión por versión. El número es la versión que tienes. |
| **MOD DEL JUEGO** | Toybox Stats, el mod que pone tu libro de caza dentro del juego: descárgalo y mira cómo instalarlo, en Windows y en Steam Deck / Linux. |
| **WIKI** | Abre esta wiki. |
| **DISCORD** | Abre el Discord de Toybox en tu navegador. |
| **COMENTARIOS** | Manda un reporte de error, una corrección, un pedido o tu opinión. |
| **?** | Teclas y mouse (F1). |
| **☕** (taza chica, hasta la derecha) | Apoya Toybox. No desbloquea ni compra nada. |

Mientras el juego está abierto, la barra de arriba muestra **JUEGO ABIERTO · SOLO VER** en rojo. Todo sigue funcionando. Solo CARGAR, IMPORTAR UNA PARTIDA y EMPEZAR DE CERO en la página de Partidas esperan a que cierres el juego.

## Al día con el juego

Cuando el juego guarda, el Toybox ve la partida nueva y la lee solo (*El juego guardó. Mostrando la partida nueva.*). Puedes jugar con el Toybox abierto en una segunda pantalla. Si prefieres hacer clic tú, pon **Ajustes › Partidas nuevas** en **Yo hago clic en RECARGAR**: el botón RECARGAR se pone dorado cuando hay una partida nueva.

El juego solo escribe en la partida cuando guarda, así que las presas nuevas aparecen después de la próxima vez que guardes en el juego.

## Actualizaciones

Cuando sale una versión nueva, una ventana dice **Nueva versión: X**:
- **ACTUALIZAR AHORA** la descarga (unos 160 MB), la instala y vuelve a abrir el Toybox. Tus notas, ajustes y partidas se quedan.
- **DESPUÉS** te vuelve a preguntar la próxima vez que lo abras.

En Linux la ventana tiene **DESCARGAR** en su lugar: descarga el archivo nuevo y descomprímelo encima del viejo. Tus notas, ajustes y partidas se quedan.

¿No quieres esperar a la próxima vez que lo abras? **Ajustes › Actualizaciones › BUSCAR ACTUALIZACIONES** busca en el momento.

Después de actualizar, un mensaje dice *Actualizado a X.* Si algo salió mal, te dice por qué, y puedes descargar tú mismo el zip nuevo desde [Releases](https://github.com/mistersprinkles1/woth2-toybox/releases/latest).

Presiona **NOVEDADES** en la barra de arriba para ver qué cambió.

## Dónde se guarda todo

- Tus notas, pines y ajustes se quedan en tu computadora, en la carpeta del Toybox. Nunca van a tu partida del juego.
- Las copias que hagas en la página de Partidas van a `%LOCALAPPDATA%\woth2-toybox\backups`.
- ¿Quieres tus notas también en otra computadora o en el celular? Activa el [Guardado en la nube](Settings-la#guardado-en-la-nube).
