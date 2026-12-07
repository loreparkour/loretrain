# Loretrain

Webapp leggera per registrare allenamenti e stato fisico a voce, e generare un report settimanale da mandare al fisioterapista.

Un solo file: `index.html`. Nessun backend, nessuna build, nessuna dipendenza esterna.

## Cosa fa

- **Allenamento**: detti un riepilogo grezzo. L'app trascrive, riconosce gli esercizi, estrae serie, ripetizioni e carico, poi ti fa confermare.
- **Come sto**: detti come ti senti fisicamente. Resta come testo libero, catalogato per giorno.
- **Report**: settimana lunedì–domenica, con esercizi, dosage e diario. Copia, condividi o scarica come `.txt`.

Il dizionario include circa 50 esercizi per ginocchio, gamba e anca, con alias italiani. Se un nome non è riconosciuto, puoi sceglierlo o crearne uno nuovo: l'app impara l'alias.

## Privacy e audio

- I dati restano nel browser del telefono (`localStorage`). Nessun account, nessun server.
- **L'app non salva alcun file audio.** Usa la Web Speech API del browser, che restituisce solo testo. Non usa `MediaRecorder`.
- Su Chrome Android la trascrizione vocale invia l'audio ai server Google. I testi restano sul telefono.
- Cancellare i dati del sito cancella le sessioni. Esporta un backup JSON da Impostazioni.

## Pubblicazione

Il microfono richiede HTTPS. Un file aperto con doppio clic (`file://`) non basta.

### GitHub Pages

1. Crea un repository e carica `index.html` nella radice.
2. Settings → Pages → Deploy from a branch → `main` / root.
3. Apri l'URL `https://<utente>.github.io/<repo>/` da Chrome Android.
4. Menu Chrome → **Aggiungi a schermata Home**.

### Netlify Drop

1. Vai su `https://app.netlify.com/drop`.
2. Trascina la cartella che contiene `index.html`.
3. Apri l'URL HTTPS generato da Chrome Android e aggiungilo alla home.

### Test in locale

```bash
python3 -m http.server 8000
```

Poi apri `http://localhost:8000`. Il microfono funziona solo su `localhost` o HTTPS.

## Uso

1. Tocca **Allenamento** e parla: “tre serie da dieci di leg extension con venti chili, poi quattro serie da quindici di sollevamento talloni”.
2. Controlla la tabella. Correggi nomi, serie, ripetizioni, carico.
3. Salva. Se un esercizio non era in elenco, crealo: la prossima volta verrà riconosciuto.
4. Tocca **Come sto** e racconta dolore, gonfiore, mobilità, energia.
5. Apri **Report**, scegli la settimana, aggiungi una nota per il fisio, poi Copia o Condividi.

## Limiti noti

- La trascrizione vocale richiede rete.
- Il riconoscimento italiano non è perfetto con rumore e numeri: la conferma manuale è obbligatoria.
- Il riconoscimento si interrompe se l'app va in background. La trascrizione parziale viene conservata.
- È una scorciatoia sulla home, non una PWA standalone con service worker.
- Il report è testo semplice, non PDF.

## Backup

Impostazioni → **Esporta backup** genera `loretrain-backup-YYYY-MM-DD.json`.

Per ripristinare: **Importa backup**. L'import sostituisce tutti i dati attuali.
