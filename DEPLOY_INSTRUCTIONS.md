# Solo Leveling - patch8+9: Google Drive sync + lista pending

## Inclus si din lista pending (patch9)
- Vineri LOWER: Romanian Deadlift 3x8-10 inapoi, intre Leg Press si Leg Curls, de la 80kg.
- Luni: Cable Flyes -> Pec Deck. Joi: Cable Flyes -> DB Flyes. Lateral Raises raman, dar 10kg cu tempo 3s coborare. Toate marcate SWAP TEMPORAR 4-6 sapt; istoricul Cable Flyes ramane in liftLog.
- Prag in app: 18% BF (era 20%).
- BONUS_Q "Suplimente zilnice" (VIT, 10xp, fara penalizare), cu orele: 11:00 electroliti+vitamine+B12+omega3 / pre-antrenament Alpha Male+collagen / 16:30 Moleking+omega3 / 20:30 magneziu+omega3 / 22:30 melatonina.
- Mese: 16:30 orez 100g + dulce programat 150-200kcal (150g orez in zilele cu padel); 20:30 shake = ultima masa.
- Calf Raises: nu s-a atins, esti deja la 45kg.
- Cable Woodchoppers: confirmat in deploy, logat din 22 oct.


Fisier de urcat: `app.compiled.js` (inlocuieste pe cel din repo). `index.html` NU se schimba.
Scriptul Google (gsi/client) se incarca singur din app.compiled.js doar cand apesi CONECTEAZA DRIVE.

## Ce face
- Fisier in Drive: `solo-leveling-datos.json` (in Drive-ul contului cu care te loghezi).
- Local ramane IndexedDB (ca pana acum). Cheile localStorage noi: `slv_drive_*` (nu ating `kaizen_*`).
- Fiecare salvare locala pune `updatedAt` si urca in Drive dupa 3 secunde.
- La deschidere si la revenirea in app: trage din Drive INAINTE de reset-ul zilnic/penalizari, ca sa nu se aplice de doua ori.
- Prima legare a unui dispozitiv care are date locale, cand in Drive exista deja fisier cu date: modal "DATE DIFERITE", alegi tu.
- Drive gol vs local cu date: localul castiga mereu, niciodata nu se suprascrie in liniste.
- Token-ul Google expira la 1h: pill-ul devine "APASA PENTRU RECONECTARE"; local se salveaza oricum; la reconectare urca ce e in asteptare.
- SETTINGS > CLOUD SYNC: conecteaza/deconecteaza, sincronizeaza acum, DESCARCA BACKUP (.json), RESTAUREAZA BACKUP.

## Pasi (unul cate unul, confirmi fiecare)
1. TELEFON, app-ul vechi: SETTINGS > GENERATE SAVE CODE > copiaza codul si trimite-ti-l pe WhatsApp/Notes. Asta e backup-ul dinainte de orice.
2. GitHub > repo LevelupV4 > drag-drop `app.compiled.js` peste cel vechi > Commit. Asteapta 2-3 min.
3. TELEFON: inchide app-ul complet (swipe up), redeschide. Sus sub "STARTED APR 13" apare pill-ul gri "CONECTEAZA DRIVE". Datele tale trebuie sa fie neschimbate (level, streak). Daca nu apare pill-ul: Safari privat pe URL + reload, sau asteapta deploy-ul.
4. TELEFON: apasa pill-ul > login Google cu rafa@termprotect.es > Allow. Pill-ul devine "SINCRONIZAT · ora". In Drive apare `solo-leveling-datos.json`. Daca popup-ul de Google nu se intoarce in app-ul de pe Home Screen: deschide aceeasi adresa in Safari, conecteaza acolo, apoi inapoi in app.
5. CALCULATOR: deschide https://azrael-cqp.github.io/LevelupV4/ > pill > login. Nu are date locale, deci ia tot din Drive si se reincarca singur. Verifica level/streak identice cu telefonul.
6. Test: logheaza un set pe telefon > asteapta 5 sec > pe calculator apasa pill-ul (sau schimba tab-ul browserului si revino). Trebuie sa apara.

## Daca ceva merge prost
- SETTINGS > DECONECTEAZA: app-ul ramane exact ca inainte, doar local.
- Codul salvat la pasul 1 se importa cu IMPORT SAVE CODE, ca pana acum.

## Testat (jsdom + fetch mock, 5 scenarii)
- Drive fara fisier -> urca localul; fisier sters din Drive -> PATCH 404 -> recreeaza.
- Drive cu date diferite, dispozitiv nelegat -> modal conflict; "pastreaza aici" urca localul.
- Drive mai nou, dispozitiv legat -> aduce Drive-ul.
- Drive gol dar mai nou vs local cu date -> localul castiga.
- Editare locala -> PATCH dupa 3 s.

## NEtestat (nu se poate aici)
- Popup-ul real Google (GIS) si comportamentul lui in PWA pe iPhone.
- Descarcarea backup-ului pe iOS (ar trebui sa deschida share sheet / Files).
