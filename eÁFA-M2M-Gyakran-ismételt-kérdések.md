A dokumentum célja, hogy gyakorlati útmutatást nyújtson az eÁFA gép-gép (M2M) kapcsolatának használatához és a 2.0-s verziójú adatstruktúra alkalmazásához. Az egyes kérdésekre adott válaszok gyakorlati példákon keresztül mutatják be az áfabevallás elkészítésének és benyújtásának folyamatát az egyes gazdasági események adójogi megítélésétől és a megfelelő standard adókódok kiválasztásától kezdve az áfaanalitikát tartalmazó XML állomány összeállításán át egészen a bevallás sikeres benyújtásának ellenőrzéséig.

## Tartalomjegyzék

1. [Kinek kell már a 2027. júliust magában foglaló adómegállapítási időszakról teljesítendő áfabevallást az eÁFA rendszerben beadnia?](#1-kinek-kell-már-a-2027-júliust-magában-foglaló-adómegállapítási-időszakról-teljesítendő-áfabevallást-az-eáfa-rendszerben-beadnia)
2. [Miért tudja a könyvelőprogram lekérdezni a számlákat, ha a bevallás jóváhagyásakor jogosultsági hibát jelez?](#2-miért-tudja-a-könyvelőprogram-lekérdezni-a-számlákat-ha-a-bevallás-jóváhagyásakor-jogosultsági-hibát-jelez)
3. [Hogyan készíthető elő az Excelben vezetett áfaanalitika a gépi beküldéshez?](#3-hogyan-készíthető-elő-az-excelben-vezetett-áfaanalitika-a-gépi-beküldéshez)
4. [Mi a teendő, ha az adózó saját nyilvántartásában szereplő bizonylatok és az eÁFA rendszerből lekérdezett bizonylatlista között eltérés mutatkozik?](#4-mi-a-teendő-ha-az-adózó-saját-nyilvántartásában-szereplő-bizonylatok-és-az-eáfa-rendszerből-lekérdezett-bizonylatlista-között-eltérés-mutatkozik)
5. [Hogyan kell szerepeltetni az áfaanalitikában azokat a számlákat, amelyeken az egyes tételekre eltérő áfaszabályok vonatkoznak?](#5-hogyan-kell-szerepeltetni-az-áfaanalitikában-azokat-a-számlákat-amelyeken-az-egyes-tételekre-eltérő-áfaszabályok-vonatkoznak)
6. [Miért tartozhat a könyvelőprogramban alkalmazott 27 százalékos áfakódhoz több különböző standard adókód az eÁFA rendszerben?](#6-miért-tartozhat-a-könyvelőprogramban-alkalmazott-27-százalékos-áfakódhoz-több-különböző-standard-adókód-az-eáfa-rendszerben)
7. [Hogyan kell szerepeltetni az áfaanalitikában a telefonszolgáltatás díját, ha az azt terhelő áfának csak a 70 százaléka vonható le?](#7-hogyan-kell-szerepeltetni-az-áfaanalitikában-a-telefonszolgáltatás-díját-ha-az-azt-terhelő-áfának-csak-a-70-százaléka-vonható-le)
8. [Hogyan kell szerepeltetni az áfaanalitikában az év végi kiigazítást, ha a végleges levonási hányad eltér az év közben alkalmazott levonási hányadtól?](#8-hogyan-kell-szerepeltetni-az-áfaanalitikában-az-év-végi-kiigazítást-ha-a-végleges-levonási-hányad-eltér-az-év-közben-alkalmazott-levonási-hányadtól)
9. [Hogyan adókódolható a külföldi adóalanytól igénybe vett szolgáltatás fizetendő és levonható adója?](#9-hogyan-adókódolható-a-külföldi-adóalanytól-igénybe-vett-szolgáltatás-fizetendő-és-levonható-adója)
10. [Milyen feltételekkel szerepeltethetők az adómentes pénzügyi szolgáltatások bizonylatai összesítve az áfaanalitikában?](#10-milyen-feltételekkel-szerepeltethetők-az-adómentes-pénzügyi-szolgáltatások-bizonylatai-összesítve-az-áfaanalitikában)
11. [Hogyan kerülhető el a pénztárgéppel kiállított számlák kétszeres elszámolása az áfaanalitikában?](#11-hogyan-kerülhető-el-a-pénztárgéppel-kiállított-számlák-kétszeres-elszámolása-az-áfaanalitikában)
12. [Miért jelzi hibaként az eÁFA rendszer a melléklapok hiányát, ha az XSD séma szerint a sheetList csomópont kitöltése nem kötelező?](#12-miért-jelzi-hibaként-az-eáfa-rendszer-a-melléklapok-hiányát-ha-az-xsd-séma-szerint-a-sheetlist-csomópont-kitöltése-nem-kötelező)
13. [Hogyan kapcsolódnak az áfabevallásban szereplő számlák az A60 összesítő nyilatkozathoz?](#13-hogyan-kapcsolódnak-az-áfabevallásban-szereplő-számlák-az-a60-összesítő-nyilatkozathoz)
14. [Miért jelezhet hibát az eÁFA rendszer az áfaanalitika feldolgozásakor, ha az XML állomány előzetesen megfelelt a sémaellenőrzés követelményeinek?](#14-miért-jelezhet-hibát-az-eáfa-rendszer-az-áfaanalitika-feldolgozásakor-ha-az-xml-állomány-előzetesen-megfelelt-a-sémaellenőrzés-követelményeinek)
15. [Hogyan tölthető fel több részletben a nagy méretű áfaanalitika az eÁFA-ba?](#15-hogyan-tölthető-fel-több-részletben-a-nagy-méretű-áfaanalitika-az-eáfa-ba)
16. [Hogyan ellenőrizhető, hogy a gép-gép kapcsolaton keresztül kezdeményezett áfabevallás benyújtása sikeresen megtörtént-e?](#16-hogyan-ellenőrizhető-hogy-a-gép-gép-kapcsolaton-keresztül-kezdeményezett-áfabevallás-benyújtása-sikeresen-megtörtént-e)
17. [Hogyan javítható az áfaanalitikában feltárt hiba a bevallás benyújtása előtt, illetve a már benyújtott bevallás esetén?](#17-hogyan-javítható-az-áfaanalitikában-feltárt-hiba-a-bevallás-benyújtása-előtt-illetve-a-már-benyújtott-bevallás-esetén)


---

## 1. Kinek kell már a 2027. júliust magában foglaló adómegállapítási időszakról teljesítendő áfabevallást az eÁFA rendszerben beadnia?

Az általános forgalmi adóról szóló 2007. évi CXXVII. törvény (Áfa tv.) 383. §-a alapján a 2027. július 1-jét magában foglaló és az azt követő adómegállapítási időszakok áfabevallásait azoknak az adózóknak kell az eÁFA rendszeren keresztül benyújtaniuk, akiknél az alábbi három feltétel együttesen teljesül:

- A 2026. adóévben a legnagyobb adóteljesítménnyel rendelkező adózók közé tartoznak.
- A 2026. szeptember 1-jét magában foglaló adómegállapítási időszakban havi áfabevallásra kötelezettek.
- Gazdasági céllal belföldön letelepedettnek minősülnek.

A NAV az érintetteket 2026. december 15-ig elektronikusan értesítette. Havi áfabevallásnál az első eÁFA rendszerben teljesítendő érintett adómegállapítási időszak a 2027. júliusi időszak, melyről augusztus 23-ig kell az áfabevallást benyújtani. 2028. január 1-jétől főszabály szerint valamennyi adóalany számára kötelezővé válik az eÁFA rendszer használata. Az eÁFA kötelezővé válásáról részletesen a következő tájékoztatóban olvashat: [Két lépésben válik kötelezővé az eÁFA-rendszer használata - Nemzeti Adó- és Vámhivatal](https://nav.gov.hu/ado/eafa/informaciok/ket-lepesben-valik-kotelezove-az-eafa-rendszer-hasznalata).

**Az A60-as összesítő nyilatkozat 2027-ben is benyújtható az ÁNYK-n keresztül**, akkor is, ha az adózó az áfabevallását már kötelezően az eÁFA-ban teljesíti. Az A60-as nyilatkozat benyújtására az eÁFA rendszer is használható, ha az adózót összesítőnyilatkozat-tételi kötelezettség terheli, azonban az A60-at az áfabevallástól elkülönülten kell benyújtania M2M-en vagy a webes felületen keresztül.

**Példa:** Egy belföldön letelepedett kft. a legnagyobb adóteljesítményű adózók közé tartozik, és 2026 szeptemberében havi áfabevalló volt. Ha továbbra is havonta vallja be az áfát, a júniusra vonatkozó, júliusban esedékes bevallására még a korábbi szabályok érvényesek. A júliusi bevallását már az eÁFA-ban kell benyújtania, 2027. augusztus 23-ig.

---

## 2. Miért tudja a könyvelőprogram lekérdezni a számlákat, ha a bevallás jóváhagyásakor jogosultsági hibát jelez?

Az eÁFA minden műveletnél külön ellenőrzi a technikai felhasználó jogosultságát. Ha a lekérdezés sikerült, először azt érdemes megnézni, hogy az adott cég nevében eljáró technikai felhasználó a bevallást is jóváhagyhatja-e?

Az elsődleges felhasználó a NAV Felhasználókezelőben állítja be az interfész elérését, és ott hozza létre az aláírókulcsot és a cserekulcsot. Az egyes műveletekhez az eÁFA webes felületének Felhasználók menüpontjában adhat jogosultságot.

**Példa:** Egy könyvelőiroda külön technikai felhasználót használ a számlák letöltéséhez és a bevallások benyújtásához. Az elsőnek elegendő a „VM2M Kényelmi szolgáltatások, lekérdezések” jogosultság. Ha a program ezzel próbálja jóváhagyni a bevallást is, a beküldéshez azt a felhasználót kell kiválasztani, amelyik rendelkezik a „VM2M Bevallás jóváhagyás” jogosultsággal.

---

## 3. Hogyan készíthető elő az Excelben vezetett áfaanalitika a gépi beküldéshez?

Az Excelben vezetett áfaanalitika gépi feltöltéséhez a NAV által ingyenesen biztosított [eÁFA Tool](https://github.com/nav-gov-hu/eVAT-Tool/releases/tag/1.2.20) alkalmazás segít. Az alkalmazás az Excelben rendelkezésre álló adatokból az eÁFA rendszer által elvárt szerkezetű XML-állományt készít. Az alkalmazás használatához a saját áfaanalitikában szereplő adatokat az eÁFA Toolhoz tartozó [Excel sablon](https://github.com/nav-gov-hu/eVAT-Tool/releases/download/1.2.20/eAFA_ures_Excel_sablon_v3.xlsx) megfelelő oszlopaiba kell átmásolni, majd a kitöltött sablont be kell tölteni az alkalmazásba. A betöltött adatok az alkalmazásban bizonylatonként is áttekinthetők és szükség esetén módosíthatók, így az esetleges hibák javításához nem kell minden alkalommal visszatérni az Excel sablonhoz.

Az XML-állomány előállításakor az alkalmazás ellenőrzi, hogy annak szerkezete és adattartalma megfelel-e a NAV által közzétett M2M XML-sémában meghatározott követelményeknek. A sikeres sémaellenőrzés azonban önmagában még nem jelenti azt, hogy az áfaanalitikában szereplő adatok adószakmai szempontból is helyesek, ezért a feltöltés előtt érdemes különös figyelmet fordítani az alkalmazott standard adókódok és a levonható adó összegének ellenőrzésére.

**Példa:** A könyvelő az M2M export elkészítése után, az áfaanalitika ismételt áttekintése során észreveszi, hogy egy telefonszámlán a telefonszolgáltatás után felszámított 10 800 forint áfát teljes egészében levonható adóként rögzítette. A telefonszolgáltatásra vonatkozó 30 százalékos adólevonási korlátozás miatt azonban az áthárított áfából csak 7 560 forint vonható le. Mivel az eredetileg rögzített összeg az XML séma előírásainak megfelelt, a sémaellenőrzés során az alkalmazás nem jelzett hibát. A könyvelő ezért még a feltöltés előtt megkeresi az érintett számlát az eÁFA Toolban, és az áthárított adó összegének változatlanul hagyása mellett a levonható adó összegét 7 560 forintra módosítja, majd a javított adatokkal ismét elkészíti az M2M exportot.

---

## 4. Mi a teendő, ha az adózó saját nyilvántartásában szereplő bizonylatok és az eÁFA rendszerből lekérdezett bizonylatlista között eltérés mutatkozik?

Az eÁFA gép-gép kapcsolaton (M2M) keresztül történő használata során az adózó a saját nyilvántartása alapján állítja össze a rendszerbe feltöltendő áfaanalitikát. Az eÁFA rendszerből lekérdezhető bizonylatlista az adatszolgáltatások és a vámhatározatok alapján a NAV rendelkezésére álló adatokat tartalmazza, amelyeket az adózó a saját nyilvántartásában szereplő adatokkal való összehasonlításra, azok ellenőrzésére használhat fel.

Ha az összehasonlítás során az adózó eltérést tapasztal, elsőként azt érdemes ellenőriznie, hogy a lekérdezés során a megfelelő időszakot adta-e meg, valamint, hogy a rendszer befejezte-e a lekérdezés feldolgozását.

A gép-gép kapcsolaton (M2M) keresztül indított bizonylatlista lekérdezés két lépésben történik. Az adózó által használt szoftver a queryDocumentList művelettel kezdeményezi az adott időszakra vonatkozó bizonylatlista összeállítását, majd a NAV által válaszként visszaadott egyedi lekérdezési azonosító felhasználásával, a queryDocumentListResult műveleten keresztül kérdezheti le a feldolgozás aktuális állapotát, és annak befejezését követően az összeállított bizonylatlistát.

A lekérdezés során figyelembe kell venni, hogy a megadott kezdő- és záródátum között legfeljebb 35 nap telhet el, ezért például negyedéves bevallási gyakoriság esetén az érintett negyedév bizonylatait több részletben, például havi bontásban kell lekérdezni. Az elkészült adatállományt a rendszer 24 órán keresztül tárolja, ezt követően a lekérdezés eredményének törlése miatt új lekérdezést kell indítani.

Ha a bizonylatlistában olyan bizonylat nem szerepel, amelyről az adózónak adatszolgáltatási kötelezettsége volt, célszerű ellenőriznie, hogy e kötelezettségét megfelelően teljesítette-e. Számla esetén az adatszolgáltatás teljesítését az Online Számla rendszerben ellenőrizheti, pénztárgéppel kiállított bizonylat esetén pedig indokolt megvizsgálnia, hogy a pénztárgép az érintett időszakban olyan műszaki és üzemeltetési állapotban volt-e, amely lehetővé tette az adatszolgáltatás teljesítését.

Az adózónak az áfaanalitika összeállítása során a saját nyilvántartása, a rendelkezésére álló bizonylatok és az ügylet körülményei alapján kell megállapítania, hogy az adott ügyletet milyen módon kell figyelembe vennie az áfabevallásában, függetlenül attól, hogy a kapcsolódó bizonylat szerepel-e az eÁFA rendszerből lekérdezett bizonylatlistában.

**Példa:**

Egy magyarországi gazdasági társaság könyvelője az áfabevallás előkészítése során összeveti a könyvelésben szereplő kimenő számlákat az eÁFA rendszerből lekérdezett bizonylatlistával, és azt tapasztalja, hogy a társaság által kiállított egyik számla nem szerepel a lekérdezés eredményében.

A könyvelő ellenőrzi a lekérdezés során megadott időszakot és a feldolgozás állapotát, majd az Online Számla rendszerben megvizsgálja az érintett számlához kapcsolódó adatszolgáltatást. Ennek során megállapítja, hogy a számlázóprogram által beküldött adatszolgáltatás feldolgozása sikertelen volt.

A társaság gondoskodik a sikertelen adatszolgáltatás okának feltárásáról és a hiba elhárítását követően az adatszolgáltatási kötelezettség megfelelő teljesítéséről. A könyvelő a társaság saját nyilvántartása alapján az érintett számla adatait a megfelelő standard adókód alkalmazásával szerepelteti az áfaanalitikában, függetlenül attól, hogy a számla a lekérdezés időpontjában nem szerepelt az eÁFA rendszerből lekérdezett bizonylatlistában.

---

## 5. Hogyan kell szerepeltetni az áfaanalitikában azokat a számlákat, amelyeken az egyes tételekre eltérő áfaszabályok vonatkoznak?

Egy számlán belül több olyan termékértékesítés vagy szolgáltatásnyújtás is szerepelhet, amelyekre eltérő adómérték vonatkozik, vagy a számla befogadója eltérő mértékben jogosult az előzetesen felszámított adó levonására. Az áfaanalitika összeállításakor ezért az egyes tételeket az ügyletre vonatkozó áfaszabályok figyelembevételével kell besorolni, és az eltérő adókezelést igénylő tételeket egymástól elkülönítve kell szerepeltetni.

Az eÁFA M2M rendszer ugyanakkor arra is lehetőséget biztosít, hogy ugyanazon számla eltérő adókezelést igénylő tételeit az adózó az áfaanalitikában külön tételsorokon szerepeltesse, anélkül, hogy ez a bizonylat többszöri elszámolását jelentené. Ilyen esetben viszont az adott számlához tartozó valamennyi sorban ugyanazt a számlasorszámot kell feltüntetni a bizonylat azonosítására szolgáló sourceDocumentId mezőben, míg az áfaanalitika egyes sorainak egyedi sorszámát a lineNumber mezőben kell megadni.

A sorszámozás során arra is figyelemmel kell lenni, hogy a lineNumber az áfaanalitika adott tételének sorszámát azonosítja, ezért a sorszámozás az áfaanalitika egészére vonatkozik, és az egyes számlák rögzítésekor nem kezdődik újra.

A számla kiállításának időpontját a sourceDocumentIssueDate mezőben kell feltüntetni. A taxpointDate mezőben az áfafizetési kötelezettséget keletkeztető ügylet esetében azt a dátumot kell megadni, amikor az Áfa tv. szerint az adófizetési kötelezettség keletkezik, míg a levonási jogot keletkeztető ügylet esetében azt a dátumot, amikor az Áfa tv. szerint az adólevonási jogosultság megnyílik. A két időpont az ügylet jellegétől és az arra vonatkozó áfaszabályoktól függően eltérhet egymástól.

**Példa:** Egy gazdasági társaság az SZ-314 sorszámú számlán szereplő mobiltelefon beszerzését terhelő áfát teljes egészében levonhatja, míg az ugyanezen a számlán feltüntetett havi telefonszolgáltatás díját terhelő áfának az Áfa tv. 124. § (3) bekezdése szerinti adólevonási korlátozás miatt csak a 70 százalékát helyezheti levonásba.

Az áfaanalitika méretének csökkentése érdekében elsődlegesen javasolt, hogy a könyvelő a számlán szereplő két tétel adatait egyetlen áfaanalitika tételsoron belül, két különálló taxInformation csomópontban szerepeltesse. Ebben az esetben a tételsor sorszámát (lineNumber) és az SZ-314 számlasorszámot (sourceDocumentId) elegendő egyszer megadni.

Az első taxInformation csomópontban a könyvelő a mobiltelefon beszerzéséhez, a másodikban pedig a havi telefonszolgáltatás igénybevételéhez kapcsolódó adózási adatokat szerepelteti. A telefonszolgáltatás esetében a taxAmount mezőben az előzetesen felszámított áfa teljes összegét, a deductionRate mezőben a levonási hányadot (0.7), a deductionAmount mezőben pedig a levonható adó összegét tünteti fel.

A könyvelőnek arra is lehetősége van, hogy a készülék beszerzését és a telefonszolgáltatás igénybevételét az áfaanalitikában két külön tételsoron szerepeltesse. Ebben az esetben a sourceDocumentId mezőben mindkét tételsoron az SZ-314 számlasorszámot, míg a lineNumber mezőben eltérő sorszámokat kell megadnia.

A levonási hányadot (deductionRate) és a levonható adó összegét (deductionAmount) mindkét megoldás esetén kizárólag a telefonszolgáltatáshoz kapcsolódóan szükséges megadni. E mezők kitöltéséről a 7. pont tartalmaz részletesebb információkat és példát.

---

## 6. Miért tartozhat a könyvelőprogramban alkalmazott 27 százalékos áfakódhoz több különböző standard adókód az eÁFA rendszerben?

A könyvelőprogramokban alkalmazott saját áfakódok kialakítása és részletezettsége az adott vállalkozás számviteli és adózási gyakorlatától, valamint az alkalmazott szoftver beállításaitól függ. Előfordulhat, hogy a vállalkozás ugyanazzal az áfakóddal tartja nyilván valamennyi 27 százalékos adómérték alá tartozó belföldi értékesítését, a bevallás összeállításakor azonban ezek közül egyes ügyletek adatait a bevallás további soraiban is fel kell tüntetnie.

Az eÁFA rendszerben a standard adókódok az alkalmazott adómérték mellett azt is meghatározzák, hogy az adott ügylethez kapcsolódó adóalapot és adóösszeget az áfabevallás mely sorában vagy soraiban kell szerepeltetni. A megfelelő standard adókód kiválasztásához ezért az adómértéken túl az ügylet jellegét, az adózó ügyletben betöltött szerepét, valamint a fizetendő adó megállapítására és az adólevonási jog gyakorlására vonatkozó szabályokat is figyelembe kell venni.

A saját áfakódok és a standard adókódok egymásnak történő megfeleltetésekor érdemes áttekinteni, hogy az egyes saját áfakódok alatt milyen gazdasági eseményeket tart nyilván a vállalkozás. Amennyiben ezek között olyan ügyletek is szerepelnek, amelyekről a bevallásban eltérő adattartalommal kell számot adni, a megfelelő standard adókód meghatározásához a könyvelésben rendelkezésre álló további adatokra is szükség lehet.

A NAV által közzétett [standard adókód katalógus](https://github.com/nav-gov-hu/eVAT/tree/master/docs/standard_adokod) gép-gép kapcsolaton keresztül is lekérdezhető a queryTaxCodeCatalog művelettel, amely a taxpointDate mezőben megadott napon hatályos adókódokat tartalmazó katalógust adja vissza. Az áfaanalitikában az adott ügylethez tartozó standard adókódot a standardTaxCode mezőben kötelező megadni, emellett a vállalkozás a saját nyilvántartásában alkalmazott áfakódot is feltüntetheti az ownTaxCode mezőben.

**Példa:** Egy vállalkozás a könyvelőprogramjában ugyanazt a 27 százalékos áfakódot alkalmazza a belföldi termékértékesítések és az ilyen értékesítésekre kapott előlegek könyvelésekor.

A könyvelő az áfaanalitika összeállításakor a belföldi termékértékesítéshez az MP07 standard adókódot rendeli, amely alapján az adóalap és a fizetendő adó összege az áfabevallás 07. sorába kerül. A kapott előleg esetében azonban az adóalapot és az adó összegét a 07. sorban szereplő adatokból a bevallás 45. sorában is ki kell emelni, ezért az előleghez az MP07 DP45 összetett standard adókódot kell hozzárendelni.

---

## 7. Hogyan kell szerepeltetni az áfaanalitikában a telefonszolgáltatás díját, ha az azt terhelő áfának csak a 70 százaléka vonható le?

Az Áfa tv. 124. § (3) bekezdése alapján a vezetékes és a vezeték nélküli telefonszolgáltatást, valamint az internetprotokollt alkalmazó, beszédcélú szolgáltatást terhelő előzetesen felszámított adó 30 százaléka főszabály szerint nem vonható le. Ha az adóalanyra az adólevonási korlátozás alóli kivételek egyike sem alkalmazható, és az adólevonási jogát egyéb körülmény sem korlátozza, a szolgáltatást terhelő áfa 70 százalékát helyezheti levonásba.

Az áfaanalitikában az adólevonási korlátozás ellenére is a telefonszolgáltatás teljes adóalapját és a szolgáltató által áthárított adó teljes összegét kell feltüntetni. Az adólevonási korlátozás mértékével tehát sem a taxBase mezőben szereplő adóalapot, sem a taxAmount mezőben szereplő adóösszeget nem kell csökkenteni.

A 27 százalékos adómérték alá tartozó belföldi telefonszolgáltatás igénybevétele esetén az MD66 standard adókódhoz tartozó, levonható adóra vonatkozó adópozíción (DEDUCTIBLE) belül a deductionOptions csomópont kitöltésével kell megadni, hogy az adóalany az előzetesen felszámított adó mekkora részét helyezi levonásba.

A deductionRate mezőben a levonható adó hányadát kell tizedes tört formájában megadni, így 70 százalékos levonási hányad esetén a mező értéke 0.7. Az ennek figyelembevételével meghatározott levonható adó összegét a deductionAmount mezőben kell feltüntetni.

**Példa:** A nettó 40 000 Ft-os telefondíjat 10 800 Ft áfa terheli. Ennek 70%-a, vagyis 7 560 Ft vonható le. Az XML-ben a 70%-ot 0.7 formában kell megadni. A fennmaradó 3 240 Ft-ot külön soron már nem kell szerepeltetni.

**Szemléltető XML-részlet az analitikai tételhez**

```xml
<taxInformation xmlns="http://schemas.nav.gov.hu/EAR/2.0/data">
  <standardTaxCode>MD66</standardTaxCode>
  <taxPosition>
    <positionType>DEDUCTIBLE</positionType>
    <taxBase>40000</taxBase>
    <taxAmount>10800</taxAmount>
    <deductionOptions>
      <deductionRate>0.7</deductionRate>
      <deductionAmount>7560</deductionAmount>
    </deductionOptions>
  </taxPosition>
</taxInformation>
```

---

## 8. Hogyan kell szerepeltetni az áfaanalitikában az év végi kiigazítást, ha a végleges levonási hányad eltér az év közben alkalmazott levonási hányadtól?

Ha az adóalany adólevonásra jogosító és adólevonásra nem jogosító tevékenységet egyaránt végez, az Áfa tv. 123. §-a alapján elsődlegesen tételes elkülönítéssel kell megállapítania, hogy a beszerzéseit terhelő előzetesen felszámított adó milyen mértékben kapcsolódik az adólevonásra jogosító tevékenységéhez. Ha a beszerzett termék vagy az igénybe vett szolgáltatás jellegéből, illetve felhasználásának módjából adódóan a tételes elkülönítés nem lehetséges, és az adóalany más, megfelelő megosztási módszert sem alkalmaz, az előzetesen felszámított adót az Áfa tv. 5. számú mellékletében meghatározott számítási módszer szerint kell arányosan megosztania.

Az eÁFA rendszerben az áfaanalitika összeállításakor külön kell kezelni az adott bevallási időszakban arányosítással érintett beszerzéseket és a korábbi bevallási időszakokban már levonásba helyezett adó kiigazítását.

Az év közben alkalmazott ideiglenes levonási hányad alapján elszámolt beszerzéseknél az áfaanalitikában az érintett számlákhoz kapcsolódóan a teljes adóalapot (taxBase) és az előzetesen felszámított adó teljes összegét (taxAmount) kell feltüntetni. Emellett a deductionOptions csomóponton belül meg kell adni az alkalmazott levonási hányadot (deductionRate), valamint az annak figyelembevételével ténylegesen levonásba helyezett adó összegét (deductionAmount) is.

Az év végi elszámolás során a tárgyévi adatok alapján meghatározott végleges levonási hányad alkalmazásával ismételten meg kell állapítani az arányosítással érintett beszerzések után levonható adó összegét, majd azt össze kell vetni az év közben már levonásba helyezett adó összegével. A különbözet előjelétől függően a korábban levont adó összegét növelni vagy csökkenteni kell.

A kiigazítás az áfaanalitikában egy külön számviteli bizonylat alapján, összesítetten is elszámolható, így az év közben arányosítással érintett számlák adatait nem szükséges egyenként módosítani és ismételten beküldeni.

**Példa:** Egy gazdasági társaság az év során olyan szolgáltatást vesz igénybe, amely egyaránt szolgálja az adólevonásra jogosító és az arra nem jogosító tevékenységét. A szolgáltatás nettó ellenértéke 100 000 forint, amelyet 27 000 forint áfa terhel. A társaság az év közben alkalmazott 82 százalékos ideiglenes levonási hányad alapján 22 140 forintot helyezett levonásba.

A tárgyévi adatok alapján meghatározott végleges levonási hányad 90 százalék, így a társaságot összesen 24 300 forint összegben illeti meg az adólevonási jog. Az év végi kiigazítás eredményeként tehát további 2 160 forintot helyezhet levonásba.

A könyvelő a különbözetet az MD68 standard adókód alkalmazásával számolja el, a taxBase mezőben az eredeti 100 000 forintos adóalapot, a taxAmount mezőben pedig a levonható adó 2 160 forintos növekményét tünteti fel. Mivel ez az összeg már a két levonási hányad különbözetének figyelembevételével meghatározott adóösszeg, a kiigazító tételnél a deductionOptions csomópontot nem kell kitölteni.

**Szemléltető XML-részlet az analitikai tételhez**

```xml
<taxInformation xmlns="http://schemas.nav.gov.hu/EAR/2.0/data">
  <standardTaxCode>MD68</standardTaxCode>
  <taxPosition>
    <positionType>DEDUCTIBLE</positionType>
    <taxBase>100000</taxBase>
    <taxAmount>2160</taxAmount>
  </taxPosition>
</taxInformation>
```

---

## 9. Hogyan adókódolható a külföldi adóalanytól igénybe vett szolgáltatás fizetendő és levonható adója?

Külföldi adóalanytól igénybe vett szolgáltatások esetében az áfakötelezettség megállapításához elsőként azt kell megvizsgálni, hogy az adott szolgáltatás teljesítési helye az áfaszabályok alapján melyik országban van, és az ügylet után a szolgáltatás nyújtóját vagy annak igénybevevőjét terheli-e az adófizetési kötelezettség.

Ha a szolgáltatás teljesítési helye például az Áfa tv. 37. § (1) bekezdése alapján belföld, és a szolgáltatás nyújtója belföldön gazdasági céllal nem telepedett le, úgy az Áfa tv. 140. § a) pontja értelmében a szolgáltatást igénybe vevő belföldi adóalany köteles megállapítani és bevallani az ügylet után fizetendő áfát.

A szolgáltatás igénybevevőjét az általa fizetendő adóként megállapított áfa tekintetében adólevonási jog is megilletheti. Az Áfa tv. 120. § b) pontja alapján az adóalany olyan mértékben jogosult az általa megállapított adó levonására, amilyen mértékben az igénybe vett szolgáltatást adólevonásra jogosító gazdasági tevékenységéhez használja fel, feltéve, hogy az adólevonási jog gyakorlásának egyéb feltételei is teljesülnek.

A fizetendő adó teljes összegét attól függetlenül meg kell állapítani, hogy az adóalanyt az adott szolgáltatás tekintetében teljes egészében, részben vagy egyáltalán nem illeti meg az adólevonási jog. Az adólevonási jog gyakorlásakor figyelemmel kell lenni arra is, hogy az Áfa tv. 153/A. § (1) bekezdés a) pontja alapján az ilyen szolgáltatás igénybevételéhez kapcsolódó levonható adó abban az adómegállapítási időszakban érvényesíthető, amelyben az adólevonási jog keletkezett.

Az eÁFA rendszerben az ilyen ügyletek elszámolását az összetett standard adókódok teszik lehetővé, amelyek alkalmazásával ugyanazon analitikai tételen belül a fizetendő adóra (PAYABLE) és a levonható adóra (DEDUCTIBLE) vonatkozó adatok egyaránt megadhatók.

**Példa:** Egy magyarországi gazdasági társaság egy kizárólag Ausztriában letelepedett adóalanytól, 100 000 forint értékben üzletviteli tanácsadást vesz igénybe. A szolgáltatás teljesítési helye Magyarország, ezért a magyar társaságnak a szolgáltatás ellenértéke után 27 000 forint fizetendő áfát kell megállapítania. Mivel a tanácsadást kizárólag adólevonásra jogosító tevékenységéhez veszi igénybe, és az adólevonási jog gyakorlásának valamennyi feltétele teljesül, a megállapított áfát ugyanabban a bevallási időszakban teljes egészében levonásba is helyezheti.

A könyvelő az ügyletet az MP18 MD67 összetett standard adókód alkalmazásával szerepelteti az áfaanalitikában olyan módon, hogy két adópozíciót (taxPosition csomópontot) nyit meg. Az egyikben az adópozíció fizetendőként (positionType=PAYABLE), a másikban levonhatóként (positionType=DEDUCTIBLE) szerepel, ugyanakkor mind a fizetendő, mind a levonható adóhoz tartozó adópozícióban 100 000 forint adóalapot (taxBase) és 27 000 forint adóösszeget (taxAmount) tüntet fel.

Az ügylethez kapcsolódó adatok így az áfabevallás 18. sorában a fizetendő adó, a 67. sorában pedig a levonható adó között jelennek meg. Bár a két összeg megegyezik, és az ügylet összességében nem befolyásolja az elszámolandó adó összegét, a bevallásban mindkét jogcímen szerepeltetni kell az adatokat.

---

## 10. Milyen feltételekkel szerepeltethetők az adómentes pénzügyi szolgáltatások bizonylatai összesítve az áfaanalitikában?

Az áfabevallás 08. sorában feltüntetendő közérdekű vagy speciális jellegére tekintettel adómentes (tárgyi adómentes) ügyletek adóalapja az áfaanalitikában bevallási időszakon belül, standard adókódonként összesítve szerepeltethető, amennyiben azokról az Áfa tv. rendelkezései alapján nem kötelező számlát kibocsátani.

Az összesítés lehetősége nem terjed ki azokra az ügyletekre, amelyekről az Áfa tv. rendelkezései alapján számlát kötelező kibocsátani. Ezeket az áfaanalitikában számlánként kell szerepeltetni, akkor is, ha az ügyletek ellenértékét az áfabevallás ugyanazon sorában kell feltüntetni.

Az összesített adatok szerepeltetése esetén is olyan részletezettségű nyilvántartást kell vezetni, amelyből utólag egyértelműen megállapítható, hogy az áfaanalitikában feltüntetett összeg mely ügyletek ellenértékéből tevődik össze, és azokhoz milyen számviteli bizonylatok kapcsolódnak.

Az összesítés lehetősége nem vonatkozik azokra a tárgyi adómentes ügyletekre, amelyekről számlát kell kibocsátani, és azokra az esetekre sem, amikor az adóalany a számlaadási kötelezettséggel járó ügyletéről kibocsátott számlában szerepeltet – egyébként nem számla köteles – tárgyi adómentes tételt. Utóbbi esetekben az analitikában a számlaadatok szerepeltetendők.

**Példa:** Egy havi áfabevallásra kötelezett bank ugyanazon bevallási időszakban három adómentes pénzügyi szolgáltatás után 150 000, 175 000 és 125 000 forint összegű díjat számít fel ügyfeleinek. A bank mindhárom ügylet tekintetében mentesül a számlakibocsátási kötelezettség alól, és a szolgáltatások teljesítéséről egyéb számviteli bizonylatot állít ki.

Mivel mindhárom szolgáltatáshoz az MP08 standard adókód tartozik, a bank a havi áfaanalitikában a három díjbevételt egyetlen összesített tételként is szerepeltetheti, amelyhez az adóalap (taxBase) mezőben 450 000 forintot tüntet fel. Az így összesített ellenérték az áfabevallás 08. sorába kerül.

---

## 11. Hogyan kerülhető el a pénztárgéppel kiállított számlák kétszeres elszámolása az áfaanalitikában?

Az eÁFA rendszer a pénztárgéppel kiállított nyugták adatait pénztárgépenként és forgalmi gyűjtőnként, napi szinten összesíti. Az összesítés alapját az adott napon kibocsátott nyugták adatai képezik, függetlenül a pénztárgép nap végi zárásában szereplő adatoktól.

A pénztárgéppel kiállított számlák, ideértve az egyszerűsített számlákat is, az Online Számla rendszeren keresztül, számlaadatként kerülnek az eÁFA rendszerbe, így azok a forrásadatok lekérdezésekor a napi szinten összesített nyugtaadatoktól elkülönítetten jelennek meg.

Az áfaanalitikában a pénztárgéppel kiállított számlákat számlánként, INVOICE bizonylattípussal, míg a nyugtával bizonylatolt értékesítések napi szinten összesített adatait DAILY_SUMMARY bizonylattípussal kell szerepeltetni.

Amennyiben az adózó könyvelésében a pénztárgép napi forgalma a számlával és a nyugtával bizonylatolt értékesítések ellenértékét együttesen tartalmazza, az áfaanalitika összeállításakor gondoskodni kell ezek elkülönítéséről annak érdekében, hogy ugyanazon értékesítés adóalapja és az ahhoz kapcsolódó fizetendő adó összege csak egyszer szerepeljen az áfaanalitikában. Mindkét elszámolási mód esetében arra kell ügyelni, hogy ugyanazon értékesítés adóalapja és az ahhoz kapcsolódó fizetendő adó összege csak egyszer szerepeljen az áfaanalitikában.

A DAILY_SUMMARY bizonylattípus alkalmazásakor a nyugtával bizonylatolt értékesítések adatait pénztárgépenként és forgalmi gyűjtőnként, napi szinten összesítve, a megfelelő standard adókódok alkalmazásával kell feltüntetni. Amennyiben ugyanazon pénztárgép adott napi nyugtaadatait az adózó több analitikai tételsoron szerepelteti, a bizonylat azonosítására szolgáló sourceDocumentId mezőt valamennyi érintett tételsoron azonos értékkel kell kitölteni. A DAILY_SUMMARY bizonylattípus esetében a sourceDocumentId mezőben kizárólag a pénztárgép AP számát kell feltüntetni, például A12345678 formában. A napi zárás sorszámának vagy sorszámtartományának megadása nem szükséges. A Pénztárgép Portálon rögzített nyugták esetében a sourceDocumentId mezőben az adatrögzítés azonosítóját kell megadni.

**Példa:** Egy kiskereskedelmi vállalkozás pénztárgépének napi zárása alapján az aznapi értékesítéseket összesen 135 000 forint fizetendő áfa terheli, amelyből 27 000 forint a pénztárgéppel kiállított számlákhoz kapcsolódik.

Mivel a vállalkozás könyvelésében a pénztárgép napi forgalma a számlával és a nyugtával bizonylatolt értékesítéseket együttesen tartalmazza, a könyvelő az áfaanalitika összeállításakor elkülöníti a két bizonylattípushoz kapcsolódó adóalapot és adóösszeget.

A pénztárgéppel kiállított számlák adatait számlánként, INVOICE bizonylattípussal, összesen 27 000 forint fizetendő áfával, míg a nyugtával bizonylatolt értékesítések összesített adatait DAILY_SUMMARY bizonylattípussal, összesen 108 000 forint fizetendő áfával szerepelteti az áfaanalitikában. Így az analitikában elszámolt fizetendő áfa összege megegyezik a pénztárgép napi zárásában szereplő 135 000 forinttal.

---

## 12. Miért jelzi hibaként az eÁFA rendszer a melléklapok hiányát, ha az XSD séma szerint a sheetList csomópont kitöltése nem kötelező?

Az eÁFA rendszerben alkalmazott XSD séma kialakításánál figyelembe kellett venni, hogy az adóalanyok gazdasági tevékenységétől és az adott bevallási időszakban teljesített ügyleteiktől függően eltérő melléklapok kitöltésére lehet szükség. Előfordulhat olyan bevallási időszak is, amelyben az adóalanynak egyetlen melléklaphoz kapcsolódóan sem keletkezik adatszolgáltatási kötelezettsége, ezért a melléklapok adatait tartalmazó sheetList csomópont kitöltését az XSD séma általános jelleggel nem írja elő.

Az XSD séma szerinti opcionális kitöltés ugyanakkor nem jelenti azt, hogy az adózó szabadon dönthet a melléklapok benyújtásáról. Azt, hogy az adott bevallási időszakban mely melléklapokat kell kitölteni, az áfaanalitikában szereplő ügyletekre vonatkozó adózási és adatszolgáltatási szabályok határozzák meg.

Az eÁFA rendszer a feltöltött állomány feldolgozása során azt is ellenőrzi, hogy az áfaanalitikában alkalmazott standard adókódokhoz tartozó kötelező melléklapok szerepelnek-e a beküldött XML állományban. Ha valamelyik előírt melléklap hiányzik, a rendszer az F0004 (MISSING_SHEETLIST) hibaüzenetet küldi vissza. A hiba javításához az érintett melléklap adataival ki kell egészíteni az állományt, majd a javított adattartalommal ismételten el kell végezni a feltöltést.

**Példa:** Egy gépjármű-kereskedelemmel foglalkozó magyar vállalkozás továbbértékesítési céllal egy másik uniós tagállamból olyan személygépkocsit szerez be, amely az Áfa tv. alkalmazásában nem minősül új közlekedési eszköznek. A vállalkozásnak a Közösségen belüli termékbeszerzés után 27 százalékos adómértékkel kell megállapítania a fizetendő adót, amelynek levonására is jogosult, ezért az ügyletet az MP14 MD69 PG09 összetett standard adókóddal szerepelteti az áfaanalitikában.

Az adókód PG09 eleme arra utal, hogy a vállalkozásnak az áfabevallás 09-es melléklapján a beszerzett személygépkocsi alvázszámáról is adatot kell szolgáltatnia. Ha az alvázszám a könyveléshez rendelkezésre bocsátott nyilvántartásban nem szerepel, a könyvelőnek a hiányzó adatot be kell szereznie és rögzítenie kell, majd a 09-es melléklap adataival kiegészítve ismételten elő kell állítania és fel kell töltenie a teljes XML állományt.

---

## 13. Hogyan kapcsolódnak az áfabevallásban szereplő számlák az A60 összesítő nyilatkozathoz?

A Közösségen belüli termékértékesítésekhez, termékbeszerzésekhez, valamint szolgáltatásnyújtásokhoz és szolgáltatás igénybevételekhez kapcsolódóan az adóalanynak az áfabevallási kötelezettsége mellett az Áfa tv. 4/A. számú mellékletében meghatározott esetekben összesítő nyilatkozatot is be kell nyújtania.

Az áfabevallás és az A60-as összesítő nyilatkozat az eÁFA rendszer használata esetén is két önálló kötelezettség, így az áfabevallás benyújtásával az adóalany az összesítő nyilatkozattételi kötelezettségét még nem teljesíti.

Az Áfa tv. 4/A. számú melléklet I. részének új 6/A. pontja alapján a 2027. január 1-jét magában foglaló összesítő nyilatkozatadási időszaktól kezdődően az eÁFA rendszerben bevallási kötelezettségüket teljesítő adóalanyoknak lehetőségük nyílik arra, hogy az összesítő nyilatkozatban szereplő ügyleteikről a partnerenként összesített adatok mellett ügyletenként is adatot szolgáltassanak. A tételes adatszolgáltatás az adóalany választása alapján teljesíthető.

Az A60-as összesítő nyilatkozathoz közzétett M2M XSD séma lehetővé teszi, hogy az adóalany az egyes közösségi partnerekhez tartozó összesített adatokhoz az azok alapjául szolgáló bizonylatok adatait is hozzárendelje. Ha az adóalany él a tételes adatszolgáltatás lehetőségével, az adott partnerhez tartozó bizonylatokat a sourceDocumentList csomóponton belül, bizonylatonként külön sourceDocumentItem elemben kell szerepeltetnie.

Az egyes bizonylatokhoz kapcsolódóan a bizonylat sorszámát (sourceDocumentId), az ügylethez rendelt áfabevallásban szereplő standard adókódot (standardTaxCode), valamint az adóalap összegét (taxBase) is meg kell adni. Ezáltal az összesítő nyilatkozatban partnerenként feltüntetett ellenérték közvetlenül összevethető az áfaanalitikában szereplő, azonos ügyletekhez kapcsolódó bizonylatok adataival.

**Példa:** Egy magyarországi gazdasági társaság ugyanazon bevallási időszakban két alkalommal vesz igénybe üzletviteli tanácsadást egy Ausztriában letelepedett adóalanytól. Az osztrák szolgáltató az egyik szolgáltatásról 100 000 forint, a másikról 60 000 forint értékben állít ki számlát.

A könyvelő az áfaanalitikában mindkét számlát a saját sorszámával és a hozzá tartozó adóalappal szerepelteti, míg az A60-as összesítő nyilatkozat 04-es lapján az osztrák partner közösségi adószámához kapcsolódóan a két szolgáltatás áfa nélkül számított ellenértékét összesítve, 160 000 forint összegben tünteti fel.

Ha a társaság a tételes adatszolgáltatást választja, a 160 000 forintos összesített ellenértékhez kapcsolódóan a 100 000 és a 60 000 forint összegű számla adatait is megadja, így az összesítő nyilatkozatból az is megállapítható, hogy az adott partnerhez tartozó összeg mely bizonylatokból tevődik össze.

---

## 14. Miért jelezhet hibát az eÁFA rendszer az áfaanalitika feldolgozásakor, ha az XML állomány előzetesen megfelelt a sémaellenőrzés követelményeinek?

Az áfaanalitikát tartalmazó XML állomány előállításakor a NAV által közzétett XSD séma segítségével ellenőrizhető, hogy az állomány szerkezete, az egyes mezőkben szereplő adatok típusa és formátuma megfelel-e az előírt követelményeknek. A sémaellenőrzés során így már a feltöltést megelőzően kiszűrhetők például a kötelezően kitöltendő mezők hiányából, a dátumok helytelen formátumából vagy az egyes mezőkben megengedett karakterhossz túllépéséből eredő hibák.

A sikeres sémaellenőrzés azonban önmagában még nem jelenti azt, hogy az áfaanalitikában szereplő adatok valamennyi adószakmai és üzleti ellenőrzési szabálynak megfelelnek.

Az eÁFA rendszer a feltöltött állomány feldolgozása során az egyes adatok közötti összefüggéseket is vizsgálja, így többek között ellenőrzi, hogy az alkalmazott standard adókód az adott ügylethez kapcsolódó adófizetési kötelezettség, illetve adólevonási jog keletkezésének időpontjában érvényes volt-e, valamint, hogy az áfaanalitika tételei alapján számított adóösszegek összhangban vannak-e az adóalany által megadott összesített adatokkal.

Az ellenőrzések eredményeként az eÁFA rendszer által küldött üzenetek feldolgozásakor különbséget kell tenni a bevallás benyújtását megakadályozó hibák és a figyelmeztetések között.

- Hiba (ERROR) esetén az adózónak a bevallás benyújtása előtt fel kell tárnia a hiba okát, és a javított adatokat tartalmazó állományt ismételten fel kell töltenie az eÁFA rendszerbe.
- Figyelmeztetés (WARN) esetén a rendszer olyan lehetséges eltérésre vagy összefüggésre hívja fel a figyelmet, amelynek megítéléséhez az ügylet körülményeinek ismerete is szükséges lehet. Az adózónak ilyenkor az érintett bizonylatok és a saját nyilvántartása alapján célszerű ellenőriznie az adatok helyességét. Amennyiben az adatok megfelelnek a gazdasági eseménynek és a vonatkozó adózási szabályoknak, a bevallás a figyelmeztetés ellenére is benyújtható.

A hiba vagy a figyelmeztetés okának feltárását segíti, ha a rendszer által visszaküldött válaszüzenet tartalmazza a pointer elemet, amely alapján azonosítható az áfaanalitika érintett sora, illetve az ellenőrzés során kifogásolt adatot tartalmazó mező.

**Példa:** Egy vállalkozás könyvelőprogramja egy szeptemberi teljesítésű ügylethez olyan standard adókódot rendel, amely csak október 1-jétől érvényes. Mivel az adókód formátuma megfelel az XML sémában meghatározott követelményeknek, az előzetes sémaellenőrzés során a program nem jelez hibát.

Az eÁFA rendszer azonban a feltöltött áfaanalitika feldolgozásakor összeveti a taxpointDate mezőben szereplő dátumot a standardTaxCode mezőben megadott adókód érvényességi időszakával, és az eltérés miatt I0011 (INVALID_TAXCODE) hibaüzenetet küld.

A könyvelő a hibaüzenet alapján megkeresi az érintett tételt az áfaanalitikában, majd a számla és az ügylet körülményei alapján ellenőrzi a taxpointDate mezőben feltüntetett dátum helyességét. Amennyiben a szeptemberi időpont helyes, az erre a napra érvényes standard adókód katalógusból kiválasztja az ügyletnek megfelelő adókódot, majd a javított áfaanalitikát ismételten feltölti az eÁFA rendszerbe.

---

## 15. Hogyan tölthető fel több részletben a nagy méretű áfaanalitika az eÁFA-ba?

A jelentős számú bizonylatot kezelő adózóknál előfordulhat, hogy az adott bevallási időszakra vonatkozó áfaanalitikát tartalmazó XML állomány mérete tömörítést követően is meghaladja az egyetlen kérésben továbbítható adatmennyiséget. Az eÁFA gép-gép kapcsolaton keresztül lehetőséget biztosít az ilyen állományok több részletben történő feltöltésére.

A több részletben történő feltöltés esetén is a teljes bevallási időszakra vonatkozó áfaanalitikát egyetlen XML állományban kell előállítani. Havi bevallási gyakoriság esetén tehát a teljes hónapra vonatkozó adatokat együttesen kell szerepeltetni az állományban, amelynek több részre bontására a tömörítést követően kerülhet sor.

Az XML állomány előállítását követően az adózó által használt szoftvernek az eredeti, tömörítetlen állományról az SHA3-512 algoritmus alkalmazásával digitális lenyomatot kell képeznie. Ezt követően a teljes állományt gzip formátumban kell tömöríteni, majd a tömörített állomány méretétől függően legfeljebb 16 részre, úgynevezett partícióra lehet bontani. Egy partíció mérete legfeljebb 128 MB lehet.

Az áfaanalitikát tartalmazó XML állomány mérete tömörítetlen állapotban legfeljebb 2 GB lehet. Amennyiben az előállított állomány mérete meghaladja ezt az értéket, kérjük, hogy a feltöltés technikai lehetőségeinek egyeztetése érdekében vegye fel a kapcsolatot a NAV munkatársaival az <eafa_m2m@nav.gov.hu> e-mail-címen.

A feltöltést a manageDeclarationUpload művelettel kell kezdeményezni, amelynek során a partitionCount mezőben meg kell adni a feltölteni kívánt partíciók számát, a contentHash mezőben pedig a tömörítetlen XML-állományról korábban képzett digitális lenyomatot.

A NAV a feltöltés kezdeményezésére válaszul egy egyedi feltöltési azonosítót (declarationUploadId) ad vissza, amely alapján a rendszer azonosítani tudja az ugyanahhoz az áfaanalitikához tartozó partíciókat. Az egyes partíciókat a manageDeclarationPartition művelettel, azonos feltöltési azonosítóval és 1-től kezdődő folyamatos sorszámozással kell továbbítani.

**Példa:** Egy nagy forgalmú vállalkozás havi áfaanalitikájából előállított XML-állomány mérete a tömörítést követően 150 MB. Mivel az állomány mérete meghaladja az egy partícióban továbbítható 128 MB-os méretkorlátot, a szoftver a tömörített állományt egy 100 MB-os és egy 50 MB-os részre bontja.

A feltöltés kezdeményezésekor a szoftver a partitionCount mezőben 2-t ad meg, majd a NAV-tól kapott declarationUploadId azonosítóval az első partíciót 1-es, a másodikat 2-es sorszámmal továbbítja.

Amennyiben a feltöltést követően az eÁFA hibát jelez, a hibaüzenettől függően az alábbiakat érdemes ellenőrizni.

- C0005 (FILE_EXTRACTION_FAILED) hiba esetén azt kell megvizsgálni, hogy a két partíciót a sorszámuk szerinti sorrendben összefűzve az eredeti tömörített állomány maradéktalanul helyreállítható és sikeresen kitömöríthető-e.
- C0001 (INVALID_XML_HASH) hiba esetén a kitömörített XML-állományról ismételten el kell készíteni az SHA3-512 algoritmus szerinti digitális lenyomatot, majd az így kapott értéket össze kell hasonlítani a feltöltés kezdeményezésekor a contentHash mezőben megadott értékkel.

---

## 16. Hogyan ellenőrizhető, hogy a gép-gép kapcsolaton keresztül kezdeményezett áfabevallás benyújtása sikeresen megtörtént-e?

Az eÁFA-ban az áfaanalitika feltöltése, a feltöltött adatok feldolgozása és a bevallástervezet jóváhagyása egymást követő, önálló lépések. Az áfaanalitika sikeres feltöltésével és a bevallástervezet előállításával az adóalany még nem teljesíti áfabevallási kötelezettségét, mivel ehhez az elkészült bevallástervezet jóváhagyása is szükséges.

A bevallás sikeres benyújtásáról az adózó a bevallás aktuális státuszának lekérdezésével győződhet meg, amelynek során különös figyelmet kell fordítani a FINISHED és a SUBMITTED státuszok közötti különbségre.

- FINISHED (Feldolgozás kész) státusz esetén a NAV befejezte a feltöltött áfaanalitika feldolgozását, és az elkészült bevallástervezet az adózó rendelkezésére áll, annak jóváhagyása azonban még nem történt meg.
- SUBMITTED (Beadva) státusz esetén a bevallástervezet jóváhagyása és ezzel az áfabevallás benyújtása sikeresen megtörtént.

Az egyes státuszok meghatározását a NAV által közzétett earAPI.xsd sémaállomány tartalmazza.

### Hogyan követhető nyomon a bevallás feldolgozása és benyújtása gép-gép kapcsolaton keresztül?

Az áfaanalitika teljes állományának feltöltését követően az adózó által használt szoftver a manageDeclarationFinalize művelettel kezdeményezi a feltöltött adatok feldolgozását. A NAV a válaszüzenetben egy egyedi feldolgozási azonosítót (declarationProcessingId) ad vissza, amelynek segítségével a továbbiakban nyomon követhető az adott bevallás feldolgozása.

A bevallás aktuális státusza a queryDeclarationProcessingStatus művelettel kérdezhető le, amelynek során a korábban kapott feldolgozási azonosító mellett a declarationSchema mezőben az áfabevallásnak megfelelő VAT_DECLARATION értéket kell megadni.

A feldolgozás befejezését követően az elkészült bevallástervezet adatai a queryDeclarationData művelettel kérdezhetők le. Az adatok és a NAV által küldött visszajelzések áttekintését követően az adózó a manageDeclarationSubmission művelettel, a jóváhagyni kívánt bevallástervezethez tartozó feldolgozási azonosító megadásával nyújthatja be az áfabevallását.

**Példa:** A könyvelő a bevallástervezet ellenőrzését követően a könyvelőprogramon keresztül kezdeményezi az áfabevallás benyújtását, azonban az internetkapcsolat megszakad, mielőtt a program megkapná a NAV válaszüzenetét. A könyvelő számára ezért nem egyértelmű, hogy a benyújtás sikeresen megtörtént-e.

Az ismételt benyújtás kezdeményezése előtt a könyvelő a korábban kapott feldolgozási azonosító segítségével lekérdezi az érintett bevallás aktuális státuszát. Amennyiben a NAV válaszüzenetében a declarationStatus mező értéke SUBMITTED, a bevallás benyújtása a kapcsolat megszakadása ellenére sikeresen megtörtént, így annak ismételt beküldésére nincs szükség.

---

## 17. Hogyan javítható az áfaanalitikában feltárt hiba a bevallás benyújtása előtt, illetve a már benyújtott bevallás esetén?

Az áfaanalitikában feltárt hibák javításának módja elsősorban attól függ, hogy az adózó az eltérést a bevallástervezet jóváhagyását megelőzően vagy a bevallás benyújtását követően észleli. A már benyújtott bevallás esetében azt is meg kell vizsgálni, hogy a feltárt hiba milyen hatással van az eredetileg bevallott adóalapra és az adó összegére.

Ha az adózó a bevallástervezet áttekintésekor vagy a NAV által küldött hibaüzenetek és figyelmeztetések vizsgálata során eltérést észlel, a saját nyilvántartásában elvégzett javításokat követően ismételten elő kell állítania és fel kell töltenie az érintett bevallási időszak teljes áfaanalitikáját tartalmazó XML állományt.

A javítás során tehát az eredetileg hibátlanul szerepeltetett bizonylatok adatait is be kell küldeni, mivel az eÁFA rendszer az újonnan feltöltött áfaanalitika alapján állítja össze a bevallástervezetet. Az adózónak a jóváhagyást megelőzően már az újonnan előállított bevallástervezet adatait és az azokhoz kapcsolódó ellenőrzési eredményeket kell áttekintenie.

A már benyújtott bevallás módosításakor a feltárt hiba jellegétől, valamint attól függően, hogy a javítást az adózó vagy a NAV kezdeményezi, az alábbi eseteket kell megkülönböztetni.

- Önellenőrzésre akkor kerülhet sor, ha az adózó utólag megállapítja, hogy az eredeti bevallásában az adóalapot vagy az adó összegét a jogszabályi előírásoktól eltérően állapította meg, illetve számítási hiba, elírás vagy valamely gazdasági esemény elszámolásának elmaradása miatt a bevallott adatok helytelenek.
- Adózói javításra (helyesbítésre) akkor lehet szükség, ha a NAV által elfogadott és feldolgozott bevallás valamely adata hibás vagy hiányos, azonban annak javítása az adóalap és az adó összegének változását nem eredményezi.
- A NAV felhívására történő javítás esetén az adózónak a NAV értesítésében megjelölt hibákat kell kijavítania, és a javított bevallás benyújtásakor az értesítésben szereplő vonalkódot a barCodeReference mezőben kell feltüntetnie, továbbá a navCorrection mezőt true értékre szükséges állítania.

Az eredeti bevallásban elkövetett hibát meg kell különböztetni azoktól az esetektől, amikor az ügylet adóalapja vagy adóösszege a bevallás benyújtását követően bekövetkezett gazdasági esemény miatt változik meg. Ha például a szállító utólag árengedményt biztosít, és erről módosító számlát állít ki, az eredeti bevallás önellenőrzésének szükségessége az ügylet körülményei és az Áfa tv. utólagos adóalap és adóösszeg változásra vonatkozó rendelkezései alapján ítélhető meg.

Gép-gép kapcsolaton keresztül benyújtott önellenőrzés, adózói javítás (helyesbítés) és NAV felhívására történő javítás esetén az érintett bevallási időszak teljes, javított áfaanalitikáját ismételten be kell küldeni. Az XML állományban a bevallás jellegét meghatározó declarationMethod mezőben önellenőrzés esetén a SELF_CHECK értéket, adózói javítás (helyesbítés) esetén a CORRECTION értéket, NAV felhívásra történő javítás esetén pedig attól függően, hogy a javítás alapbevallásra, önellenőrzésre vagy helyesbítésre vonatkozik, BASE, SELF_CHECK vagy CORRECTION értéket kell megadni. A modificationReference csomópont mindhárom esetben töltendő, attól függően, hogy az önellenőrzés, a helyesbítés vagy a NAV felhívásra történő javítás melyik korábban benyújtott előzmény bevallásra vonatkozik. A barCodeReference csak NAV felhívásra történő javítás esetén töltendő, ilyenkor a navCorrection értéke is true, minden más esetben az alapbeállítást (navCorrection=false) szükséges alkalmazni.

Az önellenőrzéshez kapcsolódó eredeti és módosított bevallási adatok összehasonlíthatósága érdekében az originalDeclarationSummary csomópontban az önellenőrzéssel érintett előzmény bevallás korábbi összesített adatait, a declarationSummary csomópontban pedig az aktuális javított áfaanalitika alapján meghatározott összesített adatokat kell szerepeltetni.

**Példa:** Egy vállalkozás könyvelője a havi áfabevallás benyújtását követően észleli, hogy egy tárgyhavi értékesítésről kiállított számla kimaradt az áfaanalitikából. A számla utólagos rögzítésével a vállalkozás adott időszakra vonatkozó befizetendő áfája az eredetileg bevallott 100 ezer forintról 120 ezer forintra emelkedik.

A könyvelő a hiányzó számla adataival kiegészíti az érintett hónap áfaanalitikáját, majd a teljes időszakra vonatkozó javított adatokkal előállítja az önellenőrzés benyújtásához szükséges XML állományt.

Az eredeti bevallás összesített adatait tartalmazó originalDeclarationSummary csomóponton belül a sumPayableTax mezőben 100-at, míg a javított bevallás adatait tartalmazó declarationSummary csomópont ugyanezen mezőjében 120-at tüntet fel. A két összeg különbözeteként a vállalkozásnak az önellenőrzés eredményeként további 20 ezer forint áfafizetési kötelezettsége keletkezik.
