# Il Grande Torneo del Mimo

## Installazione passo passo
1. Carica `index.html`, `firebase-config.js`, `firestore.rules` e `frasi-esempio.csv` nella radice del repository GitHub. Non caricare password.
2. Firebase Console > Firestore Database > Regole: incolla il contenuto di `firestore.rules` e pubblica. Fallo solo dopo aver verificato che l'UID amministratore nel file sia corretto.
3. Firebase Authentication: abilita accesso anonimo ed Email/Password. L'account organizzatore deve avere UID `aiHdn23zMcQRzqd8OYjjXafgfB82`.
4. GitHub > Settings > Pages > Deploy from a branch > main / root > Save.
5. Apri il sito in modalità Organizzatore e accedi con email e password. Inserisci squadre e punteggi e salva: questo crea il documento del torneo.
6. Su un altro dispositivo apri la modalità Mimo. Il mimo comunica il proprio codice dispositivo all'organizzatore.
7. L'organizzatore importa il CSV, estrae una frase e inserisce il codice dispositivo del mimo, poi clicca `Invia frase al mimo`.
8. Il mimo preme `Mostra la frase assegnata`. Solo quel dispositivo autenticato può leggere il documento segreto.
9. Al termine, l'organizzatore chiude il torneo, salva i candidati e apre le votazioni.

## CSV
Intestazioni obbligatorie: `frase,indizi`. `indizi` è un link HTTPS facoltativo. Le frasi sono conservate nella sessione del browser organizzatore e **non** nel documento pubblico Firestore; reimporta il CSV se ricarichi la pagina. Il link degli indizi viene trasmesso solo al mimo designato.

## Sicurezza e limiti
- Le regole Firestore consentono solo all'UID amministratore di modificare il torneo e assegnare frasi.
- Il documento segreto del mimo è leggibile solo dal relativo UID e dall'organizzatore. Il pubblico non può leggerlo.
- I voti sono unici per UID e categoria; un utente può aggirare il limite cambiando browser o identità anonima. Per un voto per persona servono codici monouso e controllo server.
- L'organizzatore deve raccogliere il codice dispositivo del mimo. La condivisione di questo codice **non** dà accesso al segreto senza autenticarsi come quel dispositivo.
- Chiunque può leggere il tabellone con accesso anonimo, se conosce il codice torneo. Non inserire dati personali riservati nel tabellone.
- La configurazione web Firebase è pubblica per definizione; non inserire password in `firebase-config.js`.
