# Dietari — guia de treball per a Claude

Document de traspàs entre sessions. **Llegeix això abans de tocar res**: t'estalvia haver de
tornar a buscar el mateix cada vegada.

Treballa sempre **en català**, concís, prosa directa. El Jaume és el propietari de la parada i
sap de què va el negoci: tracta'l com a igual, avisa dels riscos i digues-li quan una decisió
seva té una pega, però no li facis classes.

---

## 1. Què és i on viu

App de gestió comptable d'una parada de bacallà i conserves (Mercat de Provençals, Barcelona —
*Pesca Salada Gil*). **Un sol fitxer `index.html`** (~2.700 línies) amb HTML + CSS + JS, sense
build ni frameworks. SheetJS incrustat per exportar a Excel; Supabase per autenticació i dades.

| | |
|---|---|
| Carpeta | `C:\Users\Jaume Gil\Documents\0Mercat\Apps\App dietari` |
| Repo | `Zetking96/Dietari` (branca `main`) |
| Publicat a | https://zetking96.github.io/Dietari/ (GitHub Pages, **actiu**) |
| | https://dietari.netlify.app (Netlify, pausat per crèdits) |
| Desplegament | **`git push` i ja està** — es publica sol en 1-2 min. No cal pujar res a mà. |

**Si el Jaume diu «no s'ha actualitzat»**: comprova primer què hi ha publicat de debò, no et refiïs
del push (`curl -s "https://zetking96.github.io/Dietari/?t=$(date +%s)" | grep -c "marca del canvi"`).
GitHub Pages serveix l'HTML amb `max-age=600` i el CDN triga un parell de minuts. El `sw.js`
demana la pàgina amb `cache:'reload'` justament per això, i quan s'activa un service worker nou
la pàgina es recarrega sola (`recarregaSiCal`, mai amb un modal obert ni amb desats pendents).

---

## 2. El cicle de treball

El Jaume vol **el canvi fet i publicat**, sense plans ni fases pel mig. Edita, comprova,
comiteja i puja dins del mateix torn. El `push` forma part del canvi, no cal demanar permís.

```bash
# 1. Comprovació de sintaxi (executa-la SEMPRE després d'editar)
cd "C:\Users\Jaume Gil\Documents\0Mercat\Apps\App dietari"
START=$(grep -n '^<script>$' index.html | sed -n '2p' | cut -d: -f1)
END=$(grep -n '^</script>$' index.html | tail -1 | cut -d: -f1)
sed -n "$((START+1)),$((END-1))p" index.html > /tmp/dietari_check.js
node --check /tmp/dietari_check.js && echo SYNTAX_OK

# 2. Commit + push (l'autor ja està configurat al repo, no cal cap flag)
git add index.html && git commit -m "feat: ..." && git push
```

El `sed -n '2p'` agafa el **segon** `<script>` perquè el primer és el bundle de SheetJS.

---

## 3. Com provar les coses (això funciona bé, fes-ho servir)

No tens accés a les dades reals del Jaume (calen les seves credencials de Supabase, que **no has
de manejar mai**). Però pots provar la lògica de veritat injectant un estat fals a la pàgina:

```js
// mcp__Claude_Browser__navigate a file:///.../index.html  (amb force:true per recarregar)
// i després javascript_tool:
(function(){
try{
  S={activeYear:'2026',years:{'2026':anyBuit()}}; migra();
  Y().dies['2026-01-07']={ef:20000,tpv:15000,fpLines:[],fplLines:[],despLines:[],obs:''};
  vista='dietari'; ctx={mes:0,sub:'mes'};   // ⚠️ cal 'vista' si després crides render()
  render();
  return { /* el que vulguis comprovar */ };
}catch(e){return {ERROR:e.message,stack:(e.stack||'').split('\n').slice(0,3)};}
})()
```

**Paranys del test, no del codi** (m'hi he entrebancat més d'un cop):
- Si crides `render()` sense haver posat `vista`, es pinta la vista per defecte (`avui`) i sembla
  que el teu canvi no hi és.
- No comparis `eur0(1234)` amb `innerHTML`: el format porta un espai fi (nbsp) i mai coincideix.
  Llegeix `textContent` de les cel·les.
- El 2026 té **comissions TPV desades** de gener a juny (venen de l'Excel). Un mes «buit»
  d'aquest rang NO dona zero a `totalsMes`, dona un negatiu. Si has de saber si un mes té dades,
  mira `totalsRang(isosDelMes(m))` en cru.

Per diagnosticar les dades reals del Jaume: dona-li **UN sol script de consola** que ho imprimeixi
tot de cop (millor amb `console.table`), no una cadena d'anades i vingudes.

---

## 4. Mapa del codi

Les línies es mouen cada sessió: busca per **nom de funció** (`grep -n "function X"`), no per
número. Les seccions estan marcades amb `/* ===== NOM ===== */`:

`CONFIGURACIÓ SUPABASE` · `ESTAT I PERSISTÈNCIA` · `AUTENTICACIÓ` · `UTILITATS` · `NAVEGACIÓ` ·
`MODAL` · `VISTA: AVUI` · `VISTA: DIETARI` · `VISTA: TANCAMENT SETMANAL` · `VISTA: COMPTE CORRENT` ·
`VISTA: FACTURES` · `VISTA: MÉS` · `VISTA: COMPRES` · `Inventari` · `VISTA: TRESORERIA` ·
`VISTA: DESGLOSSAMENT DE L'ANY` · `VISTA: RESUM ANUAL` · `COMPARACIÓ ENTRE ANYS` ·
`EXPORTACIÓ XLSX` · `VISTA: CÒPIA` ·
`VISTA: CONFIGURACIÓ` · `ARRENCADA`

**Patró de vistes**: cada pantalla té `vXxx()` que retorna HTML i `bindXxx()` que hi lliga els
events. `render()` pinta `VISTES[vista]()` dins `#view` i crida `bindVista()`. `go(vista, ctx)` navega.
`ctx` és l'estat de la vista (mes, subpestanya, filtres…) i es perd en canviar d'any.

**On eres**: `render()` **manté l'alçada de scroll** per defecte; només puja a dalt amb
`render({top:true})`, i `go()` ho fa sol quan canvies de vista (o si cliques una pestanya del
menú). Com que desar refà la pàgina sencera, sense això cada canvi et tirava a dalt de tot.
La posició (`vista` + `ctx` + scroll) es desa a `sessionStorage['dietari.pos']` a cada `render()`
i mentre fas scroll; `restauraPos()` la torna a posar des de `iniciaApp()`. És sessionStorage a
posta: aguanta els refrescos, però un dia nou tornes a «Avui».
`modal()` desa l'alçada d'abans d'obrir-se i `tancaModal()` la torna a posar: al mòbil el teclat
desplaça la pàgina del darrere, i sense això en desar des d'un formulari sorties a dalt de tot.

**Vincles entre factures, compres i banc** (paranys tancats):
- `formFactura` desa amb `Object.assign({},f,{…camps del formulari})`: **no muntis l'objecte de
  zero**. Fent-ho es perdien `auto`/`srcType`/`srcId`, la factura d'una compra es desvinculava i en
  tornar a desar la compra se'n creava una segona: la despesa comptava dues vegades.
- `syncFacturaSrc` amb import 0 crida `esborraApuntsBanc` abans de treure la factura; si no,
  quedaven apunts del banc orfes que ja no es podien netejar per cap camí.
- Esborrar un apunt del banc amb `srcPag` desmarca el `banc` del pagament que el va crear; si no,
  reapareixia el proper cop que es desava la factura.
- Els botons de desar que tenen una pujada de fitxer al mig (`#x_desa`, `#cp_desa`) es bloquegen
  mentre puja i es tornen a activar a cada sortida: dos tocs creaven dos registres. (Fins al
  desembre del 2026 aquest document deia que `#cp_desa` ja ho feia i no era cert: dos tocs a
  «Desa» d'una compra en creaven dues amb dues factures.)
- Els desplegables de categoria, concepte i mode del formulari de factura fan servir
  `optsAmbActual()`: si el valor desat no és a la llista (les 15 factures importades amb
  «Despeses cc»), s'hi afegeix. Abans es triava la primera opció i en desar canviava en silenci.
- **Anys històrics**: el botó `+` no surt (`esHistoric()` a `render`). El que s'hi apuntés a Banc,
  Factures o Compres es desava i no comptava a cap total, perquè aquells anys surten de `HISTORIC`.
- `migra()` **completa cada any amb els camps d'`anyBuit()` que li falten**, i la restauració d'una
  còpia hi passa (i rebutja el fitxer si `activeYear` no és a `years`). Una còpia d'un format antic
  feia petar Compres i el Resum anual.
- La marca de `migraComissio` viu a `S._comMes26`, **no dins de l'any**: amb la marca a dins,
  «Esborra totes les dades» feia que es tornessin a injectar les comissions sobre un 2026 buit i la
  recaptació de gener a juny sortia negativa.

**Desat i pèrdua de dades** (quatre paranys ja tancats, no els tornis a obrir):
- `num()` **endevina si un punt és de milers o decimal** per la forma: grups de 3 xifres exactes
  darrere de cada punt i primer grup d'1 a 3 xifres sense zero inicial = milers. Cal perquè
  «1.500» l'escrius tu (mil cinc-cents) i «11.00» o «27.3» venen de `toFixed()`. Si hi toques,
  passa les proves: `1.500`→1500, `11.00`→11, `0.125`→0,125, `1.234,56`→1234,56.
- `save()` deixa una **marca «brut»** a `localStorage[KEY+'.brut']` lligada a l'id de l'usuari, i
  `load()` fa guanyar la còpia local si la marca hi és. Sense això, els canvis fets sense cobertura
  els sobreescrivia el núvol en reobrir l'app. `pushRemote` la neteja quan se'n surt.
- `remotLlegit`: **`pushRemote` no escriu mai al núvol abans d'haver-lo llegit bé**. Si la càrrega
  falla, el primer desat hauria substituït totes les dades per l'estat local o buit.
- El **logout no esborra la còpia local si queden canvis pendents** (pregunta abans de sortir):
  era l'únic lloc on vivien.
- A `migraComissio` **no hi pot tornar** el filtre que esborrava línies amb «comiss» al concepte:
  corria a cada arrencada i es menjava línies noves teves.
- **Dos aparells** (el Jaume entra des del mòbil i des de l'ordinador). Al núvol hi ha un sol
  document i desar el substitueix sencer. `pushRemote` primer llegeix `updated_at` (`tsNuvol`) i
  només escriu si és **igual** al de l'última lectura/escriptura d'aquest aparell (`cacheTs`,
  `mateixaVersio`). Es compara per igualtat i no per «més nou» perquè els rellotges dels aparells
  poden anar desajustats. Si no és igual: `conflicte=true`, deixa de desar, baixa una còpia JSON
  del que hi ha a l'aparell i `obreConflicte()` pregunta quina versió mana (el punt de
  sincronització es posa vermell i es pot tocar per tornar-hi). `load()` fa el mateix si troba
  canvis pendents («brut») i el núvol ha canviat; sense canvis pendents, mana sempre el núvol.
  `refrescaDelNuvol()` carrega sola la versió nova en tornar a l'app si no hi ha res pendent,
  ni cap modal obert, ni camps a mig escriure. No barregis versions automàticament.
- **Còpia automàtica** (`copiaAbans`/`descarregaCopia`) abans de restaurar, esborrar l'any,
  esborrar-ho tot, esborrar els tancaments i inicialitzar olives. Fes-la servir a qualsevol
  acció nova que esborri o substitueixi dades.

**Olives: d'on surt el diner.** Només hi ha **dues** opcions (`OL_PAG`), i **FpL no n'és una**:
- `''` = *en factura*: el cost entra per una factura que el Jaume apunta a Factures, i la compra
  d'olives **no suma res** al dietari. És el cas normal.
- `'fp'` = pagada al moment: suma a Fp de la setmana.

Es desa a `olivesCat[].blocDef` (es resol amb `olPagDe()`, que mentre la fitxa no digui res mira
què fan les seves compres) i la graella setmanal ve marcada d'allà; `olivesCompres[].bloc` mana
sobre el catàleg per a una setmana concreta. Canviar-ho a la fitxa ofereix aplicar-ho a les compres
ja fetes de l'any — això **sí** que mou Fp i FpL.

La destinació per defecte de cada oliva també es canvia directament des de la columna «Com es
paga» del catàleg (`olPagSelectHTML`, `[data-olpag]`), sense obrir la fitxa; tant la fitxa com el
desplegable fan servir `ofereixPagACompres()` per oferir aplicar-ho a les compres ja fetes.
Regla del Jaume (desembre 2026): **només Kalamata i Morada van «en factura»; la resta, a Fp.**
**Regla per data (13-12-2026): les olives de gener a juny del 2026 no sumen mai al dietari**
(`olSumaAlDietari`, `OL_IMPORT_FINS='2026-07-01'`). Aquells mesos el Fp del dietari és el de les
línies importades de l'Excel, que ja inclouen el que es pagava d'olives (el Jaume ho va confirmar;
el Fp quadra exacte amb l'Excel). Les compres d'olives d'aquells mesos són només el detall
(quilos, preu, benefici) i poden portar la seva destinació de veritat (Fp o factura) sense moure
cap xifra. Substitueix l'excepció anterior («deixar-les en factura a posta»), que va acabar
comptant 4.131,45 € dues vegades quan el desplegable del catàleg les va passar a Fp. **Tot lloc
nou on una oliva sumi al dietari ha de passar per `olSumaAlDietari()`.** Una compra de juliol endavant a Fp que
**ja és una línia de Fp del dia** (pagada de caixa i apuntada al dietari) es marca amb `jaAlDia`
(casella al formulari de la compra) i no torna a sumar; es fa així, i no esborrant la línia, perquè
la línia porta `rec` i la recaptació ha de seguir quadrant (cas real: Morta del 6-07-2026).
**Factures d'abans del 22-07 amb olives de juliol**: `factPagsDia` les fa comptar al dietari
(`factAmbOlivesNoves`), perquè aquestes olives no eren a les línies de l'Excel i, anant «en factura»,
el seu cost només pot entrar per la factura (cas real: A92 #62, 296,28 €). **Pagaments en diumenge**
compten al dissabte d'abans: abans es perdien (cap setmana inclou el diumenge). La Perla del 6-04
(1.112,89 €) té la factura #38 de Jarque. El proveïdor de Kalamata i Morada és A92: les seves
factures quadren exactes amb aquestes dues olives cada mes.

**Quilos per any (Compres → Olives):** `olKgAnysHTML()` mostra kg granel / llaunes / total per any i un selector «Compara amb» (`anysCmpHTML`, any triat a `ctx.cmpOl`/`ctx.cmpBac`): sense any triat no hi ha variació; amb un any, cada fila es compara amb aquell. 2020–2025 vénen de la constant `OL_KG_HIST` (totals de l'Excel, no hi ha compres d'aquells anys); 2026 endavant, `olKgAny()` suma `olivesNetes()` de l'any segons el `tipus` del catàleg (Llaunes / la resta = granel).

**Bacallà per any (Compres → Bacallà → Subtotals):** `bacAnysHTML()`: kg, preu mitjà (total/kg, amb IVA) i total, amb el mateix selector «Compara amb».

**Resum anual → «Totes les compres de l'any»:** `compresAnyResumHTML(desp)`, darrere dels Quatrimestres (no als anys històrics): les mateixes xifres que Compres → Productes (`beneficiLinies` sobre totes les línies de `PROD_GRUPS`) i, a sota, benefici − Despeses de l'any (+ c/c) = «Benefici menys despeses». 2003–2025 de la constant `BAC_HIST` ([kg, total] de l'Excel); 2026 endavant, `bacAny()` suma `compraQty`/`compraTotal` de les compres de l'any.

**`migraOlivesFactura()`** passa a *en factura* tot el que quedi com a `'fpl'`, a cada arrencada i
sense bandera: `'fpl'` ja no es pot triar, així que tot el que n'aparegui és d'abans (una còpia
restaurada, per exemple). Deixa a `S._olFactAvis` quantes compres i quants euros s'han mogut, i la
pestanya Olives ho diu fins que es prem «Entesos». **No tornis a afegir FpL a les olives**: marcar
una oliva facturada com a FpL feia comptar el mateix diner dues vegades.

El benefici, els quilos i els €/kg de la pestanya Olives no depenen de res d'això: hi surten sempre.

**Olives: una compra per setmana i per oliva.** És l'únic que el model permet (la graella setmanal
té una casella per oliva), així que dos registres de la mateixa setmana i oliva són brossa. Abans
`olivesDiaBloc` els sumava tots i Fp/FpL sortien el doble, mentre la graella i el resum de setmana
només n'ensenyaven un i el resum del mes els sumava: tres xifres diferents. Ara **totes les
lectures passen per `olivesNetes()`** (una per setmana+oliva) i només les escriptures toquen
`Y().olivesCompres`. Si afegeixes una lectura nova, fes-la passar per `olivesNetes()`.
`olivesDuplicades()` alimenta l'avís de la pestanya Olives i el botó que els treu; desar una
setmana a la graella també els consolida, i `formOlivaCompra` ja no deixa crear-ne.

**Mode privat**: el botó de l'ull de la capçalera amaga totes les xifres per poder ensenyar l'app
sense ensenyar els números. `eur()`/`eur0()` retornen «•••» i la classe `body.privat` deixa
transparents (amb barra grisa) `.num`, `td.n`, `.kpi .v`, `.imp`, `.big`, `.comprec`,
`.recline .v`, `input.num` i `.obsline`. Viu a `localStorage['dietari.privat']`, **no** a `S`: no
se sincronitza, no toca cap càlcul i l'exportació a Excel segueix portant els números de debò.
Si afegeixes una xifra en un lloc nou, marca-la amb `class="n"` o `.num` i ja queda coberta.

**Calculadora**: botó flotant a baix a l'esquerra (`#calcBtn`, a totes les vistes) i panell fix
a sobre del menú (`#calcPanel`). Amb el panell obert, la classe `body.calcobert` marca les xifres
(`SEL_XIFRA`, la mateixa llista que el mode privat) i un listener de clic **en fase de captura**
les intercepta: `numDeText()` llegeix el número i `calcPosaNumero()` l'afegeix a l'expressió, i
el detall de la cel·la no s'obre. `calcAvalua()` és un shunting-yard propi (+ − × ÷ i parèntesis):
**no es pot fer servir `eval()`**, la CSP no el permet. En mode privat no s'agafen xifres (estan
emmascarades) i el clic torna a obrir el detall de sempre.
Als camps de formulari (`input.num`: efectiu, TPV, imports de les línies…) la xifra és al `value`,
no al text: `textXifra()` ho resol. Un camp amb número **no agafa el focus** mentre la calculadora
és oberta (un `pointerdown` en captura ho evita, i així no surt el teclat del mòbil); els camps
buits sí, que encara els has d'omplir. Amb un modal obert no s'intercepta res: el modal tapa el
panell i els camps es deixen editar com sempre.

**Desglossament de l'any** (`vDesglossament`, al menú «Més»; va substituir el resum de tresoreria):
de què estan fets els quatre blocs del resum anual. `pecesAny()` recull en una sola passada totes
les peces de `rec`/`desp`/`fp`/`fpl` amb el mes on compten, **copiant les mateixes fonts que
`recDia`, `totalsMes` i `despCCMes`** — si canvies un d'aquells càlculs, canvia també aquest o les
xifres deixaran de quadrar. El total que es mostra és sempre l'oficial (`totalBloc`), i si les
peces no hi arriben surt una fila «Resta sense classificar»: si la veus, hi ha una font que falta.

**Pagaments de factures**: per defecte el pagament és el **total de la factura** i el segueix
mentre no li toquis l'import (`data-auto` a `.pay-imp`); en afegir-ne un altre, ve omplert amb el
que falta. Un pagament **sense data no es desa**: no compta enlloc i només embrutaria la factura.

**Helpers que ja existeixen (reutilitza'ls, no en facis de nous):**
`eur(n)` `eur0(n)` `num(v)` `numOrNull(v)` `r2(n)` `esc(s)` `uid()` `dataCA(iso)` `hui()`
`modal(html, onMount)` `mTitle(t)` `tancaModal()` `kpiGrid` `kpiGridWk` `kpiGridMes`
`dlOpts(vals)` `distinctVals(arr,key)`

---

## 5. Model de dades

```
S = { activeYear, years:{}, ccCats:[], compresNoms:{}, ivaDefecte }   ← ccCats i compresNoms són GLOBALS
Y() = S.years[S.activeYear]
```

`anyBuit()` → `{dies, tanc, cc, factures, bacalla, conserva, altres, olivesCat, olivesCompres,
comTpvMes, caixaMes, caixaSet, setmMes, pvProd, factorConserva}`

| Cosa | Forma |
|---|---|
| Dia | `dies[ISO] = {ef, tpv, fpLines, fplLines, despLines, obs}` |
| Línia del dia | `{imp, c, rec, quant, unitat}` — `quant`/`unitat` opcionals (inventari) |
| Tancament | `tanc[ISO_dissabte] = {caixa, banc, ingresTpv, notes}` |
| Banc | `{id, data, concepte, catId, estat, debe, haber, obs, recDia, srcFact, srcPag}` |
| Factura | `{id, num, empresa, imp, concepte, categoria, estat, pagaments:[], recDia, pdf, auto, srcType, srcId}` |
| Pagament | `{id, data, talo, imp, mode, banc}` — `banc:true` genera l'apunt al compte corrent |
| Compra | `{id, prov, data, diaCat, productes:[], total}` a `bacalla` / `conserva` / `altres` |
| Producte | `{producte, qty, imp, pv, iva, unitat}` — `unitat` només a `altres` |
| Sortides caixa | `caixaSet[ISO_dilluns] = [{c, imp}]` |

**Categories del banc** (`S.ccCats`): `{id, nom, role}`. Rols interns: `despcc`, `tpv`, `pagfact`.
La lògica va lligada al **rol**, no al nom → reanomenar és segur, esborrar trenca els càlculs.

---

## 6. Regles de negoci que és fàcil trencar

1. **Setmanes Dl–Ds; cada setmana pertany al mes del seu DIMECRES** (regla de majoria de dies,
   com l'Excel del Jaume). `setmanesDelMes(any,mes)`, `isosDelMes(mes)`.
   La regla no es toca mai, però **una setmana es pot moure a mà al mes del costat**:
   `Y().setmMes[dilluns]=mes` i `mesSetmanaEf(dilluns,any)` mana a tot arreu (totals, caixa,
   comparacions, tancament i el mes dels ingressos de TPV al banc). Només s'accepta ±1 mes: així
   cap setmana no es perd ni apareix a dos mesos. Es tria al desplegable de la setmana desplegada.
   Al banc, **els ingressos de TPV segueixen aquesta mateixa regla** (`ccAnyMesDe`): un ingrés del
   3 d'agost que tanca la setmana del 27 de juliol compta al juliol, i el camp `tpvData` (dia de
   la venda) mana sobre la data del banc. La resta de moviments compten pel mes de la seva data.
   **L'any també el mana la setmana**: `anyDeData(ds)`. L'1 i el 2 de gener del 2027 són de la
   setmana del 28 de desembre i s'apunten al **llibre del 2026** (al del 2027 no sumarien a cap
   total). «Entrada del dia» ho fa complir amb `dataEsDelLlibre`; Banc (`ccAnyMesDe`), pagaments
   de factures i compres (`confirmaDatesAny`) i olives avisen abans de desar una data que no
   comptaria enlloc.
2. **La comissió TPV es resta EXACTAMENT UN COP**, al total mensual (`totalsMes`). Les setmanes
   es queden amb el brut. Ja s'hi va anar i tornar; no la tornis a treure ni a duplicar.
3. **Recaptació ≠ efectiu + TPV.** També hi sumen les línies de Fp/FpL/Despeses marcades `rec` i
   les factures/despeses c/c marcades `rec`. És volgut.
4. **Coeficient** = `(Recaptació ÷ (Despeses + Fp + FpL) − 1) × 100`. «Despeses» inclou les de
   compte corrent i «Fp» inclou FpL. Viu al Resum anual, no a la taula mensual.
5. **La caixa d'efectiu arrenca el juliol** (`CAIXA_DES=6`) i encadena mes a mes cap enrere.
   Suma l'efectiu **real** de cada setmana (entrat − utilitzat). Les sortides d'efectiu **no**
   toquen recaptació ni despeses: són dos llibres diferents.
6. **Anys 2020–2025: només lectura.** Les xifres viuen a la constant `HISTORIC` del codi, no a
   Supabase. Només totals mensuals. El 2020 no separa Fp de FpL ni té despeses c/c.
7. **Als costos, pujar és dolent**: `CAMP_COST` inverteix el color de les comparacions.
8. **`esc()` a tot el text lliure** que vagi a HTML. S'ha auditat i està net; no ho espatllis.
9. Per calcular sobre un altre any, commuta `S.activeYear` i **restaura-ho al `finally`**
   (patró de `acumulaRang`, `valMesAny`). Mai el deixis canviat.

---

## 7. Estat de les funcionalitats (juliol 2026)

- **Dietari**: entrada diària per línies, setmanes Dl–Ds **plegades** (només la fila de totals;
  cliques la capçalera i es despleguen els dies, el tancament i les observacions — estat a
  `ctx.setmObertes`), tancament setmanal, caixa d'efectiu amb calculadora setmanal de sortides,
  comparació interanual (fletxa + % clicable) a Recaptació, Despeses, Despeses c/c, Fp i FpL.
- **Compte corrent**: un moviment nou surt ja com a **TPV / concepte «TPV» / Ingressat** (és el
  que més s'apunta); en canviar de categoria l'estat torna a «Pagat». Al *Resum del mes per
  categoria*, cada fila és clicable i obre el desglossament (`ccCatResumHTML`): totals, taula per
  concepte i tots els moviments, cadascun clicable per editar-lo.
- **Resum anual**: taula mensual, quatrimestres, recaptació per dia de la setmana, i el bloc
  comparatiu — selector de l'any de referència (val per a tot el bloc, `ctx.compAny`) → *rang de
  mesos lliure* (dos desplegables, `ctx.compDes`/`ctx.compFins`; el títol canvia a «Març–Maig»
  quan no arrenca al gener) → *Quatrimestres* → *El que portem fins avui* (de gener a `ultim`,
  amb recaptació, despeses, despeses c/c, Fp, FpL i comissió TPV per separat: `acumulaDetall`,
  `DETALL_FILES`) → *Tendència de tots els anys*.
  `ultimMesAmbDades(any, fins)` accepta un tope: al bloc comparatiu es crida amb el mes d'avui,
  perquè una factura ja apuntada amb data futura no faci que «el que portem d'any» inclogui mesos
  que encara no han arribat. El peu de la targeta avisa de quants € queden fora del rang, que és
  el que fa que no quadri amb la columna «Any» de la taula mensual. Aquell import és clicable
  (`foraDelRangHTML`): obre el detall mes a mes i la llista de peces (factures amb taló datat més
  endavant, moviments del banc, olives…), cadascuna clicable per obrir-la.
  (amb columna «vs [any de referència]» a més de la cadena «vs any ant.»).
- **Compres**: Bacallà · Olives · Conserva · Altres (noms editables a Config). IVA per producte,
  import final de factura i descompte. «Altres» té unitat lliure per producte i barreja factures
  amb el que s'apunta al dia a dia.
  **Benefici previst** (`beneficiLinies`, `benCells`) als subtotals per quatrimestre de Bacallà i
  Conserva i als «Totals de l'any» d'Olives: `Σ qty×pv − Σ import`, contra el cost **amb IVA**
  (`costUnitat`, `benefPct`): amb recàrrec d'equivalència l'IVA no es recupera. Les columnes
  «Import» dels subtotals segueixen sent la base sense IVA, per poder comparar amb l'Excel d'abans.
  Les línies sense preu de venda no hi compten i el peu de taula diu quants € queden fora.
  Les olives guarden el preu de venda al **catàleg** (`olivesCat[].pv`, €/kg) amb excepció
  opcional per compra (`olivesCompres[].pv`); `olPv()` resol quin mana.
  **Buscador** (a dalt de totes les pestanyes de Compres): filtra en directe sense redibuixar
  (`aplicaCercaCompres`). Tot el que s'ha de poder filtrar porta `data-cerca` amb el text ja
  passat per `normCerca()` (sense majúscules ni accents); `data-cerca-res` és el que només surt
  mentre hi ha text (a Olives, «Compres de l'any que coincideixen»). Busca per producte i
  proveïdor. La cerca viu a `ctx.cerca` i es manté en canviar de pestanya. Si afegeixes una llista
  nova a Compres, posa-li `data-cerca` i ja queda coberta.
  **Pestanya «Productes»** (`vProductes`, no és a `COMPRES_TABS` perquè no és un tipus de compra):
  Bacallà · Olives · Conserva · Altres, producte a producte, amb quantitat, cost amb IVA, preu
  mitjà i benefici. Fórmula triada pel Jaume (A): `Σ quantitat × preu de venda − cost amb IVA`
  (`beneficiLinies`). Preu de venda de cada línia: **el de la compra si en té**; si no, el del
  producte per a **aquell any** (`Y().pvProd[clauPv(tipus,nom,unitat)]`; a les olives, el
  `pv` del catàleg, que ja és de cada any). Es posa tocant la columna «Venda» (`editaPvProd`).
  Els productes s'agrupen per nom normalitzat (`normCerca`), i «Altres» per nom + unitat, i hi
  entren també les línies del dia a dia amb quantitat.
- **Comparació setmanal** (des del 2027, `COMP_SET_DES`): fletxa amb % a Recaptació, Despeses,
  Fp i FpL de cada setmana del Dietari (`compSetHTML`/`obreCompSet`). La setmana equivalent és la
  del **mateix número** l'any anterior (triat pel Jaume). La numeració segueix la regla de l'app
  (`primerDillunsAny`, `numSetmana`, `dillunsSetmanaN`): la setmana N és la N-ena que compta a
  l'any pel dimecres. Coincideix amb l'ISO, que fa servir el dijous, excepte a la setmana pont
  entre anys. Es va triar així perquè amb l'ISO pur la 1a setmana del 2026 seria la del 29-12-2025,
  que aquí és del 2025 i no té detall diari.
- **Setmanes per mes**: el modal de la fletxa del mes (`obreCompMes`) diu quantes setmanes té el
  mes a cada any i en dona la mitjana per setmana (`setmanesCompMesHTML`). Les setmanes es compten
  amb `setmanesDelMes`, o sigui la mateixa regla del dimecres i els moviments a mà que fan el total.
  Despeses c/c no en porta perquè van per mes natural.
- **Vincles compres ↔ factures** (Més → «Vincles compres i factures», `vVincles`): les compres i
  les factures de l'Excel (gener–juliol 2026) van entrar per separat. `vinculaCompraFactura` lliga
  una compra amb la factura que **ja existeix**: la factura passa a `auto` amb `srcType/srcId` i
  `vinculada:true`, i conserva número, import, categoria, pagaments, obs i fitxer; l'import de la
  compra (`r.total`) s'ajusta al de la factura perquè desar-la després no mogui el FpL.
  `desvinculaFactura` ho desfà (només les `vinculada`). Candidats: `semblancaVincle` (proveïdor,
  import —total, base o amb IVA— i data a ≤45 dies). Desar una compra sense factura, o
  «Converteix en compra», **proposen vincular** abans de crear res si hi ha un candidat del mateix
  proveïdor i el mateix import (puntuació ≥6): era així com sortien factures repetides amb número
  correlatiu i FpL doble. `facturesDuplicades`/`fusionaDuplicada`: es queda la de l'Excel i fora la
  repetida (amb còpia abans). `syncFacturaSrc` ja **no buida** obs, mode ni taló d'una factura
  existent. `r.senseFactura` = marcada «no té factura» (només treu la compra de la llista).
- **Unitat fixa per producte** (Altres i línies del dia amb quantitat): `S.unitatsProd[normCerca(nom)]`,
  global per a tots els anys. `unitatProd(nom)` = la desada o, si totes les compres en fan servir
  una sola, aquella. Els formularis (compra d'Altres, Entrada del dia, «Converteix en compra»)
  l'omplen sols i la bloquegen (`bindUnitatsAuto`/`aplicaUnitatFila`); un producte nou queda fixat
  quan es desa (`fixaUnitat`), i desar amb una unitat diferent demana confirmació
  (`confirmaUnitats`). Es canvia a Compres → Altres → Resum per article (✎ i «Unifica»,
  `obreUnitatProd`): demana l'equivalència de cada unitat antiga i converteix quantitat i preu de
  venda (també `pvProd`), mai l'import. Bacallà (kg) i Conserva (unitats) no en tenen.
- **Revisar olives «en factura»** (`obreRevisioOlivesFactura`, botó a Olives quan n'hi ha sense
  factura vinculada): per a cadascuna, «En factura» o «Fp», amb la proposta del catàleg
  (`propostaOliva`). Les de gener–juny surten com a «Fp (dins del Fp de l'Excel)» i no mouen res;
  l'impacte que s'ensenya abans d'aplicar és només el de juliol endavant. Aplicar fa còpia.
- **Olives en factura ↔ factura**: `olivesCompres[].fact = id de la factura`. Una factura pot
  portar diverses olives (A92: Kalamata + Morada cada mes); vincular **no toca** la factura ni cap
  xifra. Pendents (`olivesPendentsFactura`): «en factura», sense `fact` ni `senseFactura`, i fora
  les de gener–juny d'olives que van a Fp (`olSenseFacturaPerImport`: el cost ja és al Fp de
  l'Excel). Propostes (`candidatsFacturaOlives`): el que queda per cobrir de la factura
  (`restaFacturaOlives`) = suma de les olives de la setmana, i data de −10 a +60 dies. Es vincula
  des de Vincles («Olives en factura sense factura», per setmana), des de la factura («Olives
  d'aquesta factura», `olivesFacturaHTML`/`obreVinculaOlives`, que també deixa triar les de
  l'Excel: la Perla d'abril té la #38) i des de la compra d'olives (`#oc_fact`). Una factura amb
  olives. `formOlivaCompra` ha de conservar `fact`.
- La targeta «Per revisar» de Factures (sense compra / pagaments de més) es va treure el 13-12-2026
  quan el Jaume va acabar la revisió. A les factures hi poden quedar els camps `okSenseCompra` i
  `okPagament`: ja no els llegeix res.
- **Personal** (Més → «Personal», `vPersonal`): la fitxa del treballador és **només el nom**
  (`S.personal`, global); el Jaume no vol res més al formulari. **El cost surt del que ja està
  apuntat i vinculat** (`pecesPersonal`): línies del dia (Fp/FpL/Despeses) i d'«efectiu utilitzat»
  de la setmana (`caixaSet`) amb `pers`=id, i moviments del Banc amb `pers`/`persTipus`
  ('ss'|'nomina')/`persMes` (`ccPersInfo`; les nòmines de la primera versió porten
  `srcNomina:{pid,mes}`). El desplegable «qui ho ha cobrat?» (`persRowHTML`, `bindPersAuto`) surt a
  les línies quan el concepte encaixa amb `RX_SALARI` o ja té treballador; al formulari del Banc hi
  ha Treballador + Què és + De quin mes. La llista «Quotes SS al banc» només agafa el concepte
  **«Quota SS»** (`RX_SS`) o el que ja està vinculat com a SS: el Jaume no vol TGSS, autònoms ni
  altres noms semblants, que són altres coses. Res d'això no mou cap total del dietari.
  **Els salaris només compten des de desembre del 2026** (`PERS_DES`, `persMesOk`, `persDataOk`
  amb la regla del dimecres): fins llavors tots cobraven el mateix i no han de pesar a la
  comparació. Abans de desembre no hi ha desplegable de salari al dia ni a la setmana, i les línies
  i nòmines de salari no compten. **Les quotes SS compten tot l'any** (ja estaven ben imputades) i el
  camp de treballador del Banc surt sempre. «Compara treballadors» (`comparaPersHTML`, `ctx.cmpPers`,
  `ctx.cmpMesos`, diversos mesos alhora; cap = tots) compara SS, salari, total, mitjana i % entre els treballadors triats.
  Targeta **«Nòmines pel banc»** a Personal (i botó a la finestra de cada mes): `formNomina(pid,mes)`
  crea al Banc «Nòmina (nom)» a Despeses cc amb `pers`/`persTipus:'nomina'`/`persMes`.
- **Factures**: pagaments múltiples amb forma de pagament i apunt al banc opcional; conversió de
  factura normal a compra.
- **Seguretat**: auditada i tancada (RLS, bucket per carpeta d'usuari, registres tancats,
  reautenticació per canviar accés, CSP i SRI). Vegeu la memòria `seguretat-supabase`.

---

## 8. Coses que no s'han fet (i per què)

- **Franja mes a mes amb el % de cada mes** al Resum anual: oferta i no triada. Si la demana, és
  ràpida.
- **Passar automàticament les despeses del dia a la calculadora d'efectiu**: ara s'apunten a mà.
- **2FA (TOTP)**: desproporcionat per un ús d'una sola persona sense dades de tercers.
- **CSP amb hash dels scripts inline**: caldria refer el hash a cada edició i un oblit deixaria
  l'app en blanc.
- `supabase-js` està **fixat a la 2.111.0** amb SRI: ja no s'actualitza sol. Cal pujar-la a mà de
  tant en tant.

---

## 9. Notes pràctiques

- `Read` sobre tot `index.html` **falla** (supera el límit de tokens). Llegeix per trossos amb
  `offset`/`limit`, o millor `grep -n` per trobar el que busques.
- `Edit` funciona bé amb aquest fitxer (desenes d'edicions per sessió sense problemes). L'avís
  antic que el truncava ja no aplica.
- `.claude/` està al `.gitignore`: les skills instal·lades no es publiquen.
- Les dades es desen a Supabase amb retard d'1,5 s (`save()` → `pushRemote`), i també a
  `localStorage` per treballar sense connexió.
