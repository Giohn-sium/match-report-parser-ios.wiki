# Architettura Tecnica

## Stack tecnologico

| Componente | Tecnologia / Versione |
|---|---|
| Framework | React Native `0.88.1` + React `19.3.0` |
| Piattaforma | Expo SDK `58` (`^58.1.1`), `expo-updates` (EAS Update) |
| Linguaggio | TypeScript `~6.0.3` |
| WebView & Automazione | `react-native-webview` `14.0.1` |
| Storage sicuro | `expo-secure-store` (iOS Keychain) |
| Gestione media & file | `expo-image-picker`, `expo-image-manipulator`, `expo-document-picker`, `expo-file-system` |
| AI Estrazione | Google Gemini Interactions API (`v1beta/interactions`) |

---

## Struttura del repository

```text
├── App.tsx                               # Orchestrazione dei 3 step (upload → review → sinfonia) e SettingsModal
├── app.json                              # Configurazione Expo, permessi iOS, EAS projectId e runtimeVersion
├── eas.json                              # Profili EAS Build (development, preview, production)
└── src/
    ├── components/
    │   └── SettingsModal.tsx             # Gestione API Key, credenziali S4Y e default referto
    ├── constants/
    │   └── sinfoniaSchema.ts             # URL Sinfonia4You, codici documenti, ruoli dirigenti e tabelle motivi
    ├── screens/
    │   ├── UploadScreen.tsx              # Passo 1: acquisizione 4 documenti e anteprima
    │   ├── ReviewScreen.tsx              # Passo 2: revisione CRUD completa e validazione espulsioni
    │   └── SinfoniaWebViewScreen.tsx     # Passo 3: WebView Sinfonia4You, stato fasi e log live
    ├── services/
    │   ├── fileProcessor.ts              # Picker camera/galleria/PDF e compressione adattiva < 950 KB
    │   ├── geminiExtractor.ts            # Prompt arbitrale, JSON Schema, chiamate API con retry e fallback
    │   ├── secureSettings.ts             # Wrapper Keychain iOS con migrazione e verifica lettura
    │   └── sinfoniaAutomation.ts         # Script JS iniettato nella WKWebView (4 fasi + schede 1–9)
    └── types/
        └── referto.ts                    # Tipi TypeScript per RefertoData, documenti, eventi e log
```

---

## Pipeline AI (`src/services/geminiExtractor.ts`)

- **Endpoint:** `POST https://generativelanguage.googleapis.com/v1beta/interactions` con header `x-goog-api-key` e `store: false`.
- **Output strutturato:** impone `response_format` di tipo `application/json` validato da `REFERTO_JSON_SCHEMA` (`match`, `duration`, `players`, `staff`, `goals`, `disciplinary`, `substitutions`, `warnings`).
- **Input multimodale:** invia il prompt di sistema AIA/FIGC seguito dai 4 documenti in base64 (`type: "document"` per `application/pdf`, `type: "image"` per `image/jpeg`/`image/png`).
- **Catena di fallback e retry:**
  1. `gemini-3.8-flash`
  2. `gemini-4-carbon`
  3. `gemini-3.5-flash-lite`
  4. `gemini-3.1-flash-lite`
  - Per ciascun modello effettua fino a 2 tentativi (con pausa `1800 ms`) in caso di HTTP `429, 500, 502, 503, 504`, passando subito al modello successivo su HTTP `404`.
- **Mappatura abbreviazioni taccuino → `motivoCode`:** il prompt include l'elenco completo dei codici di `src/constants/sinfoniaSchema.ts` (es. `IMP → 2`, `SPA → 3`, `TRAT → 4`, `PRO` calciatore `→ 18`, `PRO` dirigente `→ 57/66`, `DOGSO` amm. `→ 42`, `DOGSO` esp. `→ 50/49`, `GFG → 52`, `CV → 51`, `OFF → 29`, `2A/DA → 30` o `71`).

---

## Motore di automazione WebView (`src/services/sinfoniaAutomation.ts`)

A ogni `onLoadEnd` della `WebView`, `SinfoniaWebViewScreen` pianifica l'iniezione di uno script auto-contenuto protetto da lock `window.__s4yStepRunning` che instrada la pagina in 4 casi:

1. **Case 1 — Login (`#S4YForm` / `#username` / `#password`):** rileva eventuali codici di sicurezza al login (mettendo in pausa l'automazione con `need_user`), chiude l'eventuale modale di benvenuto `#dialog-modal`, inserisce credenziali e invia il form (con guardia `loginAlreadyAttempted` per evitare loop in caso di credenziali errate).
2. **Case 2 — Pagina autenticata esterna a Gestione Referti:** reindirizza a `gestione_referti/default.asp` (con blocco di sicurezza dopo `> 4` redirect consecutivi).
3. **Case 3 — Lista Gare (`gestione_referti/default.asp`):** normalizza i nomi delle squadre rimuovendo accenti e *stop-word* comuni (`ASD`, `SSD`, `CALCIO`, `POLISPORTIVA`, `SAN`, ecc.) per trovare la riga corretta e cliccare `INSERISCI REFERTO` / `MODIFICA REFERTO`.
4. **Case 4 — Editor Referto (`nuovo_inserimento/default.asp`):**
   - Compila e salva in sequenza **Svolgimento**, **Sicurezza**, **Liste Gara**, **Durata**, **Reti**, **Disciplina**, **Sostituzioni**, **Note** (se compilate) e **Allegati**.
   - **Quirk Sinfonia4You gestiti automaticamente:**
     - **Aggiunta persona mancante (`#add_persona`):** lascia intenzionalmente vuoti *Matricola* e *Luogo di Nascita* prima di cliccare `Conferma`.
     - **Minuti oltre il 45°:** mappa `minute <= 45` sulle opzioni `data-tipo="G"` e `minute > 45` sui minuti di recupero `data-tipo="R"` (`minNum - 45`).
     - **Caricamento allegati:** ricostruisce oggetti `File` da base64 tramite `DataTransfer` e li assegna agli `input[type="file"]` prima di cliccare `ALLEGA`.
     - **Salvataggio finale:** clicca **`Salva Tutto`** e notifica la UI con `postDone(true, ...)`.