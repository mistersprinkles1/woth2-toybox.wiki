[English](Getting-Started) · [Deutsch](Getting-Started-de) · **Español (España)** · [Español (Latinoamérica)](Getting-Started-la) · [Français](Getting-Started-fr) · [Italiano](Getting-Started-it) · [Polski](Getting-Started-pl) · [Português (Brasil)](Primeiros-Passos) · [Русский](Getting-Started-ru) · [日本語](Getting-Started-ja) · [简体中文](Getting-Started-zhs) · [繁體中文](Getting-Started-zht)

# Primeros pasos

## Descarga

Descarga el **WOTH2-Toybox-<version>-windows-x86_64.zip** más nuevo de la [página de Releases](https://github.com/mistersprinkles1/woth2-toybox/releases/latest). Ocupa unos 160 MB y es gratis. Funciona en Windows 10 y 11. En Linux, descarga **WOTH2-Toybox-<version>-linux-x86_64.tar.gz** de la misma página.

¿No tienes ordenador o juegas en consola? Usa la web: [woth2toybox.com](https://woth2toybox.com). Mira [Web y consolas](Website-and-Consoles-es).

## Instalación

1. Clic derecho en el zip › **Extraer todo**.
2. Abre la carpeta y haz doble clic en **WOTH2 Toybox**.
3. Una ventana te pregunta **¿Instalar el Toybox?**
   - **INSTALAR** lo pone en el menú Inicio y en el escritorio, como cualquier otro programa. Tarda unos segundos y luego el Toybox se vuelve a abrir. Después puedes borrar la carpeta que descargaste.
   - **AHORA NO** lo abre desde la carpeta esta vez y te lo vuelve a preguntar la próxima.
   - **DEJARLO AQUÍ** lo abre desde la carpeta y no te lo vuelve a preguntar.

Puedes desinstalarlo cuando quieras desde **Configuración de Windows › Aplicaciones › Aplicaciones instaladas**. Tus notas y tu configuración se quedan igualmente.

Funciona con el Control inteligente de aplicaciones de Windows 11 activado. Los únicos programas del zip son los archivos oficiales de Godot y Node.js, firmados por sus creadores. Todo lo demás son archivos de contenido.

**Linux:** descomprime el archivo y abre **WOTH2 Toybox**. No sale la ventana de instalar. Funciona desde la carpeta donde lo has descomprimido.

## Primer arranque

**1. El aviso.** Un aviso grande dice que el Toybox es una herramienta no oficial hecha por un fan. Pulsa **Entendido**. Sale en cada arranque hasta que marques **No volver a mostrar**. Puedes recuperarlo con **Configuración › Volver a mostrar el aviso**. **ÚNETE AL DISCORD** en el aviso abre el Discord de Toybox en tu navegador. El aviso se queda abierto.

![Aviso de inicio](images/notice.png)

**2. Encontrar tu partida.** El Toybox encuentra solo tu partida de Way of the Hunter 2, en:

```
%LOCALAPPDATA%\WOTH2\Saved\SaveGames\Account_<number>\SaveData.nrgs
```

Si en el ordenador juega más de una cuenta de Steam, usa la partida de la cuenta que tenga la sesión iniciada en Steam en ese momento.

Si no encuentra ninguna partida, te sale **No se ha encontrado ningún archivo de guardado** con tres botones:
- **Elegir mi archivo de guardado…** elige una partida de otro sitio (.nrgs o .bak).
- **Juego en consola** úsalo sin partida: el mapa completo, cada manada y zona de necesidad, tus notas y la enciclopedia.
- **Reintentar** vuelve a buscar.

**3. Encontrar el juego.** El Toybox lee los mapas y la enciclopedia de los propios archivos del juego, así que busca el juego en tus bibliotecas de Steam. Si no los encuentra, te sale **¿Dónde está el juego?** Pulsa **Buscar la carpeta del juego** y elige la carpeta llamada «Way of the Hunter 2». Para ver dónde está: en Steam, clic derecho en el juego › Administrar › Ver archivos locales.

**4. La primera vez en cada mapa.** La primera vez que abres un mapa pone *Primera vez en Nueva Laurencia: leyendo los archivos del juego* con una barra de carga. Solo pasa una vez. Tras una actualización del juego puede volver a pasar.

**5. Ventanas de una sola vez.** Puede que veas una ventana con las novedades y otra llamada **Ayuda a mejorar las puntuaciones de trofeo** que te pregunta si quieres compartir tus piezas abatidas. Mira [Configuración](Settings-es#ayuda-a-mejorar-las-puntuaciones-de-trofeo).

## La pantalla

La barra superior está en todas las páginas:

| Botón | Qué hace |
|---|---|
| **Mapa** | El mapa de caza. Mira [Mapa](Map-es). |
| **Estadísticas** | Tu historial de caza en números y gráficos. Mira [Estadísticas](Stats-es). |
| **Enciclopedia** | El códice del juego y además cómo funcionan los trofeos, las manadas y más. Mira [Enciclopedia](Encyclopedia-es). |
| **Partidas** | Copias de seguridad y copias de partidas. Mira [Partidas](Saves-es). |
| **Desafíos** | Desafíos diarios y semanales y tus recompensas. Mira [Desafíos](Challenges-es). |
| **Ranking** | Compara tu caza con la de otros cazadores del Toybox. Mira [Ranking](Leaderboard-es). |
| **Configuración** | Todas las opciones. Mira [Configuración](Settings-es). |
| **Recargar** | Vuelve a leer la partida (F5). Sin problema con el juego abierto. |
| **Novedades · v1.3.1** | Qué ha cambiado, versión a versión. El número es la versión que tienes. |
| **Mod para el juego** | Toybox Stats, el mod que pone tu libro de caza dentro del juego: descárgalo y mira cómo instalarlo, en Windows y en Steam Deck / Linux. |
| **Wiki** | Abre esta wiki. |
| **Discord** | Abre el Discord de Toybox en tu navegador. |
| **Opinión** | Envía un fallo, una corrección, una petición o tu opinión. |
| **?** | Teclas y ratón (F1). |
| **☕** (taza pequeña, a la derecha del todo) | Apoya el Toybox. No desbloquea ni compra nada. |

Con el juego abierto, la barra superior muestra **JUEGO ABIERTO · SOLO VER** en rojo. Todo sigue funcionando. Solo CARGAR, IMPORTAR UNA PARTIDA y EMPEZAR DE CERO en la página Partidas esperan a que cierres el juego.

## Al día con el juego

Cuando el juego guarda, el Toybox ve la partida nueva y la lee solo (*El juego ha guardado. Mostrando la partida nueva.*). Puedes jugar con el Toybox abierto en una segunda pantalla. Si prefieres hacer clic tú, pon **Configuración › Partidas nuevas** en **Pulso RECARGAR**: el botón RECARGAR se pone dorado cuando hay una partida nueva.

El juego solo escribe en la partida cuando guarda, así que las piezas nuevas aparecen después de que vuelvas a guardar en el juego.

## Actualizaciones

Cuando sale una versión nueva, una ventana dice **Versión nueva: X**:
- **ACTUALIZAR AHORA** la descarga (unos 160 MB), la coloca y vuelve a abrir el Toybox. Tus notas, tu configuración y tus partidas se quedan.
- **MÁS TARDE** te lo vuelve a preguntar en el próximo arranque.

En Linux la ventana tiene **DESCARGAR** en su lugar: descarga el archivo nuevo y descomprímelo encima del antiguo. Tus notas, tu configuración y tus partidas se quedan.

¿No quieres esperar al próximo arranque? **Configuración › Actualizaciones › Buscar actualizaciones** busca al momento.

Tras la actualización sale el mensaje *Actualizado a la X.* Si algo ha fallado, te dice por qué, y puedes descargar tú el zip nuevo de [Releases](https://github.com/mistersprinkles1/woth2-toybox/releases/latest).

Pulsa **Novedades** en la barra superior para ver qué ha cambiado.

## Dónde se guarda todo

- Tus notas, chinchetas y configuración se quedan en tu ordenador, en la carpeta del propio Toybox. Nunca van a tu partida del juego.
- Las copias que haces en la página Partidas van a `%LOCALAPPDATA%\woth2-toybox\backups`.
- ¿Quieres tus notas también en otro ordenador o en el móvil? Activa el [guardado en la nube](Settings-es#guardado-en-la-nube).
