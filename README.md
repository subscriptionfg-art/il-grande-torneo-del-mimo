# 🎭 Il Grande Torneo del Mimo

Versione per GitHub Pages + Firebase, predisposta per il progetto `il-grande-torneo-del-mimo`.

## Installazione (solo due operazioni)

1. **GitHub:** estrai lo ZIP e carica `index.html`, `firebase-config.js`, `firestore.rules`, `frasi-esempio.csv` e questo `README.md` nella radice del repository, sostituendo i file esistenti. GitHub Pages pubblica automaticamente la nuova versione.
2. **Firebase:** Firestore Database → Regole → sostituisci tutto con il contenuto di `firestore.rules` → Pubblica. Verifica prima che l'UID amministratore sia il tuo.

Non devi ricreare Firebase, l'account organizzatore o il sito.

## Utilizzo durante la serata

- **Pubblico:** apre il sito, seleziona Pubblico, scrive il nome e clicca **Iscriviti**. Non deve registrare un account.
- **Organizzatore:** seleziona Organizzatore e accede con email/password Firebase. Vede gli iscritti e clicca **Inizia torneo: estrai 8 giocatori**.
- **Mimo:** seleziona Mimo e comunica all'organizzatore il codice dispositivo mostrato. L'organizzatore importa il CSV, estrae la frase, inserisce il codice del mimo e clicca **Invia frase al mimo**.
- **Sfida:** l'organizzatore clicca **Estrai prossima squadra** (4 nuovi iscritti) per mostrare chi entrerà. Inserisce i punti, clicca **Salva punteggi**, poi **Conferma vincitore e prossima sfida**. Chi perde viene eliminato, chi vince resta. Non ci sono ripetizioni.
- **Finale:** quando non restano 4 persone disponibili, salva il risultato dell'ultima sfida e clicca **Termina torneo**. Poi usa **Usa tutti i giocatori estratti**, **Salva candidati**, **Apri votazioni**. Il pubblico vota i premi, l'organizzatore consulta i risultati.

## CSV

Carica un CSV UTF-8 con intestazioni `frase,indizi`. `indizi` può essere vuoto oppure un URL HTTPS. Usa `frasi-esempio.csv` come modello. Le frasi sono mantenute nella sessione del browser dell'organizzatore, non nel documento pubblico. Se aggiorni la pagina, reimporta il CSV.

## Limiti da conoscere

- Il nome di un iscritto è associato all'identità anonima Firebase del browser. Una persona che usa un altro browser può iscriversi di nuovo. Il limite di un voto per categoria vale **per identità Firebase**, non per persona fisica.
- Il pubblico può vedere i nomi dei giocatori estratti: chiedi ai partecipanti di usare solo il nome o un soprannome.
- La frase e il link sono in un documento Firestore leggibile solo dal dispositivo mimo assegnato e dall'organizzatore.
- Per assegnare la frase devi copiare il codice del dispositivo del mimo. Non condividere la password dell'organizzatore.
- Non eliminare il database esistente. Le iscrizioni e le squadre del vecchio torneo di prova possono essere presenti: usa un nuovo codice torneo, per esempio `serata-mimo-finale`, su tutti i dispositivi.
- Le regole Firestore devono essere pubblicate **prima** di provare l'iscrizione.
- Non è un sistema anti-frode per premi di valore economico: per quello servono codici monouso e controllo server.

## Novità: QR, mimo nominato e giocatori manuali
- Barra superiore per passare velocemente tra **Organizzatore**, **Pubblico** e **Mimo**. L'accesso organizzatore rimane attivo nel browser, finché non esci.
- **Aggiungi partecipante** consente di registrare chi non ha smartphone. Puoi rinominare o eliminare i partecipanti manuali non ancora estratti.
- **Aggiungi 8 giocatori di prova** crea iscritti fittizi; rimuovili prima del torneo.
- **Mostra QR pubblico** genera il QR fisso per iscrizione e tabellone.
- Per il mimo: importa il CSV, estrai una frase, scegli il giocatore dal menu **Nomina il mimo**, poi clicca **Genera QR della frase**. Il QR dura 10 minuti; puoi revocarlo. In alternativa **Mostra frase sul mio dispositivo** per chi non ha telefono.
- Il QR è un link riservato: chiunque lo possieda può leggere la frase finché è valido. Mostralo solo al mimo. Il QR utilizza la libreria JavaScript `qrcodejs` caricata da cdnjs; richiede una connessione Internet.
- Pubblica le nuove regole `firestore.rules` per abilitare i QR temporanei e le iscrizioni manuali.
