# 🎯 Habit Tracker — Roadmap di Sviluppo

**Stack:** React + Vite · Tailwind CSS · React Router · date-fns · Recharts

---

## 📌 Milestone 0 — Setup del progetto

- [ ] Crea repo su GitHub (nome chiaro, es. `habit-tracker-react`)
- [ ] Inizializza progetto con Vite (`npm create vite@latest`)
- [ ] Installa e configura Tailwind CSS
- [ ] Installa React Router (`react-router-dom`)
- [ ] Installa `date-fns`
- [ ] Installa Recharts (per dopo, ma meglio averla da subito)
- [ ] Struttura cartelle base:
  ```
  src/
    components/
    pages/
    context/
    hooks/
    utils/
  ```
- [ ] Primo commit: "chore: project setup"
- [ ] Crea file `.gitignore` corretto (node_modules, .env, dist)

> 🟢 **Commit finale milestone:** `milestone 1 done — setup progetto`

---

## 📌 Milestone 1 — Routing e struttura pagine

- [ ] Configura React Router con le route base
- [ ] Crea pagina `Dashboard` (vuota, solo scheletro)
- [ ] Crea pagina `HabitDetail` (vuota, con parametro `:id`)
- [ ] Crea pagina `NewHabit` (vuota)
- [ ] Crea pagina `Stats` (vuota)
- [ ] Crea componente `Navbar` con link di navigazione
- [ ] Layout generale (header + contenuto) con Tailwind
- [ ] Verifica navigazione tra tutte le pagine funzionante

> 🟢 **Commit finale milestone:** `milestone 2 done — routing e struttura pagine`

---

## 📌 Milestone 2 — Data model e gestione stato globale

- [ ] Definisci la struttura dati di una "habit" (vedi modello sotto)
- [ ] Crea `HabitContext` con `useReducer`
- [ ] Implementa azioni base del reducer: `ADD_HABIT`, `TOGGLE_COMPLETION`, `DELETE_HABIT`, `ARCHIVE_HABIT`
- [ ] Collega il Context al componente `App` (Provider)
- [ ] Implementa persistenza su `localStorage` (salvataggio automatico ad ogni modifica)
- [ ] Implementa caricamento iniziale da `localStorage`
- [ ] Testa manualmente: crea/elimina un'abitudine finta e verifica che sopravviva al refresh

**Modello dati di riferimento:**
```js
{
  id: "uuid",
  name: "Leggere 20 minuti",
  icon: "📚",
  color: "#4f46e5",
  frequency: ["mon","tue","wed","thu","fri"], // oppure "daily"
  createdAt: "2026-08-01",
  completions: { "2026-08-01": true, "2026-08-02": false },
  archived: false
}
```

> 🟢 **Commit finale milestone:** `milestone 3 done — data model e stato globale`

---

## 📌 Milestone 3 — Creazione abitudini (form)

- [ ] Costruisci form `NewHabit`: nome, icona/emoji, colore, frequenza
- [ ] Validazione input base (nome obbligatorio, min/max caratteri)
- [ ] Selettore giorni della settimana (per frequenza personalizzata)
- [ ] Collega submit del form al Context (`ADD_HABIT`)
- [ ] Redirect alla Dashboard dopo la creazione
- [ ] Styling completo con Tailwind (form pulito e responsive)

> 🟢 **Commit finale milestone:** `milestone 4 done — form creazione abitudini`

---

## 📌 Milestone 4 — Dashboard e check-in giornaliero

- [ ] Componente `HabitCard` (nome, icona, bottone check)
- [ ] Lista di `HabitCard` nella Dashboard, filtrata per abitudini "di oggi" (in base a `frequency`)
- [ ] Logica toggle completamento giorno corrente
- [ ] Stato visivo: abitudine completata vs da fare (colore/icona diversa)
- [ ] Empty state: messaggio se non ci sono abitudini create
- [ ] Link da ogni card al dettaglio abitudine

> 🟢 **Commit finale milestone:** `milestone 5 done — dashboard e check-in`

---

## 📌 Milestone 5 — Logica streak (la parte più "tricky")

- [ ] Funzione `calculateStreak(habit)` in `utils/`
- [ ] Gestisci correttamente:
  - [ ] Streak giornaliera semplice
  - [ ] Streak con frequenza personalizzata (es. solo lun-mer-ven)
  - [ ] Reset streak se salta un giorno previsto
  - [ ] Fuso orario / data locale corretta (attenzione a `new Date()`)
- [ ] Mostra streak corrente nella `HabitCard`
- [ ] Mostra "record streak" (il massimo mai raggiunto) nel dettaglio
- [ ] Scrivi 2-3 test unitari sulla funzione streak (Vitest) — bonus ma consigliato

> 🟢 **Commit finale milestone:** `milestone 6 done — logica streak`

---

## 📌 Milestone 6 — Vista calendario (stile GitHub contributions)

- [ ] Componente `HabitCalendar` nella pagina di dettaglio
- [ ] Genera griglia giorni con `date-fns` (ultimi 3/6/12 mesi)
- [ ] Colora ogni quadratino in base a completato/non completato
- [ ] Click su un giorno passato → toggle retroattivo del completamento
- [ ] Tooltip al passaggio del mouse con la data
- [ ] Responsive: la griglia si adatta bene su mobile

> 🟢 **Commit finale milestone:** `milestone 7 done — vista calendario`

---

## 📌 Milestone 7 — Statistiche generali

- [ ] Pagina `Stats`: overview di tutte le abitudini
- [ ] Grafico a barre (Recharts): completamenti per settimana/mese
- [ ] Percentuale di completamento totale
- [ ] Confronto tra abitudini (quale va meglio/peggio)
- [ ] Filtro periodo (ultima settimana / mese / anno)

> 🟢 **Commit finale milestone:** `milestone 8 done — statistiche`

---

## 📌 Milestone 8 — Gestione avanzata abitudini

- [ ] Modifica abitudine esistente (edit form)
- [ ] Archivia/riattiva abitudine (senza perdere lo storico)
- [ ] Elimina abitudine (con conferma tipo modale)
- [ ] Vista "abitudini archiviate" separata

> 🟢 **Commit finale milestone:** `milestone 9 done — gestione avanzata`

---

## 📌 Milestone 9 — Polish UI/UX

- [ ] Dark mode (toggle + persistenza preferenza)
- [ ] Animazioni leggere (Framer Motion, opzionale) su check-in e transizioni pagina
- [ ] Loading states dove serve
- [ ] Verifica responsive completa su mobile/tablet/desktop
- [ ] Favicon, title, meta tag di base
- [ ] Controllo accessibilità di base (contrasto colori, focus visibile, alt text)

> 🟢 **Commit finale milestone:** `milestone 10 done — polish UI/UX`

---

## 📌 Milestone 10 — Testing e qualità codice

- [ ] Alcuni test con React Testing Library sui componenti chiave (HabitCard, Form)
- [ ] Pulizia codice: rimuovi console.log, commenti inutili
- [ ] Verifica assenza warning in console
- [ ] Controllo performance base (React DevTools)

> 🟢 **Commit finale milestone:** `milestone 11 done — testing e qualità`

---

## 📌 Milestone 11 — Deploy e presentazione

- [ ] Deploy su Vercel o Netlify
- [ ] Verifica che tutto funzioni in produzione (non solo in locale)
- [ ] Scrivi `README.md` completo: descrizione, screenshot, stack, come avviarlo in locale, link live
- [ ] Aggiungi screenshot/demo GIF nel README
- [ ] Aggiungi link progetto nel CV e su LinkedIn
- [ ] Scrivi post LinkedIn di lancio (prima/dopo, tecnologie usate, cosa hai imparato)

> 🟢 **Commit finale milestone:** `milestone 12 done — deploy e presentazione`

---

## 💡 Consigli extra

- Fai un commit per ogni checkbox completata (non aspettare la fine della milestone), aiuta a mostrare una cronologia di lavoro reale e costante
- Usa branch separati per feature grosse (`feature/streak-logic`, `feature/dark-mode`) e poi merge su `main`
- Se ti blocchi su una milestone per troppo tempo, semplifica: meglio un MVP funzionante che una feature perfetta ma incompleta