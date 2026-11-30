# Configuratore Privati Winnerdoor e WinnerLite 1.0.18

Il Configuratore Privati comprende Winnerdoor e WinnerLite nello stesso programma Windows e nella stessa applicazione online. All'avvio si sceglie il prodotto, poi una preconfigurazione di catalogo oppure una nuova configurazione. Il riferimento cliente è obbligatorio prima dell'esportazione PDF.

## Novità della 1.0.18

- Per Alluminio Legno il codice modello usa il prefisso W. La variante interna distingue il sistema, per esempio L1 - Liscio.
- Il tipo di cilindro si sceglie da un menu a tendina in Winnerdoor e WinnerLite.

## Download e accesso online

- [Centro download Winnerdoor](https://www.winnerdoor.it/test-page)
- [Configuratore online](https://configurators.web-bay.com/)
- [Release 1.0.18](https://github.com/Mixall-Group/winnerdoor-configuratori-download/releases/tag/winnerdoor-privati-v1.0.18)
- [Installer Windows x64](https://github.com/Mixall-Group/winnerdoor-configuratori-download/releases/download/winnerdoor-privati-v1.0.18/Winnerdoor-Setup-1.0.18.exe)
- [ZIP portabile](https://github.com/Mixall-Group/winnerdoor-configuratori-download/releases/download/winnerdoor-privati-v1.0.18/Winnerdoor-Privati-1.0.18-portabile.zip)

La consegna comprende installer, ZIP, GUIDA_PRIVATI.txt e SHA256SUMS.txt. Sorgenti e materiali aziendali restano privati. Installer e ZIP sono stati verificati rispetto alla distinta locale, compresi dimensioni, impronte SHA-256 e contenuti dell'archivio.

## Installazione e aggiornamenti

L'installazione interattiva chiede la cartella di destinazione. Per una copia già installata, dopo l'attivazione del rilascio, **Aggiorna ora** scarica l'installer verificato e aggiorna nella cartella esistente senza disinstallazione manuale. Quando il configuratore rileva un aggiornamento obbligatorio, conserva il lavoro aperto. Dopo l’installazione, **Riapri ultima bozza** riprende la configurazione. Il Setup è privo di firma Authenticode e Windows può mostrare un avviso in base alle impostazioni del PC.

Per la versione portabile occorre estrarre tutti i file del nuovo ZIP. Bozze e impostazioni restano nel profilo Windows del computer e non seguono automaticamente la chiavetta. Non occorre creare un account GitHub né installare Git o Rust.

La versione online controlla gli aggiornamenti nella scheda aperta. Se rileva una nuova versione, salva la bozza e la riprende nella stessa scheda quando scegli **Aggiorna ora**. Le immagini remote richiedono Internet. L'elaborazione della configurazione usa il motore locale; l'attuale distribuzione non comprende un archivio completo di immagini offline.

Le immagini continuano a usare Imgur e le origini attuali. Il nuovo archivio viene mantenuto aggiornato e i configuratori legacy Winnerdoor/WinnerLite restano attivi e aggiornati in parallelo fino alla dismissione concordata.

## Controlli del rilascio

Sono passati 369 test Rust e 31 test web. I quattro allegati scaricati da GitHub coincidono con la distinta di rilascio. La firma Ed25519 del manifesto 1.0.18 è stata verificata sui byte pubblicati.
