# Referto S4Y — Wiki

Benvenuto nella Wiki di **Referto S4Y** (`match-report-parser-ios`), l'app iOS realizzata in **React Native + Expo + TypeScript** per estrarre i dati di gara dai documenti arbitrali AIA/FIGC tramite **Gemini API** e compilare automaticamente la **bozza** del referto sul portale **Sinfonia4You**.

> **Nota di sicurezza fondamentale:** l'app salva esclusivamente la **bozza** su Sinfonia4You (`Salva Scheda` e `Salva Tutto`). Non clicca **mai** `Invia al G.S.`, `INVIA REFERTO` né pulsanti di eliminazione: la verifica finale e l'invio restano sempre sotto il controllo manuale dell'arbitro.

---

## Flusso di lavoro in 3 passi

1. **Passo 1/3 — Carica i 4 documenti**
   Scatta una foto o carica il PDF di **Mod. 2**, **Distinta Casa**, **Distinta Fuori** e **Taccuino Arbitrale**. Le immagini vengono compresse automaticamente sotto `1 MB` (limite di Sinfonia4You).
2. **Passo 2/3 — Estrazione AI e Revisione guidata**
   **Gemini** (`gemini-3.8-flash` con fallback automatico) estrae dati gara, durate/recuperi, reti (inclusi rigori `R`), provvedimenti disciplinari, sostituzioni e soli tesserati coinvolti. L'arbitro verifica i dati ed è guidato a inserire la descrizione obbligatoria per eventuali **espulsioni**.
3. **Passo 3/3 — Compilazione bozza su Sinfonia4You**
   La WebView interna accede a Sinfonia4You, individua la gara in *Gestione Referti*, compila le **schede 1–9**, allega i **3 documenti ufficiali** (escluso il taccuino) e salva la bozza con **`Salva Tutto`**.

---

## Indice della Wiki

- [[Installazione e Configurazione]] — Avvio su iPhone con Expo Go / EAS Update, Gemini API Key, credenziali opzionali e default referto.
- [[Guida Operativa]] — Guida passo-passo alle 3 schermate dell'app (Caricamento, Revisione, Compilazione su Sinfonia4You).
- [[Architettura Tecnica]] — Stack tecnologico, struttura del codice (`src/`), pipeline AI con JSON Schema e motore di automazione WebView.
- [[Sicurezza e Privacy]] — Keychain iOS (`expo-secure-store`), vincoli anti-invio, note GDPR e disclaimer.
- [[Sviluppo Locale e Risoluzione Problemi]] — Sviluppo da Windows, aggiornamenti OTA con EAS Update, build iOS standalone e troubleshooting.