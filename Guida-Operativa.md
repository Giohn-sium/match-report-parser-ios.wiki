# Guida Operativa

L'app è organizzata in un percorso lineare in 3 schermate: **Carica → Revisiona → Compila Bozza**.

---

## Passo 1/3 — Caricamento documenti (`UploadScreen`)

Carica tutti e 4 i documenti della partita usando **Fotocamera**, **Foto** (galleria) o **File/PDF**:

| Slot | Documento | Uso | Allegato su Sinfonia4You |
|---|---|---|---|
| 1 | **Mod. 2 (Rapporto Gara)** | Riferimento principale per gara, risultato, sanzioni e cambi | Sì (`tipo = 3`) |
| 2 | **Distinta Società Ospitante (Casa)** | Anagrafiche, documenti e ruoli squadra di casa | Sì (`tipo = 1`) |
| 3 | **Distinta Società Ospitata (Fuori)** | Anagrafiche, documenti e ruoli squadra ospite | Sì (`tipo = 1`) |
| 4 | **Taccuino Arbitrale** | Minuti gol, rigori (`R`), recuperi, 1°T/2°T e codici sanzioni | **No** (solo estrazione AI) |

### Compressione automatica e limiti file
- **Foto:** ridimensionate e compresse in JPEG automaticamente sotto `950 KB` (`MAX_UPLOAD_BYTES = 950_000`) fino a 5 passaggi adattivi (da larghezza `1800 px` / qualità `0.82` fino a `1000 px` / `0.45`), così da rispettare il limite di `1 MB` imposto da Sinfonia4You.
- **PDF:** per i 3 documenti allegati, se un PDF supera `1 MB` (`1.048.576 byte`), l'app blocca il caricamento chiedendo di comprimerlo o scattare una foto. Per il **Taccuino** non viene applicato il blocco di 1 MB perché non viene allegato al portale.

Quando tutti e 4 gli slot mostrano il badge verde con la dimensione in KB, premi **Estrai ed Elabora Dati**.

---

## Passo 2/3 — Verifica e Revisione (`ReviewScreen`)

Dopo l'elaborazione AI, controlla ogni sezione e correggi/aggiungi voci se necessario:

1. **Avvisi AI (`warnings`):** segnala subito eventuali cifre sbiadite o poco leggibili sui documenti (`needsReview`) e ricorda la presenza di espulsioni.
2. **Dati gara e Durata:** verifica campionato, girone, giornata, data, ora inizio, squadre, risultato e minuti di `1° Tempo`, `Recupero 1°T`, `Intervallo`, `2° Tempo`, `Recupero 2°T`.
3. **Liste Gara (Calciatori e Dirigenti coinvolti):**
   - L'AI estrae **solo** i calciatori e dirigenti effettivamente coinvolti in ammonizioni, espulsioni o sostituzioni (sia uscenti sia entranti), filtrabili per **Tutti / Casa / Fuori**.
   - Supporta ruolo **Capitano (`C`) / Vice-Capitano (`V`)** per i titolari, tipo documento (`C.I.` = `1`, `Tess.` = `5`, oppure `Altro`: Patente `2`, Passaporto `3`, Foto Autenticata `4`, Conoscenza Personale `6`, Altro `7`) e ruoli dirigenti ufficiali (`Dirigente Responsabile`, `Assistente di Parte`, `Allenatore`, `Massaggiatore`, `Medico`, `Addetto all'Arbitro`, ecc.).
4. **Reti:** puoi aggiungere, modificare o rimuovere reti (squadra, tempo `1°T`/`2°T`, minuto, switch **Rigore** rilevato dalla sigla `R` sul taccuino). Il punteggio della gara si riallinea automaticamente al numero di reti.
5. **Provvedimenti disciplinari:**
   - Categorie supportate: `Ammonizione Calciatori`, `Espulsione Calciatori`, `Ammonizione Dirigenti`, `Espulsione Dirigenti`.
   - Sul taccuino, la riga orizzontale separa `1° Tempo` (sopra) e `2° Tempo` (sotto).
   - Ogni provvedimento è associato al **codice motivo ufficiale di Sinfonia4You** modificabile da selettore modale.
   - **Blocco di sicurezza espulsioni:** per ogni espulsione (calciatore o dirigente) la descrizione dei fatti è **obbligatoria**; l'app impedisce di avanzare al Passo 3 finché non viene compilata.
6. **Sostituzioni e Note:** modifica uscente/entrante, minuto, tempo ed eventuali `Note Pubblico` / `Note Varie`.

---

## Passo 3/3 — Compilazione Bozza su Sinfonia4You (`SinfoniaWebViewScreen`)

Premendo il pulsante di avanzamento si apre `servizi.aia-figc.it` nella WebView interna:

- **Barra superiore:**
  - `← Revisione`: torna ai dati estratti.
  - `Avvia Automatico` / `Compila Bozza` / `Ferma`: avvia o interrompe in qualsiasi momento lo script di compilazione.
  - `Log (N)`: apre il pannello nero con il log in tempo reale di ogni scheda salvata e di eventuali avvisi.
- **Sequenza automatica:**
  1. Accesso (se credenziali salvate) o pausa in attesa di login manuale o codice di sicurezza.
  2. Navigazione automatica a *Gestione Referti*.
  3. Ricerca della gara tramite i nomi delle due squadre e apertura dell'editor (`nuovo_inserimento/default.asp`).
  4. Compilazione e salvataggio (`Salva Scheda`) delle schede **1. Svolgimento**, **2. Sicurezza**, **3. Liste Gara** (con aggiunta automatica di eventuali tesserati assenti dall'elenco), **4. Durata**, **5. Reti**, **6. Disciplina**, **7. Sostituzioni**, **8. Note** (se presenti) e **9. Allegati** (Distinta Casa, Distinta Fuori, Mod. 2).
  5. Clic finale su **`Salva Tutto`**.
- **Verifica e invio manuale:** controlla tutte le schede nella WebView e premi tu manualmente **`Invia al G.S.`** quando sei sicuro che il referto sia completo.