[English](Getting-Started) · [Deutsch](Getting-Started-de) · [Español (España)](Getting-Started-es) · [Español (Latinoamérica)](Getting-Started-la) · [Français](Getting-Started-fr) · **Italiano** · [Polski](Getting-Started-pl) · [Português (Brasil)](Primeiros-Passos) · [Русский](Getting-Started-ru) · [日本語](Getting-Started-ja) · [简体中文](Getting-Started-zhs) · [繁體中文](Getting-Started-zht)

# Primi passi

## Download

Scarica il **WOTH2-Toybox-<version>-windows-x86_64.zip** più recente dalla [pagina Releases](https://github.com/mistersprinkles1/woth2-toybox/releases/latest). Pesa circa 160 MB ed è gratis. Funziona su Windows 10 e 11. Su Linux, scarica **WOTH2-Toybox-<version>-linux-x86_64.tar.gz** dalla stessa pagina.

Non hai un PC o giochi su console? Usa il sito: [woth2toybox.com](https://woth2toybox.com). Vedi [Sito e console](Website-and-Consoles-it).

## Installazione

1. Clic destro sullo zip › **Estrai tutto**.
2. Apri la cartella e fai doppio clic su **WOTH2 Toybox**.
3. Una finestra chiede **Installare il Toybox?**
   - **INSTALLA** lo mette nel menu Start e sul desktop, come qualsiasi altro programma. Ci vogliono pochi secondi, poi il Toybox si riapre. Dopo puoi eliminare la cartella che hai scaricato.
   - **NON ORA** lo avvia dalla cartella per questa volta e te lo richiede la prossima volta.
   - **TIENILO QUI** lo avvia dalla cartella e non lo chiede più.

Puoi disinstallarlo quando vuoi da **Impostazioni di Windows › App › App installate**. Le tue note e impostazioni restano comunque.

Funziona anche con Smart App Control di Windows 11 attivo. Gli unici programmi nello zip sono i file ufficiali di Godot e Node.js, entrambi firmati da chi li fa. Tutto il resto sono file normali.

**Linux:** estrai il file e avvia **WOTH2 Toybox**. Non c'è la finestra di installazione. Parte dalla cartella in cui l'hai estratto.

## Primo avvio

**1. L'avviso.** Un grande avviso dice che il Toybox è uno strumento non ufficiale fatto da fan. Premi **HO CAPITO**. Compare a ogni avvio finché non spunti **Non mostrarlo più**. Puoi farlo tornare con **Impostazioni › MOSTRA DI NUOVO L'AVVISO**. **UNISCITI AL DISCORD** sull'avviso apre il Discord del Toybox nel browser. L'avviso resta aperto.

![Avviso all'avvio](images/notice.png)

**2. Trovare il tuo salvataggio.** Il Toybox trova da solo il tuo salvataggio di Way of the Hunter 2, qui:

```
%LOCALAPPDATA%\WOTH2\Saved\SaveGames\Account_<number>\SaveData.nrgs
```

Se sul PC giocano più account Steam, usa il salvataggio dell'account che in questo momento è collegato a Steam.

Se non trova un salvataggio compare **Nessun file di salvataggio trovato** con tre pulsanti:
- **SCEGLI IL MIO FILE DI SALVATAGGIO…** scegli un salvataggio da un'altra posizione (.nrgs o .bak).
- **GIOCO SU CONSOLE** usalo senza salvataggio: la mappa completa, ogni branco e zona di necessità, le tue note e l'enciclopedia.
- **RIPROVA** cerca di nuovo.

**3. Trovare il gioco.** Il Toybox legge le mappe e l'enciclopedia dai file del gioco, quindi cerca il gioco nelle tue librerie di Steam. Se non li trova compare **Dov'è il gioco?** Premi **TROVA LA CARTELLA DEL GIOCO** e scegli la cartella chiamata "Way of the Hunter 2". Per vedere dov'è: in Steam, clic destro sul gioco › Gestisci › Sfoglia file locali.

**4. La prima volta su ogni mappa.** La prima volta che apri una mappa compare *Prima volta su Nuova Laurentia: lettura dei file del gioco* con una barra di caricamento. Succede una volta sola. Dopo un aggiornamento del gioco può succedere di nuovo.

**5. Finestre che vedi una volta.** Può comparire una finestra sulle novità e una chiamata **Aiuta a migliorare i punteggi dei trofei** che ti chiede se vuoi condividere i tuoi abbattimenti. Vedi [Impostazioni](Settings-it#aiuta-a-migliorare-i-punteggi-dei-trofei).

## Lo schermo

La barra in alto c'è su ogni pagina:

| Pulsante | Cosa fa |
|---|---|
| **MAPPA** | La mappa di caccia. Vedi [Mappa](Map-it). |
| **STATISTICHE** | Il tuo diario di caccia in numeri e grafici. Vedi [Statistiche](Stats-it). |
| **ENCICLOPEDIA** | Il codex del gioco più come funzionano trofei, branchi e altro. Vedi [Enciclopedia](Encyclopedia-it). |
| **SALVATAGGI** | Backup e copie dei salvataggi. Vedi [Salvataggi](Saves-it). |
| **SFIDE** | Sfide giornaliere e settimanali e le tue ricompense. Vedi [Sfide](Challenges-it). |
| **CLASSIFICA** | Confronta la tua caccia con quella degli altri cacciatori del Toybox. Vedi [Classifica](Leaderboard-it). |
| **IMPOSTAZIONI** | Ogni opzione. Vedi [Impostazioni](Settings-it). |
| **AGGIORNA** | Rilegge il salvataggio (F5). Si può fare anche col gioco aperto. |
| **NOVITÀ · v1.3.1** | Cosa è cambiato, versione per versione. Il numero è la versione che hai. |
| **MOD NEL GIOCO** | Toybox Stats, la mod che mette il tuo registro di caccia dentro il gioco: scaricala e guarda come installarla, per Windows e per Steam Deck / Linux. |
| **WIKI** | Apre questa wiki. |
| **DISCORD** | Apre il Discord del Toybox nel browser. |
| **FEEDBACK** | Manda una segnalazione di bug, una correzione, una richiesta o un'opinione. |
| **?** | Tasti e mouse (F1). |
| **☕** (tazzina, tutto a destra) | Sostieni il Toybox. Non sblocca e non compra niente. |

Mentre il gioco è aperto, la barra in alto mostra **GIOCO APERTO · SOLO VISIONE** in rosso. Funziona tutto lo stesso. Solo CARICA, IMPORTA UN SALVATAGGIO e RICOMINCIA DA ZERO nella pagina Salvataggi aspettano che il gioco sia chiuso.

## Stare al passo col gioco

Quando il gioco salva, il Toybox vede il nuovo salvataggio e lo legge da solo (*Il gioco ha salvato. Ecco il salvataggio nuovo.*). Puoi giocare con il Toybox aperto su un secondo schermo. Se preferisci cliccare tu, imposta **Impostazioni › Nuovi salvataggi** su **Clicco AGGIORNA**: il pulsante AGGIORNA diventa dorato quando c'è un nuovo salvataggio.

Il gioco scrive nel salvataggio solo quando salva, quindi le nuove prede compaiono dopo il tuo prossimo salvataggio nel gioco.

## Aggiornamenti

Quando esce una nuova versione, una finestra dice **Nuova versione: X**:
- **AGGIORNA ORA** la scarica (circa 160 MB), la mette al suo posto e riapre il Toybox. Le tue note, impostazioni e salvataggi restano.
- **DOPO** te lo richiede al prossimo avvio.

Su Linux la finestra ha **SCARICA** al suo posto: prendi il file nuovo ed estrailo sopra quello vecchio. Le tue note, impostazioni e salvataggi restano.

Non vuoi aspettare il prossimo avvio? **Impostazioni › Aggiornamenti › CERCA AGGIORNAMENTI** controlla subito.

Dopo l'aggiornamento un messaggio dice *Aggiornato alla X.* Se qualcosa è andato storto ti dice perché, e puoi scaricare tu lo zip nuovo da [Releases](https://github.com/mistersprinkles1/woth2-toybox/releases/latest).

Premi **NOVITÀ** nella barra in alto per vedere cosa è cambiato.

## Dove vengono tenute le cose

- Le tue note, puntine e impostazioni restano sul tuo PC, nella cartella del Toybox. Non finiscono mai nel salvataggio del gioco.
- Le copie fatte nella pagina Salvataggi vanno in `%LOCALAPPDATA%\woth2-toybox\backups`.
- Vuoi le tue note anche su un altro PC o sul telefono? Attiva il [Salvataggio cloud](Settings-it#salvataggio-cloud).
