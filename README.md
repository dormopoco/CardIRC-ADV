
# CardIRC ADV

Client IRC gratuito per **M5Stack Cardputer ADV (K132-Adv)**. Cerca canali, entra e chatta con la tastiera del dispositivo.

**Versione attuale: 0.2.0 beta 6 · firmware USB · ESP32-S3 / flash 8 MB.**

## Scarica

**[Scarica il pacchetto completo 0.2.0 beta 6](https://github.com/dormopoco/CardIRC-ADV/releases/download/v0.2.0-beta.6/CardIRC-ADV-Pubblico-v0.2.0-beta.6.zip)**

[Pagina della release](https://github.com/dormopoco/CardIRC-ADV/releases/tag/v0.2.0-beta.6) · [SHA-256](https://github.com/dormopoco/CardIRC-ADV/releases/download/v0.2.0-beta.6/CardIRC-ADV-Pubblico-v0.2.0-beta.6.zip.sha256) · [Guida rapida](GUIDA-RAPIDA.md)

L'archivio è di circa 105 MiB: include firmware, istruzioni, licenze e materiale per ricollegare le librerie. L'applicazione da scrivere nella flash è di circa **1,3 MB**. Il pacchetto completo contiene i materiali LGPL insieme al firmware.

## Cosa puoi fare

- Display spento con **Fn+D**, mantenendo IRC, messaggi, suoni e salvataggi attivi.
- Interfaccia in Italiano, English, Français, Deutsch, Español.
- Recupero della lingua con G0 per 2 secondi o Ctrl+Alt+L, da ogni schermata.
- Batteria con icona, percentuale e colore progressivo rosso → giallo → verde.
- Accenti italiani e simboli comuni leggibili, con righe e cursore UTF-8 corretti.
- Clic della tastiera, disattivabile e salvato per profilo.
- Scansione Wi-Fi e selezione della rete senza scrivere il nome a mano.
- Connessione automatica a Wi-Fi, IRC e canali salvati all'accensione.
- Elenco reale dei canali, ricerca per nome/argomento e accesso con Invio.
- Finestra server e fino a 12 finestre canale/private, ripristinate al riavvio.
- Lista utenti, chat private, WHOIS e principali comandi IRC.
- TLS con verifica del certificato, SASL PLAIN su TLS, tre profili e log opzionali su microSD.

## Installazione USB

1. Scarica ed estrai **l'intero archivio** della release.
2. Apri il terminale nella cartella estratta e prepara Python/esptool:

```sh
python3 -m venv .venv
.venv/bin/python -m pip install esptool==4.9.0
.venv/bin/python tools/flash.py --list
.venv/bin/python tools/flash.py --port /dev/cu.usbmodemXXXX
```

Sostituisci la porta con quella mostrata da `--list`. Su Windows usa `py -m venv .venv`, `.venv\Scripts\python` e la porta COM appropriata. Se serve entrare in modalità download: interruttore OFF, tieni premuto G0, collega il cavo USB dati e rilascia G0. Per errori di caricamento prova `--baud 115200`.

Lo script usa le tre immagini separate e conserva le preferenze NVS del layout CardIRC. L'immagine unificata `firmware/CardIRC-ADV-USB.bin`, se usata in un altro flasher, va a **0x0** e **reimposta le preferenze**. `application.bin` da solo va a **0x10000**, con bootloader e partizioni compatibili. Nessuna installazione formatta la microSD.

## Uso

Prima configurazione: **Fn+1**, scegli Wi-Fi, inserisci la password e controlla nickname/server. **Invio** salva il campo; **Fn+` (Esc)** esce e applica la configurazione. Le opzioni Si/No cambiano con Invio.

Dagli avvii successivi, accendi e attendi: in alto **AVVIO**, poi **IRC TLS** o **IRC TCP**. I canali lasciati aperti vengono richiesti automaticamente. I vecchi messaggi e le bozze non si ripristinano dopo lo spegnimento.

| Tasto | Funzione |
|---|---|
| Fn+1 | Impostazioni; Esc applica e ricollega |
| Fn+2 | Canali e ricerca |
| Fn+3 | Finestre: Invio apre/entra, Fn+Backspace chiude |
| Fn+4 | Utenti del canale; Invio apre il privato |
| Fn+5 | Aggiorna la lista visualizzata |
| Fn+8 / G0 | Guida / menu |
| Fn+0 | Annulla o scollega; se scollegato, collega |
| Fn+D | Spegne soltanto il display; un tasto o G0 lo riaccende |

**Suono tasti:** il clic è attivo inizialmente, anche su Fn e frecce. Per spegnerlo: Fn+1 → Suono tasti → Invio per No. Resta separato da Notifiche sonore e non si ripete tenendo premuto un tasto.

Le frecce sono Fn+; / Fn+. / Fn+, / Fn+/. Puoi tenerle premute e confermare con Invio anche senza rilasciare Fn. Durante la modifica di un campo salva con Invio o annulla con Esc prima di cambiare schermata.

**Batteria:** icona e percentuale in alto a destra, da rosso (0%) a giallo (50%) a verde (100%), con aggiornamento ogni cinque secondi. La percentuale è una stima di tensione; **?** indica una lettura non disponibile.

**Accenti e simboli:** supportati à è é ì ò ù e le maiuscole italiane, oltre a €, £, ° e altri simboli comuni. Le righe rispettano i confini UTF-8; è previsto un ripiego visivo per messaggi Latin-1/Windows-1252. I simboli mancanti usano **?**; emoji e tutti gli alfabeti Unicode non sono coperti.

## Spegnere il display restando collegati

Tieni premuto **Fn** e premi **D**, oppure scegli **Spegni display (Fn+D)** nel
menu G0. Si spengono retroilluminazione e LCD; **Wi-Fi, IRC, messaggi, notifiche
sonore, riconnessione, salvataggi e log su SD (se abilitati) continuano**.
Anche privati e citazioni lasciano lo schermo buio: lo riaccendi soltanto tu.

**Un tasto qualsiasi o un breve tocco di G0 riaccende soltanto il display**,
senza digitare o inviare nulla. Rilascia tutti i tasti prima di scrivere.
La schermata, il cursore, le bozze e i campi non salvati rimangono disponibili;
G0 premuto due secondi conserva il recupero della lingua. Al riavvio il display
è acceso. Il menu e la guida mostrano la nuova scorciatoia nelle cinque lingue.

Per caricare la batteria, l'interruttore fisico deve restare su **ON**, come
indica [M5Stack](https://docs.m5stack.com/en/arduino/m5cardputer/battery).
Lo spegnimento del display non misura né modifica la corrente di carica;
non è stata misurata una riduzione del tempo di ricarica.

## Lingua / Language

Per scegliere la lingua: **Fn+1 → Lingua / Language**, oppure la stessa voce nel menu G0.
La scelta si salva per tutto il dispositivo e non cambia con il profilo IRC.

**Hai scelto una lingua che non conosci?** Con il firmware già avviato, tieni premuto
**G0 per 2 secondi** oppure premi **Ctrl+Alt+L**. G0 è il piccolo pulsante sul
[bordo superiore del Cardputer](https://docs.m5stack.com/en/arduino/m5cardputer/button).
Il selettore mostra sempre i nomi originali:

**1 Italiano · 2 English · 3 Français · 4 Deutsch · 5 Español**

Premi il numero e poi **Invio** per salvare. **Esc** annulla. Per tornare all’italiano:
**G0 2s → 1 → Invio**. Anche le modifiche non salvate dei campi restano disponibili.
Cambiare lingua mantiene la connessione IRC; i messaggi delle chat non vengono tradotti.

**English:** hold G0 2s or Ctrl+Alt+L; choose 1–5, Enter.  
**Français :** G0 2s ou Ctrl+Alt+L ; choisir 1–5, Enter.  
**Deutsch:** G0 2s halten oder Ctrl+Alt+L; 1–5 wählen, Enter.  
**Español:** mantén G0 2s o Ctrl+Alt+L; elige 1–5, Enter.

## Stato e limiti

È una **beta**, verificata con test automatici di protocollo/cache e **16.660 controlli UI/tastiera**, incluse 5.000 azioni concatenate; avvio e rientro nei canali verificati sul Cardputer. Accenti e colori dell’icona verificati su framebuffer reali con livelli di batteria simulati; il firmware normale legge la batteria del dispositivo. Le prove dei tasti usano la mappa ufficiale ADV con adattatori per PC. Aggiunti **41.390 controlli lingua** su 309 messaggi nelle cinque lingue: transizioni, salvataggio, guasti simulati e recupero da tutte le schermate. Il proprietario ha verificato il cambio English → Italiano con G0 sul dispositivo. **14.162 controlli sul riposo del display** verificano Fn+D nelle dieci schermate, tasti mantenuti, ricezione, notifiche sonore, log e protezione delle bozze. Spegnimento completo e primo tasto senza digitazione confermati dal proprietario sul dispositivo; firmware normale caricato con hash verificato e avvio IRC automatico rilevato. Restano collaudi prolungati, altri dispositivi e prove pratiche Windows/Linux.

Non include tutte le funzioni di mIRC desktop: mancano mSL, DCC/XDCC, trasferimenti file, più reti simultanee e Unicode/emoji completi. La memoria della chat è limitata; la lista utenti conserva al massimo 1.024 nomi. Una rete può nascondere canali o richiedere account, invito o chiave.

Wi-Fi solo a 2,4 GHz; reti Enterprise, WEP e portali web non gestiti. Le password sono visibili durante la modifica e salvate localmente senza cifratura della flash. La CA integrata è ISRG Root X1; per altre radici, file `/irc/ca.pem` su microSD come descritto nel pacchetto.

## Licenza e sorgenti

**Freeware a sorgenti applicativi privati**, Copyright (c) 2026 Paolo. Uso gratuito personale e commerciale secondo [LICENSE.txt](LICENSE.txt). Il repository contiene documentazione e materiali di distribuzione; i sorgenti originali CardIRC non sono pubblicati.

Le librerie conservano le proprie licenze. Il download completo include oggetto applicativo ricollegabile, sorgenti Arduino/M5 e SDK necessari; il procedimento di ricollegamento è stato verificato. Vedi `relink/README.md`, `THIRD_PARTY.md` e `licenses/` **dentro l'archivio della release**. Gli avvisi sono riprodotti anche in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt); l'inventario è [COMPONENTI.json](COMPONENTI.json).

Non distribuire soltanto il binario senza rendere disponibili anche i materiali della stessa versione. Questo progetto non è affiliato al programma mIRC né a M5Stack.

## Segnalazioni

Apri una [Issue](https://github.com/dormopoco/CardIRC-ADV/issues) indicando versione, modello, passaggi, risultato atteso ed errore. Non pubblicare password, dati Wi-Fi, conversazioni private o dump NVS.
