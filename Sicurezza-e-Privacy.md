# Sicurezza e Privacy

## Archiviazione locale cifrata (Keychain iOS)

- La **Gemini API Key**, le eventuali **credenziali Sinfonia4You** e le **preferenze predefinite** sono salvate esclusivamente sul dispositivo tramite `expo-secure-store` (`src/services/secureSettings.ts`).
- Configurazione Keychain:
  - `keychainService: "com.personale.refertos4y"`
  - `keychainAccessible: SecureStore.AFTER_FIRST_UNLOCK`
- Ogni salvataggio esegue una verifica immediata in lettura (`setAndVerify`) per garantire che i dati siano stati memorizzati correttamente.
- Nel repository non sono presenti credenziali, chiavi API né dati di gare reali.

---

## Flusso dei dati e nessun server intermedio

L'app comunica direttamente dal dispositivo solo con:
1. **Google Gemini API** (`generativelanguage.googleapis.com/v1beta/interactions`) con parametro `store: false`, per estrarre il JSON dai 4 documenti caricati.
2. **Sinfonia4You** (`servizi.aia-figc.it`) all'interno della WebView locale, per compilare e salvare la bozza.

Non esiste alcun backend intermedio né telemetria di terze parti.

---

## Protezioni integrate contro invii o cancellazioni accidentali

Nel motore di automazione (`src/services/sinfoniaAutomation.ts`), la funzione `findButton` applica una blacklist esplicita via regex che **impedisce** allo script di selezionare o cliccare pulsanti contenenti:

- `Invia al G.S.`
- `INVIA REFERTO`
- `Elimina`
- `Rimuovi Persona`
- `Cancella`
- `Rimuovi`

Inoltre, l'app blocca il passaggio alla WebView se almeno una espulsione non dispone della descrizione dei fatti compilata manualmente dall'arbitro.

---

## Privacy / GDPR e Disclaimer

- **Trattamento dati con Gemini API:** distinte e rapporti di gara contengono dati personali (nominativi, date di nascita, numeri di documento). Prima dell'uso, verifica sempre i termini di utilizzo e le policy sui dati del tuo piano **Google AI Studio** (piano gratuito vs piano a pagamento con esclusione dal training).
- **Disclaimer:** progetto personale indipendente, **non ufficiale** e non affiliato né approvato da **AIA**, **FIGC** o **Sinfonia4You**. L'arbitro rimane l'unico responsabile della verifica di tutti i campi e dell'invio ufficiale del referto al Giudice Sportivo.