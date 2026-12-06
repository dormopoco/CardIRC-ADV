# Modifiche

## 1.0.0 — 5 dicembre 2026

Prima versione stabile per Cardputer ADV K132-Adv, ESP32-S3 / 8 MB.
Mantiene le funzionalità della beta 6, senza nuove funzioni durante il collaudo:
lista e ricerca canali, chat e privati, finestre salvate, connessione automatica,
cinque lingue con recupero, batteria e riposo del display tramite Fn+D.
Numero di versione centralizzato e aggiornato sul display e nella diagnostica.

Il rapporto VERIFICA.md distingue test automatici, prove sul dispositivo e
conferma del proprietario di almeno 8 ore continuative senza blocchi o riavvii.
L'immagine unificata reimposta le preferenze; tools/flash.py con immagini
separate conserva le impostazioni. Restano i limiti funzionali dichiarati.


## 0.2.0 beta 6 — 2 dicembre 2026

- Voce Spegni display nel menu G0 e scorciatoia globale Fn+D: retroilluminazione e LCD in riposo, Wi-Fi/IRC e ricezione sempre attivi. Nessun avvio automatico a schermo spento.
- Qualsiasi tasto o G0 riaccende soltanto il display; la combinazione completa e le ripetizioni vengono assorbite fino al rilascio, evitando invii, cancellazioni o disconnessioni involontarie. Bozze, cursore e campi non salvati conservati; recupero lingua G0 per due secondi sempre disponibile.
- Lo schermo resta spento anche per privati e citazioni: soltanto un tasto o G0 lo riaccende. Messaggi, suoni, notifiche, riconnessione, salvataggi e log continuano secondo le impostazioni esistenti.
- Citazioni riconosciute sul nickname completo e sulla mappatura IRC del server, evitando falsi avvisi per nomi contenuti in altre parole o nickname.
- Attesa del controller LCD gestita senza bloccare il ciclo della rete; nessun invio di framebuffer durante il riposo. Etichette e guida aggiornate nelle cinque lingue.

## 0.2.0 beta 5 — 30 novembre 2026

- Interfaccia in italiano, inglese, francese, tedesco e spagnolo: menu, impostazioni, guida, stati ed errori generati dall’applicazione. Chat e contenuti IRC non vengono tradotti.
- Selettore con nomi nativi e numeri fissi, conferma con Invio e annullamento con Esc. Accesso globale con Ctrl+Alt+L o G0 premuto due secondi, anche da un campo non salvato.
- Lingua salvata per dispositivo in un record separato dai profili IRC. Nessun cambio del formato dei profili e nessuna riconnessione per cambiare lingua.
- Prima installazione senza Wi-Fi: selezione della lingua prima della configurazione. Recupero sempre accessibile, errori di salvataggio espliciti e rilascio di G0 senza apertura accidentale del menu.
- Catalogo verificabile con cinque traduzioni per messaggio, controllo delle chiavi e dei glifi; test di tutte le transizioni tra lingue e delle vie di recupero.

## 0.2.0 beta 4 — 30 novembre 2026

- Icona batteria e percentuale nella testata, riempimento proporzionale e colore progressivo rosso → giallo → verde; aggiornamento ogni cinque secondi anche a schermo fermo e stato sconosciuto esplicito.
- Corretto il collegamento tra Unicode e i glifi del font, con aggiunte originali per maiuscole italiane accentate ed euro.
- Righe, ritagli, avvisi e cursore misurati in caratteri; nessun taglio a metà di una sequenza UTF-8. Accenti decomposti comuni ricomposti per la visualizzazione.
- Ripiego di sola visualizzazione per testi Latin-1/Windows-1252 di vecchi client; byte originali di protocollo e log conservati.

## 0.2.0 beta 3 — 29 novembre 2026

- Breve clic a ogni nuova pressione della tastiera, inclusi modificatori, frecce e Invio, in tutte le schermate. Rilascio e ripetizione automatica restano silenziosi.
- Opzione Suono tasti, inizialmente attiva e salvata per profilo. Notifiche sonore controlla separatamente gli avvisi dei messaggi; i due suoni usano canali audio distinti.
- Migrazione dei profili precedenti senza cambiare gli indici dei campi esistenti; controlli su tutti i 56 tasti nelle nove schermate, pressioni mantenute, combinazioni Fn, salvataggio e guasti simulati.

## 0.2.0 beta 2 — 29 novembre 2026

- Avvio automatico completo Wi-Fi → IRC → canali, attivo anche dopo migrazione dalla beta 1. Fn+0 annulla/scollega; navigare nelle finestre non annulla l’avvio.
- Modifiche di rete salvate mentre si configura; uscendo dalle impostazioni vengono applicate con riconnessione automatica e avviso esplicito.
- Opzioni Si/No con Invio, validazione dei campi e protezione delle modifiche non salvate dalle scorciatoie e da G0.
- Invio nelle finestre apre il privato o entra nel canale; ingresso differito quando IRC sta collegandosi, richieste duplicate evitate e timeout espliciti per JOIN e NAMES.
- Stati AVVIO/IRC TLS/IRC TCP, attesa ingresso distinta dall’assenza e indicazione corretta per i privati. Errori di rete visibili anche fuori dalla finestra server.
- Fn+Invio funziona anche con Fn ancora premuto. Frecce e Backspace si ripetono quando tenuti premuti; Invio, Fn+0 e chiusura finestre restano singole azioni. Pagine coerenti in menu e finestre.
- Cronologia senza perdita della bozza corrente, errori/comandi invalidi senza perdita del testo, cursore/cancellazione UTF-8 e scorrimento limitato alla cronologia reale.
- Browser aperto prima della connessione: LIST iniziale appena pronto; un filtro senza risultati non provoca download inutili della cache valida.
- Test estesi alla mappa ufficiale ADV, combinazioni di tasti in tutti i menu, nove scenari di avvio e 5.000 azioni concatenate con errori di salvataggio simulati.

## 0.2.0 beta 1 — 29 novembre 2026

- Ripristino di canali, privati, chiavi e finestra selezionata dopo il riavvio, separato per profilo e associato al server.
- Chiusura dalla lista con Fn+Backspace, gestione di JOIN tardivi, distinzione tra PART e rientro automatico.
- Preferenze salvate in un unico record verificato, migrazione da 0.1.x, errori di memoria espliciti e meno scritture ripetute.
- Download e indicizzazione canali a blocchi, lettura TSV limitata e pagina di otto risultati in cache. Recupero della lista precedente anche in caso di rinomina fallita.
- PING/PONG e registrazione hanno una coda distinta dalla chat. Nickname alternativi univoci anche con nomi lunghi, limite delle risposte CAP e gestione SASL già autenticato.
- Meno copie nel confronto nickname/ordinamento utenti; bozze conservate anche quando fallisce un comando inviato.
- Ridotta la conservazione di password nei log e nella cronologia dei comandi ai servizi noti.
- Test con sanitizzatori estesi alle preferenze, alle finestre e ai flussi dell’applicazione effettiva; collaudo su Cardputer con server IRC TLS locale.

## 0.1.7

Wi-Fi automatico all’accensione dal profilo salvato; IRC avviato manualmente con Fn+0.

## 0.1.6

Password visibili durante la modifica e mascherate nel riepilogo, su richiesta del proprietario.

## 0.1.4–0.1.5

Scansione Wi-Fi asincrona, selezione rete, ordine per segnale, deduplicazione, salvataggio autenticazione. Collaudo e correzione dell’attesa radio sul dispositivo. Upload factory senza scrivere boot_app0 nella NVS.

## 0.1.1–0.1.3

Orientamento corretto per M5GFX 0.3.0, verifica tastiera ADV e testo principale ingrandito del 50%, con impaginazione adeguata.

## 0.1.0

Prima implementazione di browser canali, ricerca, chat, finestre, utenti, profili, TLS/SASL e installazione USB.
