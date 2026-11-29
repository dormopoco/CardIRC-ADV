# CardIRC ADV

Client IRC gratuito per **M5Stack Cardputer ADV (K132-Adv)**. Cerca canali, entra e chatta con la tastiera del dispositivo.

**Versione attuale: 0.2.0 beta 3 · firmware USB · ESP32-S3 / flash 8 MB.**

## Scarica

**[Scarica il pacchetto completo 0.2.0 beta 3](https://github.com/dormopoco/CardIRC-ADV/releases/download/v0.2.0-beta.3/CardIRC-ADV-Pubblico-v0.2.0-beta.3.zip)**

[Pagina della release](https://github.com/dormopoco/CardIRC-ADV/releases/tag/v0.2.0-beta.3) · [SHA-256](https://github.com/dormopoco/CardIRC-ADV/releases/download/v0.2.0-beta.3/CardIRC-ADV-Pubblico-v0.2.0-beta.3.zip.sha256) · [Guida rapida](GUIDA-RAPIDA.md)

L'archivio è di circa 105 MiB: include firmware, istruzioni, licenze e materiale per ricollegare le librerie. L'applicazione da scrivere nella flash è di circa **1,3 MB**. Il pacchetto completo contiene i materiali LGPL insieme al firmware.

## Cosa puoi fare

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

**Suono tasti:** il clic è attivo inizialmente, anche su Fn e frecce. Per spegnerlo: Fn+1 → Suono tasti → Invio per No. Resta separato da Notifiche sonore e non si ripete tenendo premuto un tasto.

Le frecce sono Fn+; / Fn+. / Fn+, / Fn+/. Puoi tenerle premute e confermare con Invio anche senza rilasciare Fn. Durante la modifica di un campo salva con Invio o annulla con Esc prima di cambiare schermata.

## Stato e limiti

È una **beta**, verificata con test automatici di protocollo/cache e **16.641 controlli UI/tastiera**, incluse 5.000 azioni concatenate; avvio, rientro nel canale e clic dei tasti verificati sul Cardputer. Le prove dei tasti usano la mappa ufficiale ADV con adattatori per PC. Restano collaudi prolungati, altri dispositivi e prove pratiche Windows/Linux.

Non include tutte le funzioni di mIRC desktop: mancano mSL, DCC/XDCC, trasferimenti file, più reti simultanee e Unicode/emoji completi. La memoria della chat è limitata; la lista utenti conserva al massimo 1.024 nomi. Una rete può nascondere canali o richiedere account, invito o chiave.

Wi-Fi solo a 2,4 GHz; reti Enterprise, WEP e portali web non gestiti. Le password sono visibili durante la modifica e salvate localmente senza cifratura della flash. La CA integrata è ISRG Root X1; per altre radici, file `/irc/ca.pem` su microSD come descritto nel pacchetto.

## Licenza e sorgenti

**Freeware a sorgenti applicativi privati**, Copyright (c) 2026 Paolo. Uso gratuito personale e commerciale secondo [LICENSE.txt](LICENSE.txt). Il repository contiene documentazione e materiali di distribuzione; i sorgenti originali CardIRC non sono pubblicati.

Le librerie conservano le proprie licenze. Il download completo include oggetto applicativo ricollegabile, sorgenti Arduino/M5 e SDK necessari; il procedimento di ricollegamento è stato verificato. Vedi `relink/README.md`, `THIRD_PARTY.md` e `licenses/` **dentro l'archivio della release**. Gli avvisi sono riprodotti anche in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt); l'inventario è [COMPONENTI.json](COMPONENTI.json).

Non distribuire soltanto il binario senza rendere disponibili anche i materiali della stessa versione. Questo progetto non è affiliato al programma mIRC né a M5Stack.

## Segnalazioni

Apri una [Issue](https://github.com/dormopoco/CardIRC-ADV/issues) indicando versione, modello, passaggi, risultato atteso ed errore. Non pubblicare password, dati Wi-Fi, conversazioni private o dump NVS.
