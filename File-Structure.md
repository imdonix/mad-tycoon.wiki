# Forráskód
A játék forráskódját a `src` mappa tartalmazza. A `hu.elte.madtycoon` csomag `Main` osztálya tartalmazza a játékot índító forráskódot.
# Játék fájlok
A játékhoz tartozó grafikákat és egyéb fájlokat a `res` mappa tartalmazza.
## Grafikák
- A játékban található grafikák a `game` mappából történnek beolvasásra automatikussan. Ezért ha hibás fájl kerül bele az a kivételt fog dobni. Ezt az `AnimationResource` osztály kezeli.
- A mappa struktúrája `game/{objektum}/{állapot}/{0-*}.png`
- Az ebből kinyert frame sorozat a `AnimationResource.get(path)` metódussal érhető el ahol a `path` a `{objektum}_{állapot}` jelenti.