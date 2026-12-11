# Installazione e Configurazione

## 1. Installazione su iPhone (Modalità sempre attiva via Expo Go + EAS Update)

L'app è distribuita su **Expo Cloud (`EAS Update`)** e può essere usata su iPhone anche in **4G/5G a PC spento**:

1. Installa **Expo Go** sull'iPhone dall'App Store.
2. Apri il QR code o il link permanente presente nel repository nei file `INSTALLAZIONE_IPHONE_QR.md` / `INSTALLAZIONE_IPHONE_QR.html` (oppure `expo-cloud-qr.png`).
3. Alla prima apertura, consenti i permessi iOS quando richiesti:
   - **Fotocamera** (`NSCameraUsageDescription`) — per fotografare Mod. 2, distinte e taccuino.
   - **Libreria Foto** (`NSPhotoLibraryUsageDescription`) — per selezionare immagini già salvate.

---

## 2. Configurazione iniziale nell'app (`Impostazioni`)

Tocca **Impostazioni** in alto a destra nella barra superiore dell'app per configurare:

### A. Gemini API Key (obbligatoria)
- Serve per l'estrazione strutturata dei 4 documenti.
- Puoi crearne una gratuitamente su [Google AI Studio](https://aistudio.google.com/apikey).
- Una volta salvata, l'app verifica la scrittura nel Keychain iOS e mostra il badge **Salvata ✓**.

### B. Credenziali Sinfonia4You (opzionali)
- **Codice Meccanografico / Utente** e **Password Sinfonia4You**.
- Se salvate, l'app esegue automaticamente il login, apre *Gestione Referti*, individua la gara e avvia la compilazione.
- Se lasciate vuote, puoi accedere manualmente nella WebView interna: dopo il login l'automazione riprende comunque in autonomia.
- **Formato password:** l'app valida che la password contenga solo lettere, numeri, punti (`.`), trattini (`-`) e underscore (`_`) e rispetti MAIUSCOLE/minuscole.

### C. Default Referto
Puoi impostare i valori predefiniti applicati automaticamente a ogni nuovo referto:

| Impostazione | Valore predefinito | Opzioni disponibili |
|---|---|---|
| **Intervallo predefinito** | `10` minuti | Numero intero (≥ 0) |
| **Svolgimento** | `Disputata Regolarmente` (`1`) | Disputata Regolarmente (`1`), Disputata Con Sospensioni (`2`) |
| **Misure d'Ordine** | `Adeguate senza Forza Pubblica` (`2`) | Adeguate/Inadeguate con o senza Forza Pubblica (`1`–`4`) |
| **Ambulanza** | `NON Presente` (`2`) | Presente (`1`), NON Presente (`2`) |

Tutte le impostazioni sono salvate localmente nel **Keychain cifrato di iOS** tramite `expo-secure-store`.