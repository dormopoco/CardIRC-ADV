# Collaudo CardIRC ADV 1.0.0

5 dicembre 2026. Prima release stabile per M5Stack Cardputer ADV K132-Adv,
ESP32-S3 / flash 8 MB. Funzionalità applicative congelate sulla beta 6:
il codice originale cambia soltanto per centralizzare e mostrare la versione.

## Test automatici della build 1.0.0

- Compilazione ESP32-S3 riuscita: RAM statica 55740 byte, flash 1313649 byte.
- Suite complete con AddressSanitizer e UndefinedBehaviorSanitizer: PASS.
- 26.717 asserzioni di protocollo/cache, 34 controlli Wi-Fi, 5.000 sequenze
  di byte malformati per la visualizzazione, preferenze, finestre e upload.
- 16.660 controlli UI/tastiera usando la mappa ADV; 14.162 controlli del
  riposo del display e 41.390 controlli lingua su 309 messaggi in cinque lingue.
- Nove scenari di avvio, recupero dagli errori di scrittura, bozze, selettore
  lingua e preservazione delle preferenze: PASS.
- Oggetto applicativo senza debug, con rilocazioni, ricollegato al core e alle
  librerie distribuite: PASS. La prova con core modificato della beta 2 rimane
  una verifica precedente; le librerie non sono cambiate.

## Prove sul Cardputer ADV

Una build di laboratorio isolata deriva dagli stessi sorgenti 1.0.0. Usa le
stesse routine applicative, di rete e persistenza, con comandi di controllo
seriale, server TLS locale e dati sintetici. Le preferenze utente sono lette
per il Wi-Fi senza essere pubblicate; finestre di prova in uno spazio separato.
Questa build di laboratorio non viene distribuita.

- Registrazione TLS, SASL PLAIN, password server e recupero nickname occupato.
- JOIN con chiave, finestre salvate/ripristinate e chiusure mantenute al riavvio.
- LIST di 25.000 canali e filtro combinato; NAMES di 1.200 utenti gestito
  rispettando il limite di 1.024 nomi. PONG prioritario con messaggi in coda.
- 13 finestre complessive e 1.000 messaggi effettivamente ricevuti tramite TLS
  con accenti, lasciando il display spento. Venti PONG durante il flusso:
  latenza massima misurata 242.87 ms sul banco locale.
- Tre interruzioni IRC e tre disconnessioni Wi-Fi del solo dispositivo,
  riconnessione automatica e rientro nel canale, anche a display spento.
- Otto riconnessioni manuali e altre 64 sessioni TLS sullo stesso avvio.
  Nell'ultima serie la cronologia raggiunge il proprio limite e la memoria
  si stabilizza. Minimo heap registrato 63892
  byte; stack minimo 8048 byte.

Il proprietario ha inoltre dichiarato in questa conversazione di aver usato
la beta 6 per almeno 8 ore continuative senza blocchi o riavvii. È una prova
d'uso riferita dal proprietario, distinta dalle misure automatiche 1.0.0.

## Installazione della build normale

Immagine unificata 1.0.0 scaricata dal servizio M5Burner e installata sullo
stesso Cardputer tramite il flasher web in Chrome su macOS. Il proprietario
ha completato la selezione della porta e l'avvio dopo che il selettore nativo
si chiudeva durante i comandi automatici. Esito del flasher osservato:
«Burn successfully.», 1379552 byte scritti a 0x0.
Confronto dei digest in flash di bootloader, partizioni e applicazione con
le immagini originali tramite esptool verify_flash: PASS. La lettura completa
della flash si era interrotta per un reset USB; non è usata come prova.
Avvio con impostazioni iniziali: PASS. Questa installazione reimposta la NVS.

Ripristinate successivamente le impostazioni private precedenti. Il firmware
normale 1.0.0 ha avviato Wi-Fi e IRC e richiesto i canali salvati senza Fn+0:
2 canali confermati, 3 finestre, heap 85424
byte. Non sono stati inviati messaggi chat di prova a reti pubbliche.

## Ambito e limiti della qualifica

Verificato un Cardputer ADV e un Mac. Seconda unità, strumenti Windows/Linux,
misure di consumo/ricarica, SD fisicamente piena e interruzioni fisiche casuali
dell'alimentazione non sono stati collaudati in questa sessione. I guasti di
salvataggio e i record corrotti sono coperti dalle prove con adattatori per PC.
Stabile si riferisce alle funzioni documentate e non equivale alla parità con
mIRC desktop: restano esclusi mSL, DCC/XDCC, trasferimenti file, reti simultanee
e supporto Unicode/emoji completo. Vedere README.md per tutti i limiti.

Binari pubblici della build normale; nessuna NVS, conversazione, chiave privata,
codice di laboratorio o sorgente originale dell'applicazione nel pacchetto.
I vecchi framebuffer delle beta 4 e 5 restano riferimenti storici dichiarati.
Licenze, avvisi e materiali LGPL corrispondenti sono inclusi nella distribuzione.

Release e stato di pubblicazione: https://github.com/dormopoco/CardIRC-ADV/releases/tag/v1.0.0
