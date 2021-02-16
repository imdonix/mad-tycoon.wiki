# Vidámpark szimulátor
Készítsünk egy valós idejű vidámpark szimulátort (az időt felgyorsíthatjuk menet közben)\
A játékos egy jól körülhatárolt területet kap, amelyen építkezhet, és elkészítheti a saját vidámparkját.
A parkban elhelyezhet különféle játékokat, vendéglátó helyeket, illetve végezhet parkosítást, és
építhet utakat is. A park építésére a játékos kap egy kezdő tőkét. Amennyiben a játékos úgy érzi, hogy
készen van az építkezéssel, a parkot megnyithatja a nyilvánosság előtt. Ekkor a parkba vendégek
érkeznek, akik igénybe vehetik a szolgáltatásokat. A parkba való belépéskor a vendégeknek belépőt
kell fizetniük. Mind a játékok használatáért, mind pedig a szolgáltatásokért fizetendő pénz összegét a
játékos határozza meg (tehát bizonyos játékok akár benne lehetnek a belépőjegy árában is).
## Játékok
A játékok építése pénzbe és időbe kerül. Játékot csak szabad területre lehet építenünk. A játékok
üzemeltetése pénzbe kerül, melyet használatonként vonunk le a játékos pénzéből. A játékokat, ha
elromlanak, meg kell javítani, melynek szintén van költsége, és a javítást karbantartónak kell végeznie.
A karbantartás ideje alatt a játék nem fogad vendégeket. A játékoknak van kapacitása, hogy egyszerre
hány vendég tudja azokat igénybe venni, illetve egy kör mennyi ideig tart. Azok, akik a játékra nem
férnek fel, a játéknál várakoznak. Egy játéknak értelemszerűen a következő státuszai lehetnek: üzemel,
várakozik, karbantartás alatt van, épül.
## Növények
A parkban ültethetünk fákat, bokrokat, illetve füvesíthetünk is. Ezek pénzbe kerülnek, de javítják a
vendégek hangulatát.
Vendéglátóhelyek
A vendégek bizonyos időközönként megéheznek vagy megszomjaznak, ezért szükséges, hogy legyenek
számukra büfék, édesség árusok, jégkása eladók, üdítő árusok stb. Az üzemeltetésükhöz vendéglátósra
van szükség. Az árult termékekért pénzt kérnek az ott fogyasztóktól. Bizonyos vendéglátóhelyek több
vendéglátós alkalmazásával meg tudják többszörözni a kiszolgálási sebességüket.
## Utak
A parkban utakat kell építenünk. A vendégek csak azokat a helyeket tudják elérni, amelyekhez vezet út
a park bejáratától. Az utak építése pénzbe kerül. (Például szegmensenként bizonyos összegbe.)
## Vendég
A vendégek bizonyos időközönként szeretnének `játszani` vagy `enni`, `inni`. Ha az általuk meglátogatott
helynél lassan kerülnek sorra, akkor a `hangulatuk` csökken. Ha ez nullára esik, akkor elhagyják a parkot.\
A vendégek csak az utakon tudnak közlekedni.\
A vendégek hangulatát javítja, ha igénybe vettek egy szolgáltatást. A vendégeknél a hajlandóság egy
szolgáltatás igénybevételére függ attól, hogy az mennyibe kerül. A vendégeknél virtuálisan végtelen
mennyiségű pénzt tételezhetünk fel. A vendégek az étel és ital elfogyasztása után a csomagoló
anyagokat hajlamosak eldobni séta közben. Ha találnak a környezetükben szemetest, akkor oda,
egyébként az úton. \
A szemetes vidámpark látszata minden látogató hangulatát rontja.
## Személyzet
A személyzet dolga, hogy a vidámparkot üzemeltesse. Alkalmazásuk pénzbe kerül, és bizonyos
dolgokat csak az ő segítségükkel tudunk megoldani.
- Játék üzemeltető
   - Minden játékhoz kell egy-egy játék üzemeltető.
- Vendéglátós
   - Minden vendéglátó helyhez kell egy-egy vendéglátós.
- Takarító
    - A park útjainak takarítását a takarító személyzet végzi. Többet is alkalmazhatunk, és őket
át is helyezhetjük a játék futása közben, amennyiben máshol van rájuk szükség.
- Karbantartó
   - A meghibásodott játékokat a karbantartó tudja megjavítani. A javításnak költsége és ideje
van.

## A programozó csapatok számára adódó feladatok:
- A **játék nézetének elkészítése**, az építés lehetőségének megoldása
- A **modell elkészítése**, mely tartalmazza:
   - játékokat 
   - vendéglátóhelyeket
   - növényeket
   - utakat
   - személyzetet
- **Útkeresés implementálása** – itt a valódi csomópontok a szolgáltatások helyei, valamint az
elágazások, és a park bejárata lesznek.
- A **játék logikájának elkészítése**. 
   - A vendégek véletlenszerűen választanak célt maguknak
   - a takarító egy adott területen takarít
   - a karbantartó a legkorábban meghibásodott, de még nem javított játékhoz megy. 
   - A vendéglátós és a játék üzemeltetőket csak el kell helyeznünk a nekik szánt munkahelyen, hogy azt működtessék.
- A **játékot valósidejűként** kell elkészíteni, de a valósághoz képest természetesen az idő jóval
gyorsabban fog telni.
- Prototípus fázisban a játék egyes elemei helyettesíthetők különböző színű helyőrző képekkel, vagy
akár rajzolhatók különböző geometriai alakzatok is. A kész termékben ezeket minimálisan
szimbolikus képekre kell cserélni. A játékok és karakterek mozgásfázisainak elkészítése nem cél,
ugyanakkor a játékoknál legyen látható a státuszuk (üzemel, várakozik, karbantartás alatt, épül), a
karaktereket pedig mozgassuk folyamatosan végig az útjuk mentén.