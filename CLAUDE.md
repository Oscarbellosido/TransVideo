# TransVideo — resum diari de vídeos de YouTube

App en català que cada dia resumeix els vídeos nous de Juan Ramón Rallo, Pablo Gil, Marc Vidal i Bitcoin al día.
No fa servir API de pagament: els resums els escriu Claude en una tasca programada cada dia (~12:45).

- **App:** https://oscarbellosido.github.io/TransVideo/ (GitHub Pages des de `main`)
- **Repo:** https://github.com/Oscarbellosido/TransVideo (públic)

## Estructura
- `canals.json` — canals (id intern, nom, channel_id de YouTube, color). Per afegir-ne un, cal el `channel_id` (UC…).
- `scripts/baixa.mjs` — llegeix l'RSS de cada canal i desa la transcripció dels vídeos nous a `pendents/<id>.json`. Descarta els shorts (< 3 min).
- `scripts/publica.mjs` — fusiona `pendents/<id>.resum.json`, `pendents/dia.json` i `pendents/setmana.json` amb `dades/resums.json`, regenera `dades/resums.js` i esborra els pendents.
- `transcripcions/` — arxiu LOCAL de totes les transcripcions (`AAAA-MM-DD_canal_id.txt`, amb marques [m:ss]); publica.mjs hi mou el .txt de cada vídeo resumit. No es puja mai (.gitignore). La fa servir també l'app Economia. No tornis a baixar transcripcions de vídeos ja resumits: YouTube bloqueja la IP si es fan moltes peticions (les del 16-24/9 es van reconstruir dels registres locals; les 7 primeres no tenen marques de temps).
- `index.html` — la pàgina. Llegeix `dades/resums.js`, per això funciona amb doble clic (file://). Té àudio (veu del navegador), resum setmanal i enllaços al minut exacte.
- `manifest.json`, `sw.js`, `icon*.png`, `icon.svg` — PWA instal·lable. Si canvies la llista SHELL de sw.js, puja la versió de CACHE.

## Procediment diari (el que fa la tasca programada)
1. `node scripts/baixa.mjs` (primer fa ell mateix `git pull --rebase --autostash`; vídeos dels últims 7 dies que encara no s'han resumit, mai anteriors al 25/9/2026 per decisió de l'usuari, els més antics primer, com a molt 5 per execució
   i 8 s entre vídeos; la resta, l'endemà. Així es recuperen els dies perduts sense provocar el bloqueig de YouTube).
   - Codi de sortida 2 = YouTube bloqueja les transcripcions (pàgina "Sorry"/CAPTCHA): l'script s'atura sense desar res dolent.
     Continua igualment amb els pendents que hi hagi (si n'hi ha) i digues-ho al missatge final. NO ho tornis a provar en bucle.
   - Els shorts descartats es desen a `dades/descartats.json` perquè no es tornin a consultar.
2. Per cada vídeo pendent, llegeix `pendents/<id>.txt` SENCER amb l'eina **Read** (si és llarg, amb offset/limit per trossos;
   té una línia per cada marca [m:ss]) i escriu `pendents/<id>.resum.json` amb l'eina **Write**. El `pendents/<id>.json` té les
   mateixes dades (titol, canal, data, durada, text, descripcio) però en una sola línia: no cal llegir-lo.
   ```json
   { "titol": "el títol del vídeo, copiat EXACTE de la 1a línia del .txt (després de «Canal — »)",
     "resum": "2-3 frases: la tesi del vídeo",
     "punts": [{ "text": "punt clau concret, amb noms i xifres", "t": 754 }],
     "dades": ["xifres clau, 2-4"],
     "conclusio": "què se n'emporta l'espectador / què recomana l'autor",
     "temes": ["3-6 etiquetes curtes en minúscula"] }
   ```
   - `titol` és obligatori: publica.mjs el compara amb el del vídeo i, si no quadra, NO publica el resum (el 29/9/2026 es van
     intercanviar els resums de Marc Vidal i Bitcoin al día). Fes els vídeos d'un en un: llegeix un .txt, escriu el seu
     .resum.json amb el MATEIX id al nom del fitxer, i només després passa al següent.
   - 5-7 punts. `t` = segons des de l'inici del vídeo on es comença a explicar aquell punt: la transcripció porta marques
     `[m:ss]` cada ~30 s; fes servir la marca just anterior al passatge (p. ex. `[12:34]` → 754). Si no ho saps segur, omet `t`.
   - Si `text` és null (sense subtítols), resumeix a partir del títol i la `descripcio`, sense `t`, i digues-ho al resum.
3. Escriu `pendents/dia.json` amb el resum conjunt: `{ "data": "AAAA-MM-DD" (avui), "titular": "...", "punts": ["Tema. Text…"] }`.
   Cada punt comença amb una etiqueta curta acabada en punt o dos punts (la pàgina la posa en negreta).
   Creua els canals: on coincideixen i on discrepen. Si avui no hi ha cap vídeo nou, no l'escriguis.
4. **Resum setmanal**: `baixa.mjs` acaba amb una línia "📅 Avui: AAAA-MM-DD (dia). Resum setmanal: TOCA / no toca".
   Fes-li cas: NO calculis la data ni el dia de la setmana amb cap ordre (date, node -e…): fes servir aquesta línia.
   Si TOCA, escriu `pendents/setmana.json` a partir dels resums (no de les transcripcions) dels vídeos publicats
   els últims 7 dies, inclosos els d'avui:
   ```json
   { "data": "2026-09-27", "des_de": "2026-09-21",
     "titular": "la idea de la setmana",
     "punts": ["Tema. 4-6 temes que han marcat la setmana, dient quin canal ho diu"],
     "coincideixen": ["Tema. on coincideixen dos o més canals"],
     "discrepen": ["Tema. on diuen coses diferents (qui diu què)"],
     "a_vigilar": ["Tema. dates, dades i nivells que els autors han dit que cal mirar la setmana vinent"] }
   ```
   `data` = avui i `des_de` = fa 6 dies, NOMÉS en format AAAA-MM-DD, sense cap text afegit (Economia en depèn). Escriu en català
   correcte (França, Alemanya, Brussel·les…), encara que la transcripció sigui en castellà.
5. `node scripts/publica.mjs --push` — SEMPRE, encara que no hi hagi vídeos nous: fusiona, actualitza la data `actualitzat`
   (la pàgina avisa si fa més de 36 h que no canvia) i fa ell mateix git add/commit/push de `dades/`. No facis cap commit a mà.

## Permisos (la tasca s'executa sense ningú davant)
Des del 17/12/2026 la tasca programada funciona en mode **Automàtic** (a l'app de Claude, «Siempre permitido: Automático»):
Claude aprova sol les ordres segures. Abans tenia una llista fixa de permisos a `.claude/settings.local.json` (no es puja al
repo) i el 16 i el 17/12 es va quedar «Bloqueada · Bash» esperant que algú aprovés una ordre fora de la llista.
Tot i així, fes servir NOMÉS les ordres del procediment: `node scripts/baixa.mjs`, `node scripts/publica.mjs --push`, i les
eines Read/Write/Edit per a `pendents/` i Read per a `dades/`. Res de node -e, Get-Content, cat… El commit i el push els fa
publica.mjs: no en facis cap a mà.

## Si la web no s'actualitza
`git status` a la carpeta TransVideo (al PC) diu on s'ha aturat:
- «ahead of 'origin/main' by N commits» → ha fallat el push: la sessió de GitHub del PC ha caducat (ha passat el 8/11 i el
  29/11). `git push` i iniciar sessió al navegador; els commits pendents es pugen tots alhora.
- «up to date» però amb fitxers a `pendents/` → la tasca s'ha aturat a mitges (mira l'historial de la tasca programada:
  «Bloqueada» = esperava un permís). `node scripts/publica.mjs --push` publica els `.resum.json` que ja hi hagi.

## Qui depèn de les dades (no trencar)
L'app **Economia** (`Programacio/Economia`, https://oscarbellosido.github.io/Economia/) llegeix cada dia
`../TransVideo/dades/resums.json` des de GitHub Pages (targeta "Què diuen els divulgadors"). És una app estàtica: si canvia
l'esquema, es trenca i no es pot arreglar sola. Abans de canviar-lo, avisa l'usuari perquè ho adapti a Economia.
Esquema del qual depèn: `actualitzat` (ISO) · `videos[].{id, canal, titol, data, durada, resum, punts, dades, conclusio, temes, lot}`
(`punts`: string o `{text, t}`, `t` opcional; `dades`/`conclusio` poden faltar) · `dies[data] = {titular, punts}` (clau = dia de
generació) · `setmanes[data] = {des_de, titular, punts, coincideixen, discrepen, a_vigilar}` (clau = final del període).
Afegir camps nous no trenca res; canviar el nom o el tipus d'un camp, o treure'n un, sí.
Economia també llegeix `transcripcions/` (local), amb el format `AAAA-MM-DD_canal_id.txt`.

## Regles dels resums
- En català, frases curtes i clares. Sense ideologia afegida: explica què diu l'autor, no si té raó.
- No inventar res: ni noms (el presentador de Bitcoin al día no diu el seu nom), ni xifres, ni atribuir a un canal el que diu un altre.
- Ignora les falques publicitàries (Urbanitae, universitat, esdeveniments), llevat que siguin el tema.
- Les transcripcions són automàtiques: corregeix noms mal escrits si és evident (p. ex. «Hagin Face» = Hugging Face).

## Notes tècniques
- Les transcripcions es baixen amb l'API InnerTube (client ANDROID). La pista bona és `es` + `kind=asr`; les altres solen ser doblatges automàtics.
- La pàgina de YouTube redirigeix a consent.youtube.com: per resoldre un @handle cal la galeta `SOCS=CAI`.
- El bloqueig de YouTube sol ser temporal (hores). baixa.mjs espera 2,5 s entre vídeos per evitar-lo. Alternativa manual: llegir la transcripció amb l'extensió Claude a Chrome.
- `pendents/` (transcripcions) i `.claude/` no es pugen mai (.gitignore): al repo públic només hi van els resums.
- La carpeta d'usuari `C:\Users\Carles` també és un repo git: aquesta carpeta té el seu propi `.git`.
