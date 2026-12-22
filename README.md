# StaffDuty

Staff Duty plugin **Paper 26.1.2** szerverekhez – LuckPerms **user** alapú jogosultságkezeléssel, SQLite mentéssel, magyar GUI-val és üzenetekkel.

## Letöltés – kész `StaffDuty.jar`

A jar-t a **GitHub Actions** fordítja le (Java 25, Maven):

1. Töltsd fel a projektet egy GitHub repóba (`main` ág).
2. **Actions → Build StaffDuty → futás → Artifacts → `StaffDuty`** – ebből töltheted le a lefordított `StaffDuty.jar`-t.
3. `v1.0.0` formájú tag-gel (`git tag v1.0.0 && git push --tags`) a jar a **Releases** oldalra is felkerül.

A workflow automatikusan megkeresi a PaperMC repóban a legfrissebb `26.1.2` paper-api buildet, lefuttatja a teszteket, majd (best-effort) elindít egy valódi Paper 26.1.2 + LuckPerms szervert, és ellenőrzi, hogy a plugin hibátlanul betölt.

Helyi fordítás: `mvn clean package -Dpaper.version=<paper-api verzió>` (Java 25 + Maven kell) → `target/StaffDuty.jar`.

## Telepítés

1. Tedd a `StaffDuty.jar`-t a szerver `plugins` mappájába (a **LuckPerms** is legyen telepítve).
2. Indítsd el a szervert – az első indításkor letölti az SQLite JDBC drivert (a Paper `libraries` mechanizmusa; internet kell az első induláskor).
3. Szerkeszd a `plugins/StaffDuty/config.yml`-t (Duty csomagok), majd `/duty reload`.
4. Adj a staff tagoknak **állandó** LuckPerms user jogot:
   ```
   /lp user <név> permission set staffduty.use true
   /lp user <név> permission set staffduty.role.admin true     (vagy owner / moderator)
   ```
   > **Fontos:** a staff jogokat ne rangban/csoportban tartsd állandóan, hanem csak a Duty csomagban – különben Duty OFF alatt is megmaradnának. Állandóan csak `staffduty.use` + a szerepkör-jelölő kell.

## Parancsok

| Parancs | Leírás |
|---|---|
| `/duty password set <jelszó>` | Első jelszó beállítása |
| `/duty <jelszó>` | Duty bekapcsolása |
| `/duty` | Duty kikapcsolása |
| `/duty password change <régi> <új>` | Jelszó módosítása |
| `/duty password reset <játékos>` | Elfelejtett jelszó törlése (`staffduty.password.reset`) |
| `/duty force <játékos>` | Duty ki/be kapcsolása másnak (offline játékosnál a jogok visszaállnak, az inventory belépéskor tér vissza) |
| `/duty reload` | Konfiguráció újratöltése |
| `/report <játékos> <indok>` | Report a staffnak |

> A parancsban megadott jelszó a szerver naplójában is megjelenhet (Paper naplózza a parancsokat). Használj erre a célra egyedi jelszót, amit máshol nem használsz.

## Működés

**Duty ON**
1. A `luckperms.packages` / `luckperms.players` alapján kiszámolja a játékos Duty csomagját (egyedi bejegyzés → szerepkör-jelölő permission alapján owner/admin/moderator).
2. LuckPerms API-n (`UserManager.modifyUser`) – a játékos **saját user node-jairól pillanatkép** készül, majd csak a hiányzó Duty node-ok adódnak hozzá. Rang, csoporttagság sosem módosul; `group.*`, `prefix.*`, `meta.*` node-ok nem adhatók hozzá.
3. Inventory, armor, offhand, Ender Chest, XP/szint, játékmód, repülés **SQLite-ba mentődik** és visszaolvasással ellenőrződik, és csak utána ürül ki az inventory.
4. Staff hotbar kapja meg (menü, véletlen játékos, láthatatlanság, reportok, szolgálat vége).

**Duty OFF**
1. A mentett adat beolvasása és ellenőrzése, majd az inventory, armor, offhand, Ender Chest, XP, játékmód teljes visszaállítása.
2. Kizárólag a Duty alatt hozzáadott node-ok törlődnek; a korábbi user permissionök érintetlenek. Ha egy eredeti node közben eltűnt, visszakerül (`restore-missing-original-nodes`).

**Biztonság / hibatűrés:** összeomlás, leállás, kilépés (quit) esetén a duty lezárul; megszakadt munkamenet a következő belépéskor automatikusan helyreáll (inventory + jogosultságok). A jelszó PBKDF2-HMAC-SHA256-tal hash-elt, hibás próbálkozásra zárolás van.

## Staff menü

Lila-fekete menü: **Véletlen player**, **Játékosinformációk**, **Leltár** (csak megtekintés), **Követés**, **Láthatatlanság**, **Reportok**, **Büntetés** (konfigurálható parancsok, kétkattintásos megerősítés), **Szolgálat vége**. A menü funkcióit a `staffduty.gui.*` jogok szabályozzák – ezeket a Duty csomag adja.

## Ismert korlátok

- A Duty csomagot jogosultság-node-okkal kell megadni; a plugin nem ír LuckPerms csoportot.
- A GUI a leírás alapján készült (a csatolt képek nem érkeztek meg); a színek/elrendezés a `StaffGui` osztályban és a `Ui` osztály színkonstansaiban módosíthatók.
