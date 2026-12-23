# Deploy patch 13 — LevelUp complet (include 11 + 12)

## Ce aduce
- **Efecte**: particule + "+XP" plutitor la fiecare quest bifat; confetti la level-up.
- **TODAY strip** sus pe QUESTS: salut dupa ora, ziua PPL (PUSH/PULL/LEGS/REST) cu nr. de exercitii, chip-uri mese/exercitii/streak, somnul de azi-noapte.
- **Loader nou** la pornire (SYSTEM · INITIALIZING HUNTER).
- **Optimizare**: bundle minificat (384 KB → 266 KB), pornire mai rapida; fonturile se preincarca.
- Tot ce era in 11 si 12: fonturi Rajdhani + JetBrains Mono, text mai mare, fundal cu lumini, navigatie jos, glow animat pe cardul Hunter, shimmer pe bare, quest-uri cu dunga pe stat si bifa animata.

## Pasi
1. GitHub → `LevelupV4` → inlocuieste **ambele** fisiere: `app.compiled.js` si `index.html`. Commit.
2. Asteapta 1-2 min, inchide complet aplicatia de pe Home Screen si redeschide-o.
3. Reconectarea Drive se face din pill-ul de sus (☁ · tap), daca iti cere.
