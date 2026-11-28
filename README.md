# Vojvodca Stredozeme

Strategická hra (v prehliadači alebo ako počítačová hra pre Windows) inšpirovaná Mount & Blade: Warband vo svete Pána prsteňov.

Autor a vývojár hry: **Dávid Mucha**

**▶ [Spustiť hru v prehliadači](https://davidmucha1999.github.io/vojvodca-stredozeme/)**

*English summary:* a browser strategy game (JavaScript, Phaser 3, Three.js) inspired by Mount & Blade: Warband, set in Middle-earth. It has 3D battles with directional melee and army AI, a world map, economy and story, and automated simulation tests (`npm test`). Play it in a desktop browser with keyboard and mouse using the link above. Resume notes are in [docs/zivotopis.md](docs/zivotopis.md).

Netreba nič inštalovať. Hra je určená pre počítač s klávesnicou a myšou (Chrome, Edge alebo Firefox); prvé načítanie trvá pár sekúnd. Postup hry sa ukladá len v prehliadači hráča.

## Ukážky

| | |
|---|---|
| ![3D mapa Stredozeme](docs/screens/mapa.jpg) **3D mapa** – hrdina s družinou, hrad Hobitov, mini mapa | ![Menu hradu Minas Tirith](docs/screens/hrad.jpg) **Menu hradu** – nádvorie, kasárne, kováč, trh, krčma, aréna |
| ![Bitka z pohľadu hrdinu](docs/screens/bitka.jpg) **Bitka** (prvá osoba) – smerový boj, rozkazy vojsku, kompas | ![Bitka z tretej osoby](docs/screens/bitka3.jpg) **Bitka** (tretia osoba) – šík proti orkom na veľkom bojisku |
| ![Karta udalosti](docs/screens/udalost.jpg) **Udalosť** – filmová karta s voľbami | |

## Čo v hre je

- **Mapa Stredozeme** (3D) s horami, riekami, jazerami, mostmi, hradmi podľa kníh, obliehaním a počasím; hrdina a velitelia sú 3D postavy s výbavou.
- **Bitky v 3D** ako v Mount & Blade: Warband (smerový boj, kôň, lukostrelci, obliehanie hradieb).
- **Strategická vrstva:** družina a spoločníci, vojská, frakcie, diplomacia, ekonomika hradov, úlohy a príbeh.

## Ako sa hrá (rýchly návod)

- **Mapa:** klikni, kam má družina ísť; klikni na armádu a začne bitka, na hrad a vojdeš doň. Q / E alebo pravé tlačidlo myši otáča kameru. V hrade nájdeš trh, kováča, krčmu, rozhovory a úlohy; **Družina** a **Schopnosti** sú v menu. Jedlo treba dopĺňať (bez neho klesá morálka a vojaci zbehnú).
- **Bitka (3D):** WASD pohyb, myš mieri a určuje smer úderu, **medzerník** udrie, **Shift** kryje (včas a v správnom smere = dokonalý kryt), **Q** strieľa, **Y** kopne, koliesko mení zbraň, **V** bojový pokrik (vráti utekajúcich), **Tab** mení pohľad.
- **Rozkazy vojsku:** **1 – 4** vyberú skupinu (všetci, pechota, lukostrelci, jazda); **T** útok, **H** držať, **F** za mnou, **G** šík, **R** ústup, **C** / **Z** o 10 krokov vpred / vzad, **J** palba na povel alebo držať palbu, **X** zmení útvar (rady, štítový val, voľný).
- **Poľná bitka** je veľká (2200×1500), nepriateľ postupuje v línii, lukostrelci stoja za pešiakmi a jazda obchádza krídlo. Stromy a balvany kryjú pred šípmi. Keď padne hrdina, bitka pokračuje a kamera sleduje tvojich mužov.
- Klávesy sa dajú zmeniť v Nastaveniach, kde nájdeš aj veľkosť bitky, kvalitu grafiky a počítadlo FPS.

## Technické údaje

- Čistý JavaScript bez zostavovacieho kroku: **Phaser 3** (mapa a rozhranie), **Three.js** (3D bitka a 3D mapa), simulácia hry oddelená od vykresľovania (`js/sim`, testovateľná bez prehliadača: `npm test`).
- Postavy, zbrane, hrady aj krajina sa kreslia kódom (generované modely), bez externých 3D súborov.
- Voliteľná počítačová verzia pre Windows cez Electron (`desktop/`).
- Kód vznikal s pomocou AI nástrojov.

> Neoficiálny fanúšikovský projekt bez komerčného účelu. Svet, mená a postavy patria J. R. R. Tolkienovi a jeho vydavateľom; autor hry s nimi nie je nijako spojený.

## Spustenie

Hra je jeden súbor **`Vojvodca Stredozeme.html`** (spúšťa sa dvojklikom, má vlastnú ikonu `assets/ikona.ico`; vedľa je aj odkaz `Vojvodca Stredozeme.lnk` s touto ikonou) v hernom engine **Phaser 3** (rozhranie) a **Three.js** (3D mapa a bitka). Phaser je v projekte (`vendor/phaser.min.js`), takže hra beží aj bez internetu. Server ani inštalácia nie sú potrebné. Celú hru v jednom súbore vytvorí `python tools/build_single.py` (výsledok je v `dist/vojvodca-single.html`). Potrebný je prehliadač s WebGL.

## Počítačová verzia (Windows)

Hra sa dá nainštalovať ako bežná počítačová hra – vlastný program s ikonou, bez prehliadača:

1. V priečinku hry dvakrát klikni na **`Nainštalovať hru.bat`** (potrebný je internet; prvá inštalácia stiahne asi 110 MB).
2. Na ploche a v ponuke Štart pribudne **Vojvodca Stredozeme**; hra sa po inštalácii sama spustí.

Ako to funguje (`desktop/`): inštalátor (`desktop/install.ps1`) stiahne **Electron** (okno s rovnakým enginom ako Chrome) a nástroj **rcedit** (ikona programu), vytvorí program `%LOCALAPPDATA%\Programs\Vojvodca Stredozeme\Vojvodca Stredozeme.exe`, zástupcov a položku v *Nastavenia → Aplikácie* (odinštalovanie; uložené hry ostanú). Program načítava hru **priamo z priečinka projektu** (`config.json` → `gameDir`), takže úpravy hry sa prejavia bez preinštalovania; ak sa priečinok hry presunie, stačí znova spustiť `Nainštalovať hru.bat`.

- **Okno:** predvolene celá obrazovka, **F11** alebo **Alt+Enter** prepína okno a celú obrazovku (zapamätá sa), hra vyplní obrazovku pri pomere 3 : 2; hra beží len raz (druhé spustenie prenesie okno dopredu); `desktop/main.js`.
- **Uložené hry ako súbory:** `Dokumenty\Vojvodca Stredozeme\Uloženia\Pozícia 1.json` … `Automatická.json` (zapisujú sa cez dočasný súbor, takže sa pri výpadku nepoškodia); nastavenia okna v `Dokumenty\Vojvodca Stredozeme\nastavenia.json`. Hra pristupuje k úložisku cez `STORE` (`js/core/store.js`): v prehliadači `localStorage`, v počítačovej verzii súbory cez `window.desktop` (`desktop/preload.js`).
- **Prenos uložení z prehliadača:** v prehliadačovej verzii *Uložiť hru → Exportovať uložené hry do súboru* stiahne `vojvodca-ulozenia.json`; počítačová verzia ho pri prvom spustení sama nájde v *Stiahnutých súboroch*, inak *Načítať uložené hry zo súboru*. Tlačidlo *Otvoriť priečinok s uloženými hrami* otvorí priečinok v Prieskumníkovi.
- **Ukončiť hru:** na úvodnej obrazovke a v skupine *Nastavenia* na paneli (s ponukou uložiť do automatickej pozície); `js/ui/desktop.js`.
- Nástroje pre vývojára: **Ctrl+Shift+F12**.

## Testy

```bash
npm test                          # simulácia bez prehliadača (skripty hry bez Phaseru): 40+ dní hry, obliehanie, uloženie, nové systémy
python tests/phaser_test.py       # Phaser verzia: scény, okná v Phaseri, 3D bitka, zvuky
python tests/real_phaser_test.py  # Phaser verzia: prejde hru a uloží snímky obrazovky do tests/screens/
python tests/browser_test.py      # rýchla simulácia v prehliadači: 30 000 tikov, obliehanie, okná, uloženie
ELECTRON=…/electron xvfb-run -a node tests/desktop_test.js   # počítačová verzia (Electron): okno, ukladanie do súborov, prenos uložení
```

Testy v prehliadači potrebujú `pip install playwright && playwright install chromium`. Spusti ich po každej väčšej zmene.

## Výbava a inventár

- **Existuje len výbava dobra a výbava zla.** Hrady dobra (Gondor, Rohan, Erebor, Lothlórien) predávajú výbavu dobra: Meč Gondorskej stráže, Rohanská kopija, Dúnadanský meč, Orcrist, Glamdring, Plameň Anoru, Andúril, rohanská a galadrimská zbroj, mithril, Štít Bieleho stromu, Okrídlená koruna Gondoru, Mearas… Legendárne veci dobra žiaria svetlom. Hrady zla (Mordor, Isengard, Harad, Rhûn) predávajú výbavu zla: orkské šable, morgulské zbrane, Sauronov palcát, zbroj nazgûla, štít Oka, vargy, kôň nazgûla… Legendárne veci zla obklopuje temnota.
- **Strana hrdinu:** hrdina dobra začína so železným mečom, hrdina zla s orkským nožom. Kráľ si pri korunovácii vyberie stranu dobra alebo zla (kráľ z uloženia spred tejto voľby si ju vyberie v hrade v časti Dvor a diplomacia). Frakcie jeho strany s ním uzavrú mier a zlepšia sa vzťahy, frakcie druhej strany mu vyhlásia vojnu a jeho vlastné hrady predávajú výbavu jeho strany.
- **Nové veci** sa pridávajú vždy na koniec zoznamu v `js/data/equipment.js` (a vzhľad na koniec `GEAR`), aby uložené hry ukazovali na správne veci.
- **Inventár** (tlačidlo na mape alebo u kováča) ukazuje všetky kúpené veci; kliknutím ich hrdina oblečie.
- Zoznam vecí, ceny a sila sú v `js/data/equipment.js` (temná výbava má `z: 1`), vzhľad v `js/render/soldiers.js` (`GEAR`, rovnaké poradie). Kováč a inventár sú v `js/ui/inventory.js`.

## Úlohy, spoločníci a ukladanie

- **Úlohy od pánov** (`js/data/quests.js`, logika `js/sim/quests.js`): v rozhovore s priateľským veliteľom sa opýtaj „Máš pre mňa úlohu?“. Pán ponúkne úlohu podľa svojej povahy a strany (hliadky v Ithiliene, hlad v Edorase, vargovia pri Fangorne, posolstvo do Lothlórienu; pre zlo daň pre Čiernu bránu, oči v Bielom meste, soľ z juhu…). Úlohy majú viac krokov: poraziť armády, navštíviť hrad, doviezť tovar, vrátiť sa k pánovi. Odmena je zlato, sláva a vzťah; úloha od panovníka zlepší vzťah dvojnásobne a aj s celou frakciou. Najviac 3 úlohy naraz, tlačidlo **Úlohy** na mape ukazuje postup a čo robiť. Úloha sa uzatvára alebo tovar odovzdáva v hrade pána (tlačidlo „Úloha: …“).
- **Spoločníci** (`js/data/companions.js`, logika `js/sim/companions.js`, okná `js/ui/party.js`): postavy z Pána prsteňov čakajú v **krčmách** hradov. Dobro: Aragorn (Bree), Legolas (Lothlórien), Gimli (Erebor), Boromir (Minas Tirith), Éowyn (Edoras), Faramir (Osgiliath), Sam (Hobitov). Zlo: Lurtz (Isengard), Gothmog (Minas Morgul), Gríma (Edoras), Šagrat (Barad-dûr), Suladân (Umbar), Ústa Saurona (Morannon). Pripojenie stojí zlato a vyžaduje slávu; v družine môžu byť štyria. V bitke bojujú ako silní hrdinovia s vlastným vzhľadom a pokrikmi, na mape občas prehodia hlášku, v okne **Družina** sa s nimi dá porozprávať alebo ich prepustiť. Ranený spoločník sa tri dni zotavuje.
- **Hlavné menu** (`js/ui/menu.js`): nad animovanou bitkou názov hry a zarámované tlačidlá *Nová hra*, *Pokračovať* (najnovšie uloženie – ručné alebo automatické, s menom hrdinu a dňom), *Načítať hru*, *Nastavenia* (zvuk, celá obrazovka), *Návod* a v počítačovej verzii *Ukončiť hru*. Tlačidlá majú zlatý rám, žiaru pri prechode myšou a jemný zvuk pri prechode a kliknutí. Dole ostáva *Autor a vývojár hry: Dávid Mucha*.
- **Tvorba postavy** (`js/ui/create.js`): samostatná obrazovka v troch stĺpcoch s panelmi ako herné okná. Vľavo **strana** (dobro/zlo; pozadie sa podľa nej prefarbí do modrostrieborna alebo do ohnivo červena), **karty frakcií** s erbom na štíte, farbou a jednoriadkovým popisom a **rasy** tej strany (`js/data/races.js`, každá s bonusmi a predvoleným vzhľadom). V strede veľký **portrét** a celá **postava v počiatočnej výbave**, ktorá jemne dýcha a vlní sa jej plášť, **meno** na pergamene a karty **povahy** (`TRAITS`). Vpravo **vzhľad** šípkami ◀ ▶ (pohlavie, pleť a farby s farebnou bodkou, účes, brada, oči, obočie, nos, ústa, vek, zvláštnosť), **Náhodná postava** (vyžrebuje aj frakciu a meno) a 5 bodov **schopností** ako body ●●○ s +/−. Dole *Späť do menu* a veľké *Vyraziť do boja*. Vzhľad sa ukladá v `G.look` a určuje portrét aj postavičku hrdinu na mape a v krčme.
- **Portréty** (`js/render/portraits.js`): tváre spredu kreslené kódom podľa popisu `look` (rasa, pleť s tieňovaním, vlasy s prameňmi, brada s textúrou, tvar a farba očí, obočie, nos, ústa, vek, jazva, bojové maľovanie, tetovanie, náušnica, páska cez oko, kapucňa, turban, prilba, koruna). Erby a zástavy (`js/render/heraldry.js`) majú prepracované znaky frakcií (strom so siedmimi hviezdami, cválajúci kôň, ohnivé oko, biela ruka, had so slnkom, hora s bránou, slnečný drak, list mallornu, lebka so sekerami) a látku so záhybmi, lemom a strapcami. Okná rozhovorov so spoločníkmi, lordmi (tvár odvodená z mena a frakcie, vždy rovnaká) a krčmármi ukazujú portrét vedľa nadpisu – stačí pred `show()` nastaviť `PORTRAIT = look`. Spoločníci majú tváre v `js/data/companions.js` (`look`). Postavičky na mape a v krčme majú z toho istého popisu oko, obočie, nos, ústa, vlasy a bradu.
- **Izometrické miestnosti** (`js/engine/scenes/IsoRoom.js`): krčma, nádvorie, sieň hradu, dediny aj pamätihodnosti sú kreslené v izometrii (2,5D) – podlaha je kosoštvorec vo svetových súradniciach (šírka × hĺbka), vzadu stoja dve steny, predmety sú kvádre a valce (`box`, `cyl`) alebo vlastné kresby (`prop`) zoradené podľa hĺbky, takže postavy chodia za stolmi aj pred nimi. Podlaha a steny sa vykreslia raz na plátno (`floor`, `wallL`, `wallR`, `onWallL/onWallR/onFloor` pre detaily ako brána, okná, police, koberec) a potom sú jedným obrázkom. Klik na podlahu sa premieta späť do sveta (`W2`), šípky/WASD hýbu v smere obrazovky, kolízie sú obdĺžniky v svete (`blocks`). Vonkajšie scény majú obzor s kopcami a zem za kosoštvorcom (`outdoor`), domy so sedlovou či plochou strechou, dverami, oknami a komínom (`house`), stromy (`tree`: listnatý, smrek, vŕba, suchý, mallorn, palma), vodné plochy s trblietaním (`water`), plamene a dym (`flame`, `smokeFx`). Scéna sa po opätovnom vstupe používa znova, preto `setIso` nuluje svetlá, okná a komíny z minulej návštevy (obloha `sky` sa vytvára nanovo v každej scéne). `tests/browser_test.py` prejde všetky miestnosti dvakrát a zlyhá pri akejkoľvek chybe na stránke.
- **Nádvorie a sieň hradu** (`js/engine/scenes/CastleScene.js`, rozhovory `js/ui/castle.js`, základ `IsoRoom.js`): z okna hradu sa dá vstúpiť na nádvorie a prejsť sa po ňom ako po krčme. Nádvorie je obohnané hradbami s cimburím, vežou v rohu, bránou do siene a dverami do krčmy; na ňom stojí vyhňa s prístreškom a nákovou, stánok kupca s plachtou, studňa so strieškou, cvičný panák, debny a seno. Sieň má pódium s trónom, koberec k bráne, stĺpy, koše s ohňom, dlhé stoly so sviečkami, zástavy a okná s oblohou. Nádvorie vyzerá podľa frakcie (biely kameň Gondoru, drevo Rohanu, čierne železo Mordoru, Sarumanov kameň, pieskovec Haradu, tesaný kameň Ereboru, červený kameň Rhûnu, mallorny Lothlórienu, palisáda banditov) a podľa hradu (studňa, debny, cvičisko); vidno postavené budovy (stajňa, chrám, trhovisko). Postavy: **kováč** (kováčňa), **kupec** (trh), **veliteľ posádky** (verbovanie, vojsko, aréna), stráže; miesta: brána do **siene**, dvere do **krčmy**, studňa (+10 zdravia), chrám (modlitba, česť +1/deň), cvičisko (skúsenosti +5/deň). V sieni sedí **pán hradu**, ak je práve doma (bežný rozhovor s lordom), a stojí **správca hradu** (správa hradu, dvor, úlohy, uloženie, **pobyt v hrade**). Pobyt v hrade funguje ako táborenie: dni plynú, zdravie sa hojí o 25 denne; klik na mapu ho ukončí. Okná otvorené z miestnosti sa po „Späť“ vracajú do nej (`ROOM`, `roomReturn`).
- **Dediny podľa strany:** dediny hradov zla majú tmavé mordorské chatrče, dediny dobra kraj podľa polohy (sever, juh, zelené kraje).
- **Krčma ako miestnosť** (`js/engine/scenes/TavernScene.js`, rozhovory `js/ui/tavern.js`): z hradu sa do krčmy vstupuje ako do samostatnej scény. Interiér sa kreslí kódom podľa témy hradu (ľudia, hobiti v Hobitove a Bree, elfovia, trpaslíci, brlohy zla, juh) a náhodne podľa čísla hradu (poloha krbu a výčapu, počet stolov), v okne vidno dennú dobu a počasie, na stene visí zástava frakcie. Za výčapom stojí krčmár (klebety o svete, runda pre všetkých za slávu, nocľah, najatie chlapov od stola) a pri stoloch sedia spoločníci, ktorí ešte nie sú v družine – klikom sa s nimi porozprávaš a pripojíš. Po krčme chodí hráčova postava (podľa výbavy, rasy a vzhľadu, so štvorkrokovým cyklom chôdze a kývaním rúk): klik na podlahu alebo šípky/WASD; klik na postavu k nej dôjde (zastaví sa pred výčapom či stolom) a začne rozhovor; **medzerník** alebo **E** začne rozhovor s najbližšou osobou či miestom (do 80 bodov; popisok vtedy ukazuje „⎵“). Steny a podlahy krčmy, nádvoria aj siene sú procedurálne textúry v dvojnásobnom rozlíšení (`js/engine/tex.js`: dosky, kamenné kvádre, dlažba, pieskovec, tráva, čierny kameň Mordoru, elfské drevo) a svetlá krbu, sviečok, fakieľ a vyhne sú mäkké žiary so sčítaným miešaním, ktoré sa mihocú. Krčma má vlastnú hudbu (`pbTavern` v `js/audio/sound.js`, iná pre dobro a zlo), bez zvukov prostredia; hudba mapy sa nemení. Postavy sú veľké verzie postavičiek z mapy (`Figures`, `Art.bigFigure`).
- **Ukladanie:** hra sa sama ukladá na konci každého dňa (automatická pozícia). V hrade sa dá uložiť do troch ručných pozícií a na úvodnej obrazovke si vyberieš, ktorú načítať.
- **Zvuky prostredia** (`js/audio/ambience.js`): tichý dážď a hrom pri búrke, vietor v snehu a v zime, praskanie fakieľ v nočnej bitke. V hrade a v krčme vonkajšie zvuky stíchnu. Hudba na mape sa nemení.

## Svet: rozhovory, obchod, hrad, počasie

- **Lordi a kráľovstvá (AI):** každý lord má domovský hrad a úlohu (`assignRoles` v `js/sim/world.js`). **Strážcovia lén** (najviac polovica lordov frakcie, najprv udelené léna a pohraničné hrady) sa držia pri svojom hrade, hliadkujú po jeho dedinách, zaháňajú slabších votrelcov a banditov, a keď sa k hradu blíži silnejší nepriateľ, stiahnu sa za hradby a posilnia obranu (pri obliehaní hráčom aj AI sa ich vojsko počíta k posádke). Ostatní tvoria **poľné vojsko**: každé kráľovstvo má **maršala** (panovník, inak najsilnejší lord), ktorý pri ťažení zvolá lordov na zraz v najbližšom vlastnom hrade pri cieli, počká, kým sa zíde dosť síl (alebo 5 dní), a potom spoločne obliehajú. Dobytý hrad vyženie porazených obrancov. Lordov je viac (až 8 na frakciu, vyše 70 mien).
- **Maršal kráľovstva** (`js/sim/marshal.js`): lordi si ho volia spomedzi seba každých 20 dní (sila vojska, koruna, úspechy); ak pod jeho velením prehrávajú (prehry ≥ výhry + 2), zvrhnú ho a zvolia nového. Maršal má na mape pri postavičke veľkú zástavu svojej frakcie. Keď zvoláva vojsko, lordi dostanú výzvu (zbabelí a ambiciózni ju občas odmietnu) a hráč vlastnej frakcie dostane **list** s možnosťou pridať sa (cieľ cesty sa nastaví na zraz; účasť na úspešnom dobytí prinesie korisť, slávu a priazeň). Zraz vlastnej frakcie je na mape zvýraznený zlatým kruhom a čiarou od maršala; zrazy cudzích frakcií vidno nie sú.
- **Obliehanie hradov** (`js/sim/siege.js`, okná `js/ui/siegeui.js`, ako v Mount & Blade: Warband): stav obliehania je uložený priamo v hrade (`TW[i].sg`), takže sa ukladá s hradmi. Útočníci si pred hradbami postavia tábor (na mape stany, ohne, rebríky, baranidlo a veža s popisom dňa, techniky a zásob) a stavajú techniku prácou mužov – každý deň pribudne toľko práce, koľko mužov oblieha (najviac 60): **rebríky** 90 (≈2 dni), **baranidlo** 150 (rýchlejšie rozbije bránu), **obliehacia veža** 300 (≈5 dní; široký prechod cez hradby a obrancovia sú slabší). Bez rebríkov alebo veže sa na hradby nedá zaútočiť. Obliehaný hrad nedostáva posily a žije zo **zásob** (6 – 25 dní podľa prosperity, hradieb a trhoviska); keď dôjdu, posádka každý deň hladuje a v bitke je slabšia. Silná posádka môže podniknúť **výpad** na tábor. **AI lordi** (ťaženie maršala) po príchode k hradu založia obliehanie, rozložia sa okolo hradieb, postavia techniku podľa hradieb (stupeň 1 aj baranidlo, stupeň 2 aj vežu) a zaútočia najskôr na štvrtý deň; po troch odrazených útokoch alebo keď sú príliš slabí, odtiahnu. **Hráč** pri nepriateľskom hrade zvolí „Obliehať hrad“ (alebo „Pridať sa k obliehaniu“ spojencov): v prehľade obliehania vyberá, čo stavať, čaká v tábore, útočí na hradby alebo odtiahne; klik na mapu ďaleko od hradu obliehanie opustí. Keď AI spojenci útočia a hráč je pri tom, dostane výzvu **pridať sa k útoku**; pri obliehanom spojeneckom hrade môže **vstúpiť dnu a brániť ho** – pri útoku bojuje po boku posádky (hradby jej dodávajú silu). Pri útoku na hradby bojujú po boku hráča všetci spojenci z tábora. Ak hráč dobyje hrad pri obliehaní, ktoré viedla spojenecká frakcia, hrad pripadne jej a hráč dostane korisť a slávu.
- **Spojenci v bitke:** keď hráč zaútočí na veliteľa alebo tlupu (alebo je napadnutý), pridajú sa všetky armády v okruhu 300 bodov, ktoré nie sú s hráčom vo vojne a sú vo vojne s nepriateľom; na druhej strane sa pridajú priatelia nepriateľa (`battleSides` v `js/sim/battle.js`). Vojaci pridaných armád (najviac 30 spojencov a 70 nepriateľov spolu) majú zbrane a vzhľad svojej frakcie; po bitke armády prídu o mužov podľa padlých vojakov a spojencom sa za pomoc zlepší vzťah. Tabuľka výsledkov vypíše, kto bojoval po tvojom boku a kto prišiel nepriateľovi na pomoc.
- **Zrýchlenie času:** pri čakaní (tábor, pobyt v hrade, obliehanie, obrana hradu, zajatie) sa na paneli objaví tlačidlo **Čas ×1 / ×3 / ×8** a podržaný **medzerník** zrýchli čas ×8 (ako vo Warbande); svet sa v jednom snímku prepočíta viackrát (`timeMul` v `js/sim/world.js`).
- **Oznámenie o dobytí hradu:** keď niekto dobyje hrad (AI alebo hráč), pod lištou sa na chvíľu ukáže malý panel so zástavou a farbou pôvodnej frakcie, zástavou a farbou dobyvateľa a menom lorda, ktorý velil.
- **Minimapa** (vpravo dole, `UIScene.syncMinimap`): podklad je obrázok celého sveta v rozlíšení 1440 × 960 (`MapScene.minimapTexture`: tieňovaný terén, lesy, rieka s brehmi, jazero, cesty, hory so snehom a žiarou Mordoru) a nad ním sa každý snímok kreslia hrady vo farbách frakcií (vlastný s bielym rámom), dediny, zaujímavé miesta, armády (nepriateľské ako červené trojuholníky, maršali väčší), zraz vlastnej frakcie, hrdina a výrez obrazovky.
- **Tabuľka po bitke:** okno víťazstva/porážky ukáže výsledok, straty oboch strán podľa druhov jednotiek, najlepšieho vlastného bojovníka (zabití a spôsobené zranenia; hrdina, spoločník alebo druh vojaka) a najnebezpečnejšieho nepriateľa (`battleReport` v `js/sim/battle.js`).
- **Zaujímavé miesta** (`js/data/places.js`, udalosti `js/ui/places.js`): Amon Sûl (výhľad na nepriateľov), Argonath (sláva a česť), Trollie lesy (boj s trollmi), Starý les a dom Toma Bombadila (plné uzdravenie), Mŕtve močiare (skratka alebo hľadanie pokladu), Pavúčie húštiny (boj), Fangorn (Stromobrad pre dobro, stromy proti zlu), Cesty mŕtvych (pre dediča s dostatočnou slávou), Beornov dvor (posily pre dobro, medveď proti zlu), Brody na Isene (prepad Isengardu), Pelennor. Miesta vidno na mape aj na veľkej mape; klik na ne nastaví cestu.
- **Oko Mordoru:** nad Barad-dûrom žiari veľké plamenné oko, ktoré sa otáča za hrdinom a pri priblížení naň hľadí kužeľom svetla; po zničení Prsteňa ostane len rozpadnutá veža s dymom.
- **Vlastné kráľovstvo** (`js/ui/kingdom.js`, okno Kráľovstvo v Dvore a diplomacii alebo u správcu hradu): prehľad (meno, erb, strana, hrady, dediny, vazali, denný príjem), **vyhlásenie nezávislosti** od pána (vlastné hrady prejdú pod tvoju zástavu, bývalé kráľovstvo vyhlási vojnu, lordi ťa majú za zradcu), korunovácia a zmena mena, erbu a farby; **léna** pre vazalov aj pre spoločníkov (spoločník odíde z družiny, usadí sa na hrade ako jeho pán a bráni ho; dá sa odvolať späť), držiteľ léna si necháva 30 % príjmu; **vazali**: vernosť, žold (vernosť a vzťah), vymenovanie maršala; **dane** nízke/bežné/vysoké (príjem × 0,7/1/1,35, prosperita dedín a hradov, vernosť vazalov), posilnenie posádok, obnova vypálených dedín.
- **Dvor a vzťahy lordov** (`js/sim/court.js`): lordi majú medzi sebou priateľstvá a **spory** (lord v spore s maršalom neprichádza na zraz) a **vernosť** svojmu pánovi (klesá po stratených hradoch, zvrhnutom maršalovi, pod maršalom, ktorého nenávidí; rastie po víťazstvách a hostinách). Nespokojný lord, ktorý má hráča rád, **ponúkne listom prestup** (ak je hráč kráľ alebo nezávislý s hradom). Okno **Dvor**: zoznam lordov frakcie so vzťahmi, spormi a vernosťou, dar, **urovnanie sporu**, na vlastnom hrade **hostina** (vzťahy, vernosť, zmierenie znepriatelených lordov, sláva). Pri rokovaní s lordom sa dá spýtať na iných lordov.
- **Zajatci a výkupné** (`js/sim/prisoners.js`): po víťazstve zajmeš veliteľa (zmizne z mapy); jeho frakcia po pár dňoch pošle **list s ponukou výkupného** (prijať, žiadať dvojnásobok, odmietnuť), v hrade ho možno predať do väzenia za 60 %, vydať panovníkovi (sláva, priazeň) alebo prepustiť (česť, vzťah); zajatci občas utečú. Po porážke od lorda môže byť **zajatý aj hráč**: sedí v žalári hradu víťaza, každý deň sa môže pokúsiť o útek (šanca podľa obratnosti), zaplatiť výkupné alebo čakať; po 6 dňoch ho prepustia (alebo skôr, ak hrad padne).
- **Tlupy na mape** (`js/sim/armies.js`): okrem lupičov aj **orkské tlupy** (viac v Mordore a pri Isengarde, s trollom), **vargovia** (sever a hory, jazdci na vlkoch) a **dezertéri** (pešiaci, lukostrelci, jazdci); potulujú sa medzi dedinami v okolí, číhajú pri cestách a plienia. Zloženie v bitke a postavička na mape podľa druhu.
- **Udalosti počas cesty** (`js/sim/travel.js`): raz za 1,5–3 dni pochodu kupecká karavána (lacný tovar, alebo prepad), zranený pocestný, stratený vojak, potulný pevec, zabudnutý pamätník/oltár, nočný prepad, **prosba dedinčanov** (úloha: poraziť označenú tlupu za odmenu), trpasličí kupec (lacná zbraň), búrka, elfský zved (správy o nepriateľoch, lembas) a utečenci pre dobro, orkská hliadka a zajatí dedinčania pre zlo, zatúlaný kôň. Voľby menia zlato, vojsko, česť, strach a slávu.
- **Vnútro dedín** (`js/engine/scenes/VillageScene.js`, rozhovory `js/ui/village.js`): z okna dediny sa dá vstúpiť na náves (izometria) a prejsť sa po nej medzi domami. Vzhľad podľa kraja (hrazdené chalupy so slamou a polia, zruby so snehom, čierne chatrče Mordoru s kolmi a klietkou, hlinené domy juhu s plachtami) a strany pána (kaplnka alebo oltár s lebkami, ovce alebo varg na reťazi); vypálená dedina = ruiny a dym. Postavy: **starosta / orkský dozorca** (klebety, úloha proti tlupe, ochrana, dane či vymáhanie, pomoc s obnovou), **kupec** (trh), **dobrovoľníci / zverbovaní sedliaci** (pešiaci, lukostrelci, násilný odvod), dedinčanka či zlomený sedliak; miesta: studňa (zdravie raz denne), kaplnka/oltár (česť alebo strach), krčmička (nocľah, klebety, runda).
- **Pamätihodnosti s vlastnou scénou** (`js/engine/scenes/PlaceScene.js`): každé zaujímavé miesto má izometrickú kulisu, po ktorej sa dá prejsť (vonkajšie s obzorom, jaskyne, húštiny, Fangorn a brána mŕtvych so stenami) – zrúcanina Amon Sûl s hraničiarom, Argonath nad Anduinou s prievozníkom, trollie jaskyne so skamenenými trollmi, dom Toma Bombadila (Tom osobne), Mŕtve močiare s bludičkami, pavúčie húštiny, Fangorn so Stromobradom a hobitom, brána Ciest mŕtvych v hmle, Beornov dvor s úľmi a Beornom, Brody na Isene s rohanským zvedom, mŕtvy strom na Pelennore pod hradbami Minas Tirith. Voľby miesta (výstup, boj, prebrodenie…) sú na kulise ako miesta, postavy majú rozhovory (`placeTalk`).
- **Boj ako vo Warbande („Ostrie“, `js/sim/combat.js`):** hrdina sa hýbe **WASD**, **mieri myšou**; **ľavé tlačidlo / medzerník = sek** (oblúk pred hrdinom, až traja nepriatelia), **E = bod** (úzky, o tretinu ďalej, +35 %), **pravé tlačidlo / Shift = kryt** (so štítom široký oblúk a zachytáva aj šípy, štít sa môže rozbiť; bez štítu kryt zbraňou len spredu; kryt tesne pred úderom = **dokonalý kryt**, útočník sa zapotáca), **Q = luk** (s lukostreľbou alebo ako elf, ide aj z koňa), **V = bojový pokrik**. Na koni **rovný cval = nápor** (kopija ešte silnejší, nepriateľ odletí). **Výdrž** (žltá lišta) míňa útok aj kryt; pri nízkej sú údery pomalšie a kryt sa prelomí. Nepriatelia sa pred úderom **napriahnu (červený oblúk)**, pešiaci so štítom kryjú údery a šípy spredu; **úder zboku +25 %, zozadu +50 %**, jazda v plnom cvale narazí dvojnásobne. Na dotykovom displeji ostáva pôvodné ovládanie. Oprava: klávesnica v bitke (WASD, medzerník, rozkazy) od refaktoru nefungovala.
- **Morálka a útek:** každá strana má morálku (lišty hore; pomer síl, úroveň a sláva hrdinu, strach z hrdinu). Padlí, padlý **veliteľ (zlatý kruh, nesie zástavu)** a utečenci ju znižujú; pod 35 vojaci utekajú (biela zástavka), pod 10 všetci. **Utečenci prežijú** – tvoji sa vrátia k družine, v tabuľke po bitke sú zvlášť. Keď utekajú všetci nepriatelia, bitka je vyhraná. Trollovia, olifanty, enti, Nazgûl, hrdina a spoločníci neutekajú.
- **Skupiny a rozkazy:** **1 Všetci, 2 Pechota, 3 Lukostrelci, 4 Jazda**, potom **T Útok, H Držať** (na mieste), **F Za mnou, G Šík** (línia čelom k nepriateľovi; pri „Všetci“ pechota vpredu, lukostrelci za ňou, jazda v zálohe), **R Ústup**. Panel v bitke má dva rady tlačidiel. *Nastavenia → Krv v bitke* vypne krv.
- **Družina („Družina“, `js/sim/supply.js`, `js/sim/perks.js`):** **zásoby jedla** (`G.fd`; družina denne zje 1 porciu na 6 mužov) sa kupujú na **trhu v hrade aj v dedine** po 10 porciách – chlieb a pivo všade, mäso a syr v hradoch a na statkoch, **lembas** v Lothlóriene (zasýti za dvoch); družiny zla majú čierny chlieb, surové mäso a grog. **Morálka družiny** (`G.pm`, v hornej lište) mieri k cieľu podľa pestrosti jedla, víťazstiev, úrovne hrdinu a Charizmy, znižuje ju hlad, nevyplatený žold, porážky a veľké vojsko; **pod 25 muži dezertujú**, hladná družina ide pomalšie, morálka sa prenáša do bitky. **Ranení:** po víťazstve je 35 % padlých len ranených (`G.wd`), hoja sa 20 % denne (v hrade 35 %). **Zajatci** sa dajú raz denne presvedčiť, aby sa pridali (Presviedčanie). **Perky:** 5 vetiev (Bojovník, Jazdec, Veliteľ, Vodca, Hospodár) po 3 stupňoch, bod za každú úroveň (staršie uloženia dostanú body za doterajšie úrovne); okno *Družina → Perky* alebo *Hrdina* v hrade. Nové záložky *Družina → Zásoby a zajatci* a *Perky*.
- **Grafika postáv:** portréty majú pórovitú pleť, teplé svetlo zľava a tieň vpravo, vinetáciu, vlákna a okraj dúhovky, vlasy a bradu z desiatok prameňov s leskom a rozstrapkanými končekmi, šediny a vrásky na čele podľa veku, pehy (nová voľba pri tvorbe postavy) a **brnenie na pleciach** podľa výbavy hrdinu a frakcie lorda (krúžková košeľa, plátové náplecníky so sponou), pozadie vo farbe frakcie. Postavičky na mape a v miestnostiach majú **tmavý obrys** a tieňovanie (`Art.outline`).
- **Svet („Svet“, `js/sim/chronicle.js`, `js/ui/settings.js`):** **udalosti sveta** – od 12. dňa raz za 18–30 dní: *Ťaženie Nazgûlov* (až päť Nazgûlov), *Pochod entov* (Isengard slabne, hrdinovi dobra so slávou 6 Stromobrad pošle enta), *Vojna o Gondor* (Mordor posilní armády a tiahne na Osgiliath/Minas Tirith), *Rohan v ohni* (Isengard na Helmov žľab), *Krutá zima* (jedlo ×1,5, pochod pomalší), *Karavány z juhu* (jedlo −40 %); ohlási ich okno *Správa zo sveta*. **Kronika hrdinu** (panel Kronika) zapisuje kapitoly, dobyté hrady, korunováciu, spoločníkov, Nazgûlov, perky a udalosti sveta so štatistikami. **Šesť koncov** (po dokončení príbehu alebo keď kráľ dosiahne slávu 30, raz): Mierový vládca, Železný pán Západu, Tieň nad Stredozemou, Vazal Tieňa, Vlastné kráľovstvo, Pán Prsteňa – potom sa dá hrať ďalej. **Nastavenia** (menu aj panel Nastavenia → Nastavenia hry): hlasitosť hudby, zvukov boja a prostredia zvlášť, krv, kvalita grafiky (nízka vypne prach, dym a časť častíc), obťažnosť (zranenia tvojej strany −25 % / +25 %). **Tri automatické uloženia** (koniec dňa, deň predtým, pred dvoma dňami; v počítačovej verzii *Automatická 2.json*, *Automatická 3.json*). **Tipy pri prvom vstupe** do hradu, dediny, krčmy, na trh, k zaujímavému miestu a k obliehaniu. **Jednotné rozhranie:** tlačidlá okien v štýle hlavného menu (tmavé drevo, zlatý rám, svetlé písmo, vybrané svieti, zvuk pri prechode). **Grafika:** v noci svietia okná a fakle hradov, rieka sa trblieta; pri obliehaní sa rebríky dvíhajú a veža sa prisúva k hradbám, v noci lietajú horiace šípy, cimburie má svetlo a tieň.
- **Kráľovstvo (`js/sim/realm.js`):** v okne Diplomacia **prímerie na 20 dní** (potom sa vojna obnoví, ak vzťah ostane zlý; porušenie stojí česť), **požadovať tribút** (keď si silnejší) alebo **ponúknuť tribút**, **výmena zajatých lordov**, **spoločná vojna so spojencom**. Keď vládneš (nezávislý vojvodca alebo kráľ), prichádzajú **poslovia** – jazdci so zástavou frakcie na mape – s ponukou mieru, spojenectva, požiadavkou tribútu alebo hrozbou. **Lordi si pamätajú** (`e.mem`): spoločný boj, prepustenie, popravu druha, vyplienenú dedinu, výkupné, porušené prímerie; vidno to v rozhovore. **Stavby v dedinách** (mlyn +3 zlata, pasienky 2 porcie mäsa denne, palisáda proti lupičom), **karavány** z vlastného hradu do najvzdialenejšieho priateľského hradu (200 zlata, zisk podľa vzdialenosti, môžu ich prepadnúť), **nespokojnosť a vzbury** hradov (vysoké dane, nízka česť, chudoba), **hlasovanie rady vazalov o léne**.
- **Spoločníci (`js/sim/fellowship.js`):** **role** (ranhojič, stopár, zásobovač, inžinier, veliteľ – bonusy, kým je spoločník v družine), **osobné úlohy** (po 8 dňoch: vyhraj bitky a navštív jeho miesto – +2 úrovne a morálka), **spokojnosť** a **hádky** dvojíc (rozhodneš, komu dáš za pravdu; nespokojný odíde; Legolas a Gimli sa po troch hádkach spriatelia). Hlášky spoločníkov sú vlastné texty, nie citáty z kníh či filmov.
- **Výpravy (`js/sim/bosses.js`, `voyage.js`, `sidequests.js`):** **bossovia** s ohlásenými útokmi (červená plocha) a veľkou lištou zdravia – **Balrog** (miesto *Brána Morie*), **Kráľ trollov** (*Trollie lesy*), **Nazgûl na okrídlenej šelme** (lieta po mape a útočí z neba, ukryť sa dá v hrade), **drak Hrôzozub** (*Dračia hora*, vzlieta a dopadá); relikvie: +8 % útok, +30 zdravia, nižšia morálka nepriateľa, −8 % zranenia. **Stretnutie s nepriateľským lordom** ponúkne boj alebo **súboj veliteľov** (výhra zlomí morálku jeho vojska v najbližšej bitke). **Plavba** z prístavov (more: Šedé prístavy, Dol Amroth, Pelargir, Umbar; Anduin: Pelargir, Osgiliath, Cair Andros, Lothlórien), dni plynú, na juhu korzári, vylodenie aj pri nepriateľskom hrade. **Vedľajšie výpravy:** Tiene nad Krajom, Hlas z hlbín (Erebor – Moria), Dym nad horami (Dale – drak), Čierne plachty (Pelargir), Prístav tieňov (Umbar, zlo) – s voľbou na konci; vidno ich v okne Úlohy.
- **Bojisko:** **obrana hradieb** – pri obrane hradu stojí tvoja posádka za hradbami, lukostrelci na hradbách (kryje ich cimburie, strieľajú silnejšie), nepriateľ útočí zľava po rebríkoch, vežou či cez bránu; kláves **B** na hradbách zhodí rebrík, pri bráne vyleje vriaci olej, inde hodí kameň; obrancovia AI robia to isté, keď útočíš ty. Útočník pod hradbami nedosiahne na obrancu bez rebríka či veže. **Nová výbava:** obojručný meč a sekera (bez štítu, širší sek), **strelná zbraň** ako nová časť výbavy u kováča (krátky a dlhý luk, kuša – presná, silná, nie z koňa, vrhacie oštepy). **Kone v boji:** časť úderov schytá kôň, keď padne, hrdina bojuje pešo (a kôň sa s 30 % šancou nevráti). **Šík kopijníkov** (kopijníci a pešiaci v rozkaze Šík) zastaví nápor jazdy. **Živé portréty:** žmurkajú a menia mimiku podľa nálady (hnev, úsmev, strach). **Ovládanie:** zmena kláves (Nastavenia → Ovládanie) a **ovládač** (páčky, tlačidlá, kríž na rozkazy; na mape vedie družinu).
- **Terén v bitke podľa mapy** (`js/sim/field.js`): bojisko sa stavia podľa miesta, kde bitka začala – hustota lesa z dlaždíc mapy (lesné zhluky spomaľujú na 72 %), **rieka s brodom len pri Anduine**, pri horách **kopec** (útok z kopca +15 % zranenia, úpätie hory so skalami), sneh a piesok spomaľujú. 
- **Ťažké jednotky z miest** (`js/data/units.js`): jaskynný troll (Mordor), **mûmak s vežou** (Harad), rytier Dol Amrothu (Gondor), uruk berserker (Isengard) – verbujú sa v hradoch svojej frakcie a spojencov; **enti** sa nedajú kúpiť: Stromobrad vo Fangorne ich občas pošle s hrdinom dobra (G.ent, najviac 3 v bitke). Enti a nové jednotky sa kreslia kódom (`Soldiers.UNITS`), ak nemajú obrázok.
- **Správa družiny** (`js/ui/party.js`, tlačidlo Družina): záložky **Spoločníci** (portrét, úroveň a skúsenosti – každých 40 bodov úroveň, +6 % zdravia a útoku; zabití, zdravie, kôň z vlastnej stajne = +30 % rýchlosti), **Vojsko** (druhy jednotiek s ikonkami, žold, prepustenie) a **Rozkazy** (východzí rozkaz do bitky).
- **Uloženie**: 6 ručných pozícií + automatická, každá s **portrétom hrdinu, dňom, kráľovstvom, úrovňou, počtom hradov, najbližším hradom a časom** (`slotData`).
- **Načítacia obrazovka** (`BootScene`): ilustrácia bitky (`assets/nacitanie.webp`), zlatá lišta s postupom, citáty, kroky načítania; pri spustení hry trvá aspoň 5 sekúnd, pri návrate do menu v tom istom okne (napr. Späť z načítania hry) bez čakania (príznak `vsBooted` v sessionStorage); textúry sa načítavajú **po skupinách** – najprv mapa, textúry bojiska a vojakov sa dočítavajú na pozadí počas úvodu (`Art.loadTextures(scene, 'map' | 'battle')`, bitka na ne prípadne počká).
- **Zvuky miestností** (`js/audio/room.js`): kroky podľa podlahy (drevo, kameň, tráva, piesok), vŕzganie dverí, šum prostredia – krčma (hovor hostí, cinkot, smiech, praskanie krbu), nádvorie (kladivo kováča, vtáky, kone, vietor), sieň (krb), dedina (vtáky, sliepky, pes), zlo (vrany, kvapkanie), elfské siene (zvončeky), jaskyne. Hudba mapy sa nemení.
- **Grafika mapy a bitky (v23):** **reliéf krajiny** (`MapScene.buildRelief`: výškové pole zo šumu, hôr a lesov tieňované svetlom zo severozápadu, vlhká tmavšia zem pri Anduine), **stromy podľa kraja** (zlaté mallorny okolo Lothlórienu, modrasté borovice na severe, popolavé kmene Mordoru, žltkasté na juhu), **svetlo dňa** (zlatá hodina, oranžový súmrak a ružový úsvit, modrá noc s hviezdami a putujúcim mesiacom – v `UIScene`), **život v dedinách** (dym z komínov cez deň, svietiace okná v noci), **kolóny** za veľkými armádami (ďalšie postavičky, viac prachu, sneh na severe). V bitke majú vojaci **objem** (svetlo zhora zľava, tieň a odlesk kovu – `Art.tinted`), pri zásahoch lietajú **iskry**, pri páde krv, za jazdou, mûmakmi a trollmi stúpa **prach** podľa kraja a ťažký úder **otrasie kamerou**. **Listy** (od maršala, výkupné, ponuka lorda) sú na pergamene s roztrhanými okrajmi a **voskovou pečaťou s erbom** odosielateľa.
- **Väčší svet:** mapa je takmer 3,2× väčšia plochou (mierka `K` = 8, svet 14 400 × 9 600 bodov), staršie uloženia sa pri načítaní prepočítajú. Dediny majú jedinečné mená podľa kraja (`VNAMES` v `js/data/castles.js`): zelené kraje, sever, juh a Mordor.

- **Rozhovory s veliteľmi:** keď na mape dôjdeš k priateľskému veliteľovi, okrem rokovania sa s ním dá porozprávať. Pán odpovedá podľa svojej povahy (čestný, chamtivý, zbabelý, ambiciózny, krutý, múdry), frakcie a situácie: o svete, o svojich plánoch, o tebe, o vojne a mieri, o svojom pánovi, o strane dobra a zla; dá sa mu zalichotiť alebo ho uraziť (mení vzťah). Texty sú v `js/data/dialogue.js`, stačí do zoznamov pridať ďalšie vety.
- **Obchod:** každá dedina vyrába tovar podľa kraja (Rohan kone, Erebor železo a trpasličie zlato, Lothlórien víno a drevo, juh soľ a korenie…). Cena závisí od zásob a prosperity: kde tovaru veľa, je lacný. Tovar vozíš vo voze (40 kusov) a predávaš tam, kde chýba, najmä v hradoch. Logika v `js/sim/trade.js`, okno v `js/ui/market.js`.
- **Vlastný hrad:** v správe hradu vidíš prosperitu a denný príjem a staviaš budovy s účinkom: mlyn (zlato), kasárne (pešiaci), strážna veža (obrancovia), kováčska dielňa (výbava o 20 % lacnejšia), stajňa (kone o 25 % lacnejšie, jazdec za 3 dni), chrám (tvoji vojaci sú v bitke pevnejší), trhovisko (viac tovaru, prosperita, zlato).
- **Počasie a noc:** na mape sa podľa ročného obdobia a kraja strieda jasno, dážď, búrka s bleskami, hmla, sneženie a v Mordore popolový dážď (`js/sim/weather.js`). Zlé počasie a noc spomaľujú pochod. Počasie sa prenáša do bitky; v noci je bojisko tmavé, vojaci nesú fakle a lukostrelci strieľajú na kratšiu vzdialenosť.

## Mapa, obrázky a zvuky (priečinok `assets/`)

Mapa, obrázky a zvuky sú obyčajné súbory, ktoré môžeš upraviť alebo nahradiť. Hra ich však nečíta priamo (prehliadač by ich pri otvorení dvojklikom nepustil), ale zo zbaleného súboru `js/data/assets.js` a mapu z `js/data/map.js`. **Po každej zmene v `assets/` spusti `python tools/pack_assets.py`.**

```
assets/
  maps/stredozem.json    mapa pre editor Tiled: terén, lesy, hory, hrady, dediny, cesty
  maps/teren-tiled.png   zmenšené dlaždice terénu, iba na úpravu v Tiled
  textures/              obrázky hradov podľa frakcie (map_castle_<f>.png) pre okná hradu
  audio/                 zvuky boja (sfx_<druh>_<n>.wav) a voliteľne hudba (music_*.ogg/mp3)
  nacitanie.webp         ilustrácia načítavacej obrazovky
  nacitanie-hry.webp     ilustrácia načítania uloženej hry (mapy)
  nacitanie-bitky.webp   ilustrácia načítania pred bitkou
  menu.webp              ilustrácia pozadia hlavného menu
```

Krajinu, hrady, dediny, postavy aj bojisko kreslí 3D vrstva (Three.js) kódom, bez externých modelov; terén 3D mapy sa tvorí z vrstiev mapy v `js/data/map.js`.

### Úprava mapy v editore Tiled

Otvor `assets/maps/stredozem.json` v [Tiled](https://www.mapeditor.org/). Vrstvy:

- **zem** – krajina (tráva, step, popol Mordoru, piesok, sneh, more), **lesy** – lesy a mŕtve stromy: maľuj dlaždicami.
- **hory** – body s vlastnosťami `druh` (snow, dark, doom), `velkost` a `variant`.
- **hrady**, **dediny**, **cesty** – polohy a vlastnosti (frakcia, ku ktorému hradu dedina patrí, odkiaľ kam vedie cesta).

Ulož mapu a spusti `python tools/pack_assets.py`.

### Výmena grafiky

- **Postavy a výbava:** každá zbraň, brnenie, štít, prilba a kôň má popis v tabuľke `GEAR` v `js/render/soldiers.js` (čítajú ho aj 3D modely, aj ikonky u kováča); druhy vojakov sú v `UNITS` tamtiež.
- **Hrady v oknách:** nahraď `assets/textures/map_castle_<f>.png` a spusti `pack_assets.py`.
- **Ilustrácie:** `assets/nacitanie.webp`, `assets/nacitanie-hry.webp`, `assets/nacitanie-bitky.webp` a `assets/menu.webp` sa pri skladaní jedného súboru vkladajú priamo do HTML.

### Zvuky a hudba

Zvuky boja sú v `assets/audio/` (`render_sfx.py` ich vie vytvoriť znova). Hra vyberá náhodný variant, mení výšku tónu a v bitke nastavuje hlasitosť a stereo podľa miesta. Ak pridáš `music_kraj`, `music_stred`, `music_mordor` alebo `music_bitka` (ogg/mp3), nahradia syntetickú hudbu v danej oblasti.

## Nástroje (`tools/`)

| Nástroj | Čo robí |
|---|---|
| `pack_assets.py` | zbalí mapu, obrázky a zvuky pre hru (spusti po každej zmene v `assets/`) |
| `export_map.py` | vytvorí mapu pre Tiled z dát hry (bežne netreba; používa `terrain.js`) |
| `render_sfx.py` | vyrenderuje zvuky boja do `assets/audio/` |
| `build_single.py` | zostaví celú hru do jedného HTML súboru `dist/vojvodca-single.html` (obrázky a skripty vložené) |

## História vývoja

Podrobný denník etáp (3D bitka, Warband boj, mapa, rozhranie) je v [`docs/historia-vyvoja.md`](docs/historia-vyvoja.md); je to záznam z minulosti, nie opis súčasnej štruktúry.


## Štruktúra kódu

Skripty sa načítavajú v poradí uvedenom v `Vojvodca Stredozeme.html` (rovnaký obsah má `index.html`) a zdieľajú globálny priestor premenných. Logika (`js/data`, `js/sim`, `js/ui`) nepozná Phaser – dá sa spustiť aj bez prehliadača (`npm test`).

```
js/
  core/               základ
    setup.js          plátno, rozmery sveta a bojiska (BW, BH), globálny stav hry, konštanty
    store.js          úložisko uložených hier: localStorage v prehliadači, súbory v počítačovej verzii; export uložení
  data/               čisté dáta: frakcie, hrady (map.js je generovaný z mapy), jednotky, výbava, príbeh, úspechy, rozhovory, spoločníci, rasy, miesta
    assets.js         zbalené obrázky a zvuky (generuje tools/pack_assets.py, neupravuj ručne)
  sim/                logika hry bez kreslenia
    world.js          pohyb hrdinu, tok dní, vojny a mier, Hora osudu, updMap
    lords.js, marshal.js, court.js, armies.js     AI lordov a tlúp, maršal, vzťahy a vernosť
    economy.js, trade.js, supply.js, perks.js     prosperita, obchod, jedlo a morálka družiny, strom perkov
    battle.js         bitka: jednotky, začiatok a koniec, výsledky, hradby;  field.js = bojisko podľa miesta na mape
    combat.js         boj: smerové údery, kryty, luk, nápor, morálka, rozkazy
    warband.js        miesto zásahu, šípy s gravitáciou, kone, jazdeckí lukostrelci
    tactics.js        taktická AI veliteľa;  siege.js = obliehanie;  bosses.js = bossovia a súboje veliteľov
    realm.js, chronicle.js, politics.js, story.js, quests.js, sidequests.js, companions.js, fellowship.js, prisoners.js, travel.js, voyage.js, ...
    game.js           nová hra, uloženie (SAVE_VERSION) a načítanie s migráciou starších uložení
  render/             kreslenie kódom na plátno (2D prvky rozhrania)
    soldiers.js       dáta vojakov a výbavy (UNITS, GEAR) a ikonky výbavy a vojakov
    figures.js        postavičky v izometrických miestnostiach a oknách
    portraits.js      portréty tvárí (rozhovory, tvorba postavy, encyklopédia)
    heraldry.js       erby, zástavy, koruna
  audio/
    sound.js          syntetické zvuky a hudba;  ambience.js = počasie;  room.js = kroky a šum miestností
    engine.js         prehrávanie zvukov zo súborov (Phaser), priestorový zvuk v bitke
  ui/                 herné okná: show/btn/row v dom.js opisujú okno (HTML), UIScene ich zrkadlí v Phaseri
    rooms.js, town.js, castle.js, tavern.js, village.js, places.js, kingdom.js, party.js, inventory.js, market.js, siegeui.js, lord.js,
    save.js, create.js (tvorba postavy), menu.js a menus.js (hlavné menu, prehľady), settings.js, loading.js, toolbar.js, hud.js, desktop.js
  engine/             Phaser a Three.js
    game.js           spustenie Phaseru (rozlíšenie 1440 × 960)
    art.js            textúry mapových obrázkov, zástavy a koruny kreslené do plátna
    icons.js          ikony rozhrania kreslené kódom
    tex.js            procedurálne textúry miestností a žiary svetiel
    3d/
      b3d.js          3D bitka (Three.js): terén, hradby, kostrové postavy a kone, animácie, bossovia, šípy, efekty, kamera, fotorežim
      b3dgfx.js       grafika 3D bitky: materiály a shadery postáv, erby, tráva, voda, obloha, farebné ladenie
      m3d.js          3D mapa: krajina z výškového poľa, hrady, dediny, postavy z bitky, kamera, premietanie štítkov
    scenes/
      BootScene.js    načítacia obrazovka (ilustrácia, lišta, citáty), textúry, zvuky, písma
      IntroScene.js   úvodná obrazovka s ilustráciou menu
      MapScene.js     mapa: kamera, klikanie, trasy ciest, štítky, minimapa
      BattleScene.js  bitka: načítanie, ovládanie myšou a klávesmi, pevný krok simulácie, počítadlo FPS
      IsoRoom.js      základ izometrických miestností (dedina, pamätihodnosti);  PlaceScene.js, VillageScene.js
      Room3Scene.js   základ 3D miestností;  TavernScene.js, CastleScene.js
      UIScene.js, UIDialog.js, UIRich.js, UIMaps.js   rozhranie: lišta, okná, bohaté obrazovky, minimapa a veľká mapa
vendor/               phaser.min.js (3.80.1), three.min.js (r159)
tools/                pomocné nástroje (viď vyššie);  terrain.js = generátor terénu pre export_map.py
tests/                sim.test.js (bez prehliadača), phaser_test.py, real_phaser_test.py, browser_test.py (Playwright), desktop_test.js (Electron)
desktop/              počítačová verzia pre Windows (Electron)
```

Hra vyžaduje **WebGL**: bitka aj mapa sú len 3D (staré 2D zobrazenie bolo odstránené).

### Ako to funguje

Simulácia (`js/sim`) je nezávislá od zobrazenia. Scény ju volajú (`updMap`, `updBattle`) a iba zobrazujú jej stav:

```
BootScene → IntroScene → MapScene ⇄ BattleScene
                 UIScene beží stále navrchu
```

Menu sú napísané v `js/ui` ako HTML (funkcie `show`/`btn`). UIScene ich „zrkadlí“: prečíta okno, nakreslí ho v Phaseri a kliknutie prepošle pôvodnému tlačidlu. Horná lišta a spodný panel sa zrkadlia rovnako (`#hud`, `tb`, `od`) a kreslia sa s ikonami z `js/engine/icons.js`.


## Skratky v kóde

| Skratka | Význam |
|---|---|
| `G` | hráč a stav hry (zlato, vojsko, výbava `eq`, kúpené veci `own`, sláva…) |
| `E` | armády veliteľov na mape |
| `TW`, `VL` | hrady a dediny |
| `U`, `LB` | jednotky v bitke a aktuálny súper |
| `FN`, `FC`, `BF`, `EC` | názvy, farby, farby zástav a erbov frakcií |
| `WR`, `AL`, `REL` | vojny, spojenectvá a vzťahy medzi frakciami |
| `FU`, `FK`, `SH` | elitné jednotky, jednotky frakcií, výbava |
| `QS`, `CP`, `SGB` | kapitoly príbehu, ciele ťažení, stav hradieb v bitke pri obliehaní (stav obliehania na mape je `TW[i].sg`) |
| `RES` | rozlíšenie plátna (2×) |
| `MW`, `WX` | počasie na mape a v bitke (WX.night = noc) |
| `G.qu`, `G.comp` | aktívne úlohy a spoločníci v družine |
| `GOODS`, `G.cargo` | druhy tovaru a náklad vo voze |
