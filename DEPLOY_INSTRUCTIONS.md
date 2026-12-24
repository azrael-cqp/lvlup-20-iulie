# LevelUp V4 · patch 15 "LevelUp complet / antrenor" — 24 dec 2026

## Deploy (GitHub Pages · repo azrael-cqp/LevelupV4)
1. In repo, inlocuieste `app.compiled.js` cu cel din zip (minificat).
2. Inlocuieste `index.html` cu cel din zip (acelasi ca la patch 13/14 — il pui oricum, sa fie sigur).
3. Commit → asteapta 1-2 min → deschide app-ul pe telefon si da refresh (sau inchide/deschide din Home Screen).
4. Prima deschidere: nivelul se recalculeaza pe curba noua (31 → ~34), apare statul DSC, antrenorul citeste `coach-plan.json` si `body-datos.json` din Drive.

## Fisiere noi in Drive (le scrie Claude, nu tu)
- `coach-plan.json` — fazele antrenorului (PRE-VACANTA → VACANTA 30.12–06.01 → REVENIRE 07–11.01 la 90% → BLOC 2 din 12.01 cu tinte).
- `body-datos.json` — raportul Fitdays de joi (masa musculara, grasime, segmental, BMR etc.) + goal 18%.
- `health-datos.json` — ca pana acum (somn/pasi/kcal/puls/HRV/cantar).

## Ce s-a schimbat
- PPL: joi Cable Flyes (in loc de DB Flyes), Overhead Tricep Ext. (in loc de Skull Crushers), Reverse Flyes la cablu.
- Plank (luni/joi) si Hollow Body Hold (marti/vineri) sunt acum exercitii BONUS in ziua de antrenament, cu logger de secunde: doar recompensa (+15 XP VIT), fara penalizare, nu intra in numaratoare (TODAY strip arata x/9).
- Quest-urile bonus de acasa (push-ups, squats, calfblitz etc.) scoase. Raman: suplimente, padel + nou "Recovery chamber" (scaun masaj) +8 XP VIT, fara penalizare.
- Sectiunea fantoma "DAILY TRAINING" scoasa.
- Stats: INT si PER inlocuite cu DSC (disciplina) — +1 cand bifezi 6/6 mese.
- Antrenor in app: banner in TODAY strip cu faza curenta; greutati recomandate 90% in saptamana de revenire; tinte (Bench 112.5 4×5, Row 90, Leg Curls 65, Incline Curls 16) din 12 ian; butonul FAIL SET apare doar cand faza o permite (din 12 ian doar la izolari); vacation mode se activeaza/dezactiveaza singur dupa calendar.
- Trepte reale de greutate: gantere 2 kg (4–50), cablu 2.5 kg (2.5–50), helcometru 5 kg (max 130), bara 2.5 kg. Peste max → mesaj "+reps / tempo".
- XP nou: PR la e1RM +25 XP, prag de tonaj (fiecare 100 t) +50 XP. Curba de nivel aplatizata dupa 30 (A-Rank ~3 luni, S-Rank ~1 an).
- STATS tab refacut: tonaj saptamana/luna/an/total (cu echivalente), tonaj pe saptamana (8 sapt), recompozitie (muschi vs grasime), key lifts pe randuri cu +luna/+trimestru si sparkline (tap → grafic). Scoase: Muscle Rankings, Muscle XP Distribution, Activity 30 days.
- BODY tab: card Body Scan (inele grasime/muschi/visceral/apa cu delta vs saptamana trecuta, masa musculara segmentala, varsta corp, BMR, bara 125 kg → goal) + card poze before/after (se umple cand trimiti pozele).
- HEALTH tab: card mic cu cantarul (greutate · % · muschi) care duce la BODY. Dashboard: cantar cu masa musculara.
- Layout: continutul incepe sub camera (safe-area), pill-ul de sync scos din header → buton ☁ in bara de jos (verde = sincronizat, portocaliu = reconectare); cand e nevoie de reconectare apare un banner sub titlu.
