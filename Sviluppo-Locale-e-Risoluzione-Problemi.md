# Sviluppo Locale e Risoluzione Problemi

## 1. Avvio in locale (sviluppo in tempo reale)

Prerequisiti: **Node.js** sul PC e **Expo Go** sull'iPhone.

```bash
npm install
npm run typecheck
npx expo start --tunnel
```

Scansiona il QR code mostrato nel terminale con la fotocamera dell'iPhone. Se PC e iPhone sono sulla stessa rete Wi-Fi, puoi avviare anche semplicemente con `npm start`.

---

## 2. Pubblicazione aggiornamenti OTA (EAS Update)

Per distribuire nuove modifiche direttamente sull'iPhone senza rigenerare il link o la build:

```bash
npm run publish
```

Lo script esegue `npx eas-cli update --branch production --environment production --non-interactive` con `EAS_NO_VCS=1`.

---

## 3. Build iOS standalone da Windows (Expo EAS Cloud)

Se desideri installare l'app standalone senza Expo Go (richiede un account **Apple Developer** e un account **Expo**):

```bash
npm install -g eas-cli
eas login
eas build -p ios --profile preview
```

Expo esegue la compilazione sui propri server macOS in cloud usando i profili definiti in `eas.json` (`development`, `preview`, `production`).

---

## 4. Risoluzione dei problemi comuni (FAQ)

| Problema | Causa probabile | Soluzione |
|---|---|---|
| **Sinfonia4You chiede un codice di sicurezza** | Controllo di sicurezza al login | L'automazione si mette automaticamente in pausa (`paused`). Inserisci il codice nella WebView e premi Accedi: la compilazione riprenderà da sola. |
| **Accesso automatico non riuscito** | Credenziali errate o maiuscole/minuscole non rispettate | Controlla Codice Meccanografico e Password in **Impostazioni** (oppure accedi manualmente nella WebView). |
| **Gara non trovata automaticamente** | Nome società molto diverso tra Mod. 2 e tabella *Gestione Referti* | Apri manualmente la gara dalla tabella nella WebView e poi premi **Compila Bozza** nella barra superiore. |
| **Errore "Il PDF pesa > 1 MB"** | Sinfonia4You rifiuta allegati oltre `1 MB` | Comprimi il PDF sotto `1 MB` oppure scatta/carica una foto (l'app la comprimerà automaticamente sotto `950 KB`). |
| **Modelli Gemini sovraccarichi (HTTP 429/503)** | Limiti temporanei di quota o carico su Google AI Studio | L'app prova automaticamente 4 modelli in fallback; se tutti rispondono errore, attendi 15–30 secondi e riprova. |
| **Allegato non selezionato automaticamente** | Restrizione WebView sull'assegnazione programmatica `input[type="file"]` | Controlla il pannello **Log**; in caso di avviso, carica manualmente il file dalla scheda **Allegati** nella WebView prima di inviare. |
| **Troppi reindirizzamenti consecutivi** | Sessione scaduta o manutenzione portale AIA | L'app interrompe il loop dopo 4 redirect: naviga manualmente a *Gestione Referti* e premi **Compila Bozza**. |