# Teendők – Eisenhower-mátrix (laptop + iPhone)

Egyetlen reszponzív webapp. Laptopon 2×2-es rácsot mutat, telefonon a 4 doboz egymás alatt van (Azonnal → Tervezd meg → Delegáld → Hanyagold). Az adat egy privát GitHub repóban, egy `tasks.json` fájlban van.

## Fájlok
| Fájl | Mire való |
|---|---|
| `index.html` | Az egész app (HTML + CSS + JS egy fájlban) |
| `manifest.json`, `sw.js` | Telepíthető app (kezdőképernyő), offline indulás |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | Ikonok |

## Beállítás (egyszer, kb. 10 perc)

1. **Adat-repó:** GitHubon hozz létre egy új **privát** repót, pl. `todo-data`. Üresen is hagyhatod, az app első mentéskor létrehozza a `tasks.json`-t.
   (Ha üres repóban hibát ad, tegyél bele egy README-t, hogy legyen `main` branch.)
2. **App-repó:** hozz létre egy másik repót, pl. `todo-app`, és töltsd fel bele ezt a 6 fájlt.
   Settings → Pages → Source: *Deploy from a branch*, `main` / `root`. Pár perc múlva itt lesz elérhető: `https://<felhasználó>.github.io/todo-app/`.
   Ingyenes csomagban a Pages-hez publikus repó kell. Ez nem gond, mert ebben a repóban csak a kód van, adat nincs.
3. **Token:** GitHub → Settings → Developer settings → *Fine-grained personal access tokens* → Generate new token.
   - Repository access: *Only select repositories* → `todo-data`
   - Permissions → Repository → **Contents: Read and write**
   - Lejárat: amilyet szeretnél (pl. 1 év). Lejárat után újat kell megadni.
4. **Laptopon:** nyisd meg az oldalt → ⚙ → add meg a felhasználót, a `todo-data` repót és a tokent → *Mentés és teszt*.
5. **iPhone-on (QR-kóddal):** a laptopon ⚙ → *📱 QR* → olvasd be az iPhone kamerájával. A Safariban megnyílik a már beállított app. Ott: Megosztás → *Főképernyőhöz adás*. Ezután **mindig az ikonról indítsd**, mert a főképernyő ikonja külön, tartós tárhelyet kap. Privát módban a Safari mindent elfelejt.
   A QR-kód és a főképernyő ikonja is tartalmazza a tokent. Ne mutasd meg másnak. Ha a telefon elveszik, töröld a tokent a GitHubon.

## Használat
- **Új feladat:** a doboz `+` gombja (vagy telefonon a jobb alsó `+`).
- **Laptopon a 🎤 gomb Chrome-ban és Edge-ben működik, Firefoxban nem (ott nem tud magyarul).**
- **Diktálás iPhone-on:** koppints a szövegmezőbe, majd a billentyűzet 🎤 gombjára, és diktálj magyarul.
  Ha nem látod: Beállítások → Általános → Billentyűzet → *Diktálás* bekapcsolva, és legyen magyar billentyűzet.
  Chrome-ban (laptop) a mezőben lévő 🎤 gomb is működik.
- **Kategóriák:** Kiscsalád, Távolabbi család, Párkapcsolat, Saját magam, Barátok, Munka. Fent szűrhetsz rájuk, többet is kiválaszthatsz egyszerre.
- **Prioritás az „Azonnal tedd meg” dobozban:** a kártya jobb oldalán lévő kis körre koppintva a feladat kiemelt lesz. A kártya ekkor a kategória színével teli lesz, és a doboz tetejére kerül. Ebben a dobozban nincs határidő, ide az aznapi feladatok kerülnek.
- **Automatikus átkerülés:** a „Tervezd meg” doboz feladata a határidő napján (vagy ha a határidő már elmúlt) magától átkerül az „Azonnal tedd meg” dobozba, „⏰ tervezettből” jelöléssel.
- **Naptár:** a piros doboz alján a mai, a sárga doboz alján a következő 7 nap időpontjai jelennek meg (a forrás a `calendar_sync`). A céges események mindig Munka színűek. A Google-események alapszínét a ⚙-ben állíthatod be. Egy Google-eseményre koppintva saját színt adhatsz neki, és az app a cím alapján megjegyzi, így az ismétlődő alkalmakra is érvényes.
- **Áthelyezés:** laptopon húzd át a kártyát egy másik dobozba. Telefonon koppints a kártyára, és válaszd ki a *Hova kerüljön?* résznél.
- **Kész:** pipáld ki. A *✓ Kész is* gomb a kész feladatokat is megmutatja.
- Telefonon a doboz fejlécére koppintva a doboz összecsukható.

## Szinkronizálás
- Minden változás azonnal elmentődik az eszközön, majd kb. 1 másodperc múlva a GitHubra is.
- Az app induláskor, előtérbe hozáskor és percenként frissít.
- Ha két eszköz közel egyszerre ment, az app feladatonként összefésüli a változásokat: mindig a frissebb módosítás nyer. A törlés is átmegy a másik eszközre.
- Offline is lehet szerkeszteni, a változások a következő kapcsolatkor mennek fel.
- GitHub 5xx hibánál az app vár, és újrapróbálkozik (ahogy az EM Runner bridge-nél tervezted).
- A fejlécben lévő pötty jelzi az állapotot: zöld = szinkronban, sárga = mentés folyamatban, szürke = offline vagy csak helyi, piros = hiba (vidd fölé az egeret a részletekért).

## Fejlesztés úgy, hogy az adat ne vesszen el
Az app és az adat külön repóban van. Új app-verzió feltöltése (`todo-app` repó) a `tasks.json`-hoz nem nyúl. Ezen felül:

- **Előzmények:** minden mentés egy commit az adat-repóban, így bármelyik korábbi állapot visszaállítható a GitHub History nézetből.
- **Napi mentés:** az app naponta egyszer másolatot készít ide: `backups/tasks-ÉÉÉÉ-HH-NN.json`.
- **Adatformátum-verzió:** a fájlban van egy `"version"` mező (most 2). Ha egy új funkcióhoz meg kell változtatni az adat szerkezetét, a fejlesztés menete:
  1. az `index.html`-ben a `SCHEMA` értékét eggyel megnöveled;
  2. a `MIGRATIONS` listába beírod az átalakító lépést (pl. `2: list => ...`);
  3. a régi lépéseket soha nem törlöd, így bármilyen régi adat betölthető.
  Az app betöltéskor magától átalakítja a régi adatot, és már új formátumban menti vissza.
- **Régi app nem ronthatja el az új adatot:** ha egy eszközön még a régi verzió fut, és újabb formátumú adatot talál, nem ír bele, hanem kéri az oldal újratöltését. A mentésben az ismeretlen mezők is megmaradnak, így egy régebbi verzió sem törli az újabb funkciók adatait.
- **Új funkció kipróbálása éles adat nélkül:** a ⚙ alatt a *Fájl* mezőbe írj `tasks-test.json`-t. Az app ekkor egy külön tesztfájlt használ. Ha végeztél, írd vissza `tasks.json`-ra.
- **Frissítés az eszközökön:** feltöltés után elég újratölteni az oldalt, mert a service worker mindig a hálózatról kéri a legújabb verziót. Ha az iPhone mégis a régit mutatja, zárd be az appot és nyisd meg újra. Minden kiadáskor növeld az `APP_VERSION` értékét az `index.html`-ben és a `CACHE` nevét az `sw.js`-ben. Az aktuális verzió a ⚙ alatt látszik.

## Védelem
- Az adat privát repóban van, és csak a tokennel érhető el.
- A token az adott eszköz böngészőjében tárolódik (localStorage). Aki hozzáfér a feloldott eszközödhöz, látja a feladatokat. Erre a célra ez elég.
- A token csak az adat-repóhoz fér hozzá, más repóidhoz nem.
