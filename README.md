# GIT SEGÉDLET

**Szerző:** Luczi Alex
**Dátum:** 2026-02-04

---

## Tartalomjegyzék
1. [A GIT-ről](#a-git-ről)
2. [Általános parancsok](#általános-parancsok)
3. [Branch-ek használata](#branch-ek-használata)
4. [Merge conflictok kezelése](#merge-conflictok-kezelése)

---

## A GIT-ről

A Git egy elosztott verziókezelő rendszer, amelyet forráskód és egyéb fájlok változásainak nyomon követésére fejlesztettek ki. Segítségével a fejlesztők vissza tudják követni a módosításokat, együtt tudnak dolgozni ugyanazon a projekten, és biztonságosan kezelhetik a különböző fejlesztési irányokat (branch-eket).

### Mikor érdemes használni a Git-et?
- Ha többen dolgoztok egy projekten, és fontos a változások követése, visszaállíthatósága.
- Ha szeretnéd a fejlesztési folyamatot átláthatóbbá, biztonságosabbá és visszakereshetővé tenni.
- Ha szükség van különböző fejlesztési irányok (feature, bugfix, release) elkülönítésére.
- Ha szeretnéd a projektedet könnyen megosztani, archiválni vagy nyilvánosan publikálni.

### Távoli Git repository kezelők

- **Git (önálló szerver):**
  - *Előny:* Teljes kontroll, testreszabhatóság, privát szervereken is futtatható.
  - *Hátrány:* Szükséges saját szerver üzemeltetése, karbantartása, kevesebb extra szolgáltatás.
- **GitHub:**
  - *Előny:* Könnyű használat, fejlett együttműködési eszközök (pull request, issue, actions), nagy közösség, ingyenes publikus tárhely.
  - *Hátrány:* Privát projektekhez korlátozott ingyenes lehetőségek, adatok külső szerveren tárolódnak.
- **GitLab:**
  - *Előny:* Hasonló a GitHub-hoz, de saját szerveren is telepíthető (self-hosted), fejlett CI/CD támogatás.
  - *Hátrány:* Felhős verzióban néhány funkció fizetős, self-hosted esetén üzemeltetési igény.
- **Bitbucket:**
  - *Előny:* Ingyenes privát repository-k, Jira integráció, csapatmunkára optimalizált.
  - *Hátrány:* Kisebb közösség, néhány fejlett funkció csak fizetős csomagban.

A megfelelő távoli repository kezelő kiválasztása a projekt igényeitől, a csapat méretétől és a szükséges funkcióktól függ. Nyílt forráskódú, publikus projektekhez gyakran a GitHub az elsődleges választás, míg céges, privát vagy saját infrastruktúrán futó projektekhez a GitLab vagy önálló Git szerver lehet ideális.

---

## Általános parancsok

| Parancs | Leírás |
|---------|--------|
| **Repository inicializálás és távoli beállítás** | |
| git init | Új Git repository inicializálása a jelenlegi könyvtárban. |
| ssh felhasznalo@szerver-cime "git init --bare /utvonal/a/repohoz.git" | Távoli szerveren üres (bare) repository létrehozása SSH-n keresztül, központi tároló céljából. |
| gh repo create <repo-neve> --public | Új publikus repository létrehozása GitHub-on a GitHub CLI segítségével. |
| gh repo create <repo-neve> --private | Új privát repository létrehozása GitHub-on a GitHub CLI segítségével. |
| glab repo create <repo-neve> --public | Új publikus repository létrehozása GitLab-on a GitLab CLI segítségével. |
| glab repo create <repo-neve> --private | Új privát repository létrehozása GitLab-on a GitLab CLI segítségével. |
| git remote add origin <távoli-tárhely-URL-je> | Távoli repository hozzáadása origin néven a projekt összekapcsolásához. |
| git clone <repo-url> | Meglévő repository klónozása a megadott URL-ről. |
| git fetch | Legfrissebb változások letöltése a távoli repository-ból, de nem olvasztja be őket automatikusan. |
| **Állapot és ellenőrzés** | |
| git status | A jelenlegi munkakönyvtár állapotának megtekintése (módosított, hozzáadott, törölt fájlok) vagy konfliktusban lévő fájlok megtekintése. |
| git log | A commit előzmények megtekintése időrendben. |
| git diff | A módosítások megtekintése commit előtt vagy konfliktusok részletes megtekintése. |
| **Staging és commit** | |
| git add <állomány neve> | Megadott fájl hozzáadása a staging területhez (következő commitba kerül) vagy konfliktus feloldása után. |
| git add . | Az összes módosított és új fájl hozzáadása a staging területhez. |
| git commit -m "<commit üzenet>" | A staging területen lévő változások véglegesítése egy commitban, rövid leíró üzenettel. |
| git commit | Konfliktusok feloldása után a merge véglegesítése commit-tal. |
| git reset --hard <commit hash> | A repository visszaállítása egy korábbi commit állapotára (minden módosítás elveszik). |
| git rm <állomány neve> | Fájl törlése a repository-ból és a munkakönyvtárból. |
| git tag <tag-név> | Címke (tag) létrehozása egy adott commit-hoz (pl. verzió kiadás). |
| git restore --staged <állomány neve> | Fájl eltávolítása a staging területről, ha újra szeretnéd feloldani a konfliktust. |
| **Branch kezelés és összeolvasztás** | |
| git branch <branch neve> | Új ág (branch) létrehozása a megadott névvel. |
| git branch | Az összes helyi ág (branch) listázása. |
| git branch -vv | Ágak listázása részletes információkkal, köztük a távoli állapottal. |
| git branch --set-upstream-to=origin/<távoli-branch-neve> | Helyi ág összekapcsolása a távoli ággal (upstream beállítása). |
| git checkout -b <új-branch-neve> | Új ág létrehozása és azonnali átváltás rá. |
| git checkout <létező branch neve> | Átváltás a megadott létező ágra. |
| git merge <branch neve> | Egy másik branch változásainak beolvasztása az aktuális branch-be. |
| git rebase <branch neve> | Egy branch commitjainak áthelyezése egy másik branch-re (haladó művelet). |
| git push -u origin <branch neve> | Helyi ág feltöltése a távoli repository-ba és upstream beállítása. |
| git push | Minden helyi commit feltöltése a távoli repository-ba. |
| git pull | Legfrissebb változások letöltése és beolvasztása a távoli repository-ból. |
| **Stash** | |
| git stash | Módosítások ideiglenes elmentése a munkakönyvtárból anélkül, hogy commitot készítenél. |
| git stash pop | Az utolsó elmentett stash visszaállítása a munkakönyvtárba. |
| **Merge conflict megoldás** | |
| git mergetool | Külső eszköz használata a merge conflictok feloldásához. |
| git checkout --ours <állomány neve> | A konfliktusban lévő fájl saját (current branch) verziójának megtartása. |
| git checkout --theirs <állomány neve> | A konfliktusban lévő fájl beolvasztott (incoming branch) verziójának megtartása. |

---

## Branch-ek használata

A branch-ek (ágak) használata lehetővé teszi, hogy a fejlesztés különböző irányait egymástól függetlenül végezzük, anélkül hogy a fő (main/master) ágat veszélyeztetnénk. Ez különösen hasznos új funkciók fejlesztése, hibajavítás vagy kísérletezés esetén.

### A master (main) branch (ág) szerepe
A master (vagy újabb nevén main) ág a projekt fő ága, amely mindig a legstabilabb, kiadásra kész kódot tartalmazza. Ide kizárólag tesztelt, jóváhagyott változások kerüljenek. A master ágat célszerű védeni, hogy csak ellenőrzött merge-ök (pl. pull requestek) kerülhessenek bele.

### A dev branch (ág) szerepe
A dev (develop) ág a fejlesztés fő ága, ahol az aktív fejlesztés zajlik. Ide olvadnak be az egyes feature, bugfix vagy hotfix ágak. A dev ágon lehetőség van a különböző fejlesztések integrálására és tesztelésére, mielőtt azok a master ágba kerülnének. A dev ágat rendszeresen szinkronizálni kell a master ággal, hogy naprakész maradjon.

### Mikor érdemes branch-et használni?
- Új funkció fejlesztésekor (feature)
- Hibajavításkor (bugfix/hotfix)
- Kísérleti fejlesztéshez (experiment)
- Dokumentáció vagy kisebb módosítások elkülönítéséhez

### Branch elnevezési konvenciók
- **feature/<leíró-név>** – Új funkció fejlesztése (pl. feature/felhasznalo-bejelentkezes)
- **bugfix/<leíró-név>** – Hibajavítás (pl. bugfix/login-hiba)
- **hotfix/<leíró-név>** – Sürgős javítás (pl. hotfix/gyors-javitas)
- **experiment/<leíró-név>** – Kísérleti fejlesztés (pl. experiment/uj-algoritmus)
- **doc/<leíró-név>** – Dokumentációs módosítás (pl. doc/readme-frissites)

Az elnevezés legyen rövid, de beszédes, kötőjellel elválasztva a szavakat. Kerüld az ékezetes karaktereket és a szóközöket.

### Általános javaslatok
- Mindig a fő ágról (main/master) vagy a dev ágról hozz létre új branch-et.
- Egy branch egy feladathoz/funkcióhoz tartozzon.
- Ha elkészültél, olvaszd vissza (merge) a dev ágba, majd a dev ágat a master ágba.
- Rendszeresen szinkronizáld a branch-edet a távoli repository-val (push/pull).
- Használj pull requestet (merge requestet) a változások átnézéséhez és beolvasztásához.

A branch-ek helyes használata átláthatóbbá és biztonságosabbá teszi a fejlesztést, különösen csapatmunkában.

---

## Merge conflictok kezelése

A merge conflict (összefésülési ütközés) akkor fordul elő, amikor két vagy több fejlesztő ugyanazt a fájlt, azon belül ugyanazt a sort módosítja különböző branch-eken, majd ezeket a változásokat össze szeretnék olvasztani (merge vagy rebase során). Ilyenkor a Git nem tudja automatikusan eldönteni, melyik változatot tartsa meg, ezért a felhasználónak kell feloldania az ütközést.

### Miért jönnek létre merge conflictok?
- Többen dolgoznak ugyanazon a fájlon, és ugyanazt a sort vagy közeli sorokat módosítják.
- Egy fájlt az egyik branch-ben törölnek, a másikban módosítanak.
- Ugyanazt a fájlt vagy sort különböző branch-eken más-más módon szerkesztik.

### Hogyan lehet kezelni a merge conflictokat?
1. A Git jelzi, ha merge conflict keletkezett (pl. merge vagy rebase során).
2. A konfliktusban lévő fájlokban speciális jelölések (<<<<<<<, =======, >>>>>>>) jelennek meg, amelyek mutatják a különböző változatokat.
3. A fejlesztőnek manuálisan kell kiválasztania vagy összeolvasztania a megfelelő kódrészeket.
4. A konfliktus feloldása után a fájlt hozzá kell adni a staging területhez (`git add <állomány neve>`), majd véglegesíteni a merge-t (`git commit`).
5. Használhatóak segédeszközök is, pl. `git mergetool`.

### Hogyan lehet elkerülni a merge conflictokat?
- Gyakran húzd le (pull) a legfrissebb változásokat a távoli repository-ból, mielőtt dolgozni kezdesz.
- Kisebb, jól körülhatárolt változtatásokat végezz, és gyakran commitolj.
- Kommunikálj a csapattal, hogy ki min dolgozik, így elkerülhető a párhuzamos módosítás ugyanazon a részen.
- Használj feature branch-eket, és lehetőség szerint minél előbb olvaszd vissza a kész fejlesztéseket.
- Kerüld a nagy, sok fájlt érintő, egyszerre végzett refaktorálásokat.

A merge conflictok a csapatmunka természetes velejárói, de tudatos munkaszervezéssel és megfelelő eszközhasználattal minimalizálhatók és gyorsan kezelhetők.

