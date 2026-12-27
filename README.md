<img src="icon.png" width="72" alt="">

# Lonk code

Un assistente che programma e lavora sul tuo PC, con l'intelligenza artificiale **Lonk 0.1**. Scritto in **Rust**, per Windows 10, Windows 11 e Linux, a 64 bit: ogni programma è un solo file.

![Lonk code mentre corregge un file](immagini/app.png)

- **Lonk code**: l'app con la finestra, con chat, file, editor e confronto delle modifiche.
- **Lonk code lite**: la stessa cosa nel terminale.

## Fatto in Rust

Lonk code è scritto in [Rust](https://www.rust-lang.org/it), un linguaggio moderno pensato per programmi veloci e affidabili. In pratica:

- **Un solo file.** Ogni programma pesa meno di 7 MB e contiene già tutto il suo codice: niente installazione, niente Python o Node.js da aggiungere.
- **Si apre in fretta.** Rust diventa codice eseguito direttamente dal processore, senza un interprete da avviare prima. La versione nel terminale parte praticamente all'istante.
- **Più solido.** Rust controlla il codice già mentre viene compilato ed evita molti degli errori di memoria che fanno bloccare i programmi.
- **Lo stesso motore ovunque.** App e terminale, su Windows e Linux, usano lo stesso codice per agente, strumenti e cronologia.

L'interfaccia dell'app è una pagina web mostrata in una finestra propria, con il motore web già presente nel sistema: per questo non deve portarsi dietro un browser intero.

## Come si usa

1. Scarica lo zip per il tuo sistema ed estrailo:

   | | Windows 10 e 11 | Linux |
   |---|---|---|
   | **Lonk code** (finestra) | [Scarica](https://github.com/LORENZLonk/lonk-code/releases/latest/download/Lonk-code-Windows.zip) | [Scarica](https://github.com/LORENZLonk/lonk-code/releases/latest/download/Lonk-code-Linux.zip) |
   | **Lonk code lite** (terminale) | [Scarica](https://github.com/LORENZLonk/lonk-code/releases/latest/download/Lonk-code-lite-Windows.zip) | [Scarica](https://github.com/LORENZLonk/lonk-code/releases/latest/download/Lonk-code-lite-Linux.zip) |

2. Apri `LonkCode` oppure `LonkCodeLite`. Su Windows, se compare l'avviso sull'autore sconosciuto: *Ulteriori informazioni*, *Esegui comunque*. Il programma non ha una firma digitale.
3. Collega il tuo account Google, come spiegato qui sotto.

## Primo avvio: accedere con Google

Si fa una volta sola e serve solo un account Google.

1. Apri Lonk code e premi **Accedi con Google**. Si apre una pagina nel browser.
2. Entra con il tuo account Google e accetta le condizioni.
3. Nella pagina trovi una **chiave API**, cioè un codice personale: copiala. Se non ce n'è nessuna, premi **Create API key** (o *Crea chiave API*) e copia quella nuova.
4. Torna in Lonk code: riconosce la chiave da sola. Se non succede, incollala nella casella.

Quando compare *Account collegato* puoi iniziare. Non dare la chiave a nessuno.

- **Nel terminale (lite)**: la pagina di Google si apre da sola. Copia la chiave, incollala nel terminale e premi Invio. Mentre la incolli non si vede: è normale.
- **La pagina non si apre?** Vai su <https://aistudio.google.com/apikey>.
- **Vuoi cambiare account?** Nell'app apri *Impostazioni*, in alto a destra. Nel terminale scrivi `/chiave`.

## Se qualcosa non si apre

- **Windows**: se l'app si apre nel browser invece che in una finestra sua, installa [WebView2](https://developer.microsoft.com/microsoft-edge/webview2) di Microsoft, gratuito.
- **Linux**: l'app con la finestra usa WebKitGTK 4.1 (Debian e Ubuntu: `libwebkit2gtk-4.1-0`, Fedora: `webkit2gtk4.1`, Arch: `webkit2gtk-4.1`). La versione lite non ha bisogno di niente.

## Comandi

Comandi e scorciatoie sono nel `LEGGIMI.txt` dentro lo zip.

## Da sapere

- Lonk ha accesso ai tuoi file e può eseguire comandi. Chiede conferma per le azioni che riconosce come rischiose, ma può sbagliare: tieni una copia delle cose importanti. Spegni *Autonomia* per farlo chiedere prima di ogni modifica e comando.
- Lonk 0.1 è basata su Gemini: messaggi, file letti e risultati dei comandi vengono inviati a Google per avere le risposte.
- La chiave resta sul tuo PC, in `.config/lonk` nella tua cartella utente. Le conversazioni restano nella cartella `cronologia` accanto al programma.
- Uso e limiti dipendono dal tuo account Google: valgono le [condizioni di Google](https://ai.google.dev/gemini-api/terms). Google chiede almeno 18 anni e, in Europa, può richiedere un progetto con fatturazione attiva.
- Lonk code non è un prodotto di Google.

## Diritti

Tutti i diritti su Lonk code sono riservati. I componenti di altri autori mantengono le loro licenze, che trovi nella cartella `licenze` dentro ogni zip.
