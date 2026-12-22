# Deploy patch 10 — Health (Apple Health → Drive → app)

## Ce aduce
- **Dashboard (QUESTS)**: carduri Somn / Pasi / Kcal active / Puls+HRV / Cantar, din Apple Health (Oura, Watch, Fitdays). Verdictele de ieri (✓/✗).
- **Tab nou HEALTH 💓**: grafice 7/14/30 zile (somn deep/REM/core, pasi, kcal, puls, HRV), cantar, lista quest-urilor automate.
- **Quest-uri automate** (judecate a doua zi, cand vin datele; fara penalizare in weekend/vacanta):
  Somn 7h+ (+15 VIT / -15) · 8000 pasi (+10 AGI / -10) · 600 kcal active (+10 STR / -10). Incep cu 23 dec.
- **Somnul si greutatea** intra singure in log-uri (Oura, Fitdays). Modalul de somn si cel de joi nu mai apar.
- Suplimente: doar bifa, fara lista. Mobility: scos. Butonul de jos: **RECONECTARE DRIVE** (in loc de Save Progress).

## Pasi
1. GitHub → repo `LevelupV4` → inlocuieste `app.compiled.js` cu cel din zip (index.html neschimbat). Commit.
2. Asteapta 1-2 min, deschide aplicatia de pe Home Screen.
3. **O singura data**: apasa butonul de jos **RECONECTARE DRIVE** → Google iti cere o permisiune noua (citire Drive). Accepta.
   Fara asta cardurile raman goale ("eroare Drive").
4. Apasa ↻ pe cardul HEALTH daca nu apar datele in 5 secunde.
5. Pe PC la fel: deschide link-ul, RECONECTARE DRIVE o data.

## Cum curg datele
Shortcuts (07:30-07:42) → emailuri in Gmail label Health → Claude (task zilnic 08:05) → `health-datos.json` in Drive → aplicatia il citeste la deschidere (max o data la 20 min, sau ↻).
