# Battle.net telepítése CachyOS Linuxra Steam és Proton segítségével

> **Tesztelve:** CachyOS (Arch alapú) · KDE Plasma 6.5 / 6.6 · Wayland · Steam (natív pacman csomag)
>
> **Utoljára frissítve:** 2026. november
>
> **Működőnek igazolt játékok:** World of Warcraft, Diablo IV, Diablo II: Resurrected, StarCraft Remastered, Hearthstone, Overwatch 2, Call of Duty
>
> **AI nyilatkozat:** A technikai tények ellenőrzéséhez és az ismétlődő feladatok automatizálásához Claude-ot használtunk.

## Miért ezt a módszert válasszuk?

A Battle.net futtatása Steamen és Protonon keresztül a legegyszerűbb és legtisztább megoldás CachyOS-en. Ezzel elkerülhetők a Lutris néha törékeny telepítőszkriptjei, automatikus Proton-frissítéseket kapsz, és minden közvetlenül integrálódik a Steam-könyvtáradba, teljes kontroller- és Steam Overlay-támogatással.

A CachyOS ráadásul tartalmazza a `proton-cachyos-slr` csomagot, amely egy extra optimalizációkkal ellátott, foltozott Proton-verzió, és remekül működik erre a célra.

## Előfeltételek

Győződj meg róla, hogy a CachyOS gamer csomagjai telepítve vannak a rendszereden. Ha még nem tetted meg:

```bash
# Steam és a gaming meta-csomag telepítése (tartalmazza a proton-cachyos-slr, Wine és egyéb gaming könyvtárakat)
sudo pacman -S steam cachyos-gaming-meta

# Vagy ha csak a Steam + Proton kell:
sudo pacman -S steam proton-cachyos-slr
```

Ellenőrizd, hogy a Vulkan megfelelően működik-e (ez elengedhetetlen a Proton/DXVK használatához):

```bash
vulkaninfo --summary
```

A kimenetben látnod kell a videokártyádat (pl. `AMD Radeon RX 9070 XT` RADV-n keresztül).

> **Megjegyzés:** A CachyOS elhagyta a `steam-native-runtime` csomagot. Ha még mindig telepítve van, távolítsd el:
> ```bash
> sudo pacman -Rsn steam-native-runtime
> ```

## Telepítés lépésről lépésre

### 1. lépés: A Battle.net telepítő letöltése

Nyiss meg egy böngészőt, és töltsd le a telepítőt a Blizzard hivatalos oldaláról:

**https://download.battle.net/en-gb/?product=bnetdesk**

Mentsd el a fájlt. A neve `Battle.net-Setup.exe` lesz, és alapértelmezés szerint a `~/Downloads/` (Letöltések) mappába kerül.

### 2. lépés: A telepítő hozzáadása a Steamhez nem-Steames játékként

1. Nyisd meg a **Steamet**.
2. A bal alsó sarokban kattints a **"Játék hozzáadása"** → **"Nem-Steames játék hozzáadása..."** gombra.
3. A megjelenő ablakban kattints a **"Tallózás..."** gombra.
4. **Fontos:** A fájlválasztó ablakban (jobb alsó legördülő menü) váltsd át a szűrőt "Alkalmazások"-ról **"Minden fájl"**-ra, hogy az `.exe` fájlok is láthatók legyenek.
5. Navigálj a `~/Downloads/` mappába, és válaszd ki a **`Battle.net-Setup.exe`** fájlt.
6. Kattints a **"Megnyitás"**, majd a **"Kiválasztott programok hozzáadása"** gombra.

A telepítő ekkor megjelenik a Steam-könyvtáradban `Battle.net-Setup.exe` néven.

### 3. lépés: Proton kompatibilitás engedélyezése a telepítőhöz

1. A Steam-könyvtáradban keresd meg a `Battle.net-Setup.exe` bejegyzést.
2. **Jobb klikk** → **Tulajdonságok...**.
3. Menj a bal oldali **Kompatibilitás** fülre.
4. Pipáld be a **"Egy adott Steam Play kompatibilitási eszköz használatának kényszerítése"** opciót.
5. Válassz egyet a következők közül (ajánlási sorrendben):
   - **`proton-cachyos-<verzió> (steam linux runtime)`**: A CachyOS saját, optimalizált verziója (`cachyos-gaming-meta` csomaggal érkezik)
   - **`Proton Experimental`**: A Valve legfrissebb, kísérleti kiadása
   - **`Proton 9.0-4`** vagy újabb: A Valve stabil kiadása
   - **`GE-Proton`** (legfrissebb): Közösségi kiadás extra javításokkal (szükség esetén a [ProtonUp-Qt](https://github.com/DavidoTek/ProtonUp-Qt) segítségével telepíthető)
6. Zárd be a Tulajdonságok ablakot.

### 4. lépés: A telepítő futtatása

1. Kattints a **Játék** (Play) gombra a `Battle.net-Setup.exe`-nél a Steamben.
2. Megjelenik a Battle.net telepítőablaka. Kövesd a lépéseket pontosan úgy, mint Windows alatt.
3. **Válaszd ki a telepítés nyelvét, és lépj tovább.**
4. Amikor a telepítési helyet kérdezi, **hagyd az alapértelmezettet** (`C:\Program Files (x86)\Battle.net`). Ez automatikusan a Proton prefixen belüli mappára fog mutatni.
5. Várd meg, amíg a telepítés befejeződik. A Battle.net elindul, és megjeleníti a bejelentkezési képernyőt.
6. **MÉG NE jelentkezz be.** Zárd be teljesen a Battle.netet.

> A telepítő létrehoz egy Proton prefixet (egy virtuális Windows környezetet) itt:
> ```
> ~/.local/share/Steam/steamapps/compatdata/<PREFIX_ID>/
> ```
> ahol a `<PREFIX_ID>` egy Steam által generált hosszú szám. Ezt úgy tudod a legkönnyebben azonosítani, hogy megnézed a legutóbb módosított mappát a `compatdata/` könyvtárban.

### 5. lépés: A Steam parancsikon átirányítása a Launcher-re

A Steam parancsikon jelenleg még a telepítő `.exe` fájlra mutat, amire már nincs szükségünk. Át kell irányítanunk a már telepített Battle.net Launcher-re.

1. **Keresd meg a launcher futtatható fájlját.** Itt fogod megtalálni:
   ```
   ~/.local/share/Steam/steamapps/compatdata/<PREFIX_ID>/pfx/drive_c/Program Files (x86)/Battle.net/Battle.net Launcher.exe
   ```
   A `<PREFIX_ID>` megkereséséhez futtasd ezt a parancsot:
   ```bash
   ls -lt ~/.local/share/Steam/steamapps/compatdata/ | head -5
   ```
   A legelső (legutóbb módosított) könyvtár lesz a Battle.net prefixed.

2. A Steamben kattints **jobb gombbal** a `Battle.net-Setup.exe`-re → **Tulajdonságok...**.

3. A **Parancsikon** (Shortcut) fülön:
   - **Cél (Target):** Cseréld ki az elérési utat a launcher teljes elérési útjára, **idézőjelek között**:
     ```
     "/home/FELHASZNALONEVED/.local/share/Steam/steamapps/compatdata/<PREFIX_ID>/pfx/drive_c/Program Files (x86)/Battle.net/Battle.net Launcher.exe"
     ```
   - **Indítás helye (Start In):** Állítsd be a launcher mappájára (ugyanaz az elérési út, csak maga a mappa, **idézőjelek nélkül**):
     ```
     /home/FELHASZNALONEVED/.local/share/Steam/steamapps/compatdata/<PREFIX_ID>/pfx/drive_c/Program Files (x86)/Battle.net/
     ```
   - Opcionálisan nevezd át a parancsikont **"Battle.net"**-re az átláthatóság érdekében.

4. Ellenőrizd a **Kompatibilitás** fülön, hogy továbbra is ugyanaz a Proton-verzió van-e kiválasztva, amit a telepítéshez használtál.

### 6. lépés: Battle.net indítása és bejelentkezés

1. Kattints a **Játék** gombra az átnevezett Battle.net parancsikonon.
2. A Battle.net elindul. Jelentkezz be a Blizzard-fiókoddal.
3. Telepítsd a játékaidat a Battle.neten belül a szokásos módon.

### 7. lépés (Ajánlott): Játékok tárolása a Proton prefixen kívül

Alapértelmezés szerint a Battle.net a Proton prefixen belülre telepíti a játékokat. Ez kockázatos: ha valaha törölnöd kell a prefixet (pl. hibaelhárítás miatt), a letöltött játékok is törlődnek vele együtt.

**Jobb megoldás: szimbolikus link (symlink) használata**

```bash
# Állandó játékmappa létrehozása
mkdir -p ~/Games/Blizzard

# Szimbolikus link létrehozása a Proton prefixen belül
ln -s ~/Games/Blizzard ~/.local/share/Steam/steamapps/compatdata/<PREFIX_ID>/pfx/drive_c/Games
```

Ezután a Battle.net beállításaiban változtasd meg a játékok telepítési helyét `C:\Games\`-re. Így a játékaid valójában a `~/Games/Blizzard/` mappában lesznek a valódi fájlrendszereden, és túlélnek bármilyen prefix-visszaállítást.

**Olyan mappát válassz, amit a Proton lát.** A Steam a Protont a Steam Linux Runtime konténeren belül futtatja, amely csak a fájlrendszered egy részét látja. Alapértelmezés szerint megosztja:

- a saját home mappádat és a `/home`-ot
- az `/mnt`, `/media` és `/run/media` mappákat, ahová a külső/másodlagos meghajtók általában csatolva vannak
- az `/opt` és `/srv` mappákat
- a Steam-könyvtárat és a Proton mappáit

A Valve itt tartja karban a [teljes listát](https://github.com/ValveSoftware/steam-runtime/blob/master/doc/steamlinuxruntime-known-issues.md#sharing-directories-with-the-container). A fenti `~/Games/Blizzard` mappa működik, akárcsak egy `/mnt` alá csatolt második meghajtó. Ha a szimbolikus link bárhová máshová mutat, a Battle.net nem fogja tudni megnyitni a `C:\Games` mappát.

Ha más helyen szeretnéd tárolni a játékokat, add hozzá azt az összes Battle.net parancsikon (beleértve a Bónusz szakaszban lévő játékonkénti parancsikonok) **Indítási opcióihoz** (Launch Options). Több mappát `:` jellel válassz el.

```bash
# Fő Battle.net parancsikon
STEAM_COMPAT_MOUNTS=/var/games/Battle.net %command%

# Játékonkénti parancsikon
STEAM_COMPAT_MOUNTS=/var/games/Battle.net %command% --exec="launch WoW"
```

## Bónusz: Blizzard játékok közvetlen indítása Steamből (Játékonkénti parancsikonok)

Miután a Battle.net telepítve van és működik (fenti 1–7. lépés), létrehozhatsz egyéni Steam parancsikonokat, amelyek közvetlenül indítanak el bizonyos játékokat, teljesen átugorva a Battle.net felületét. Így játékonként külön bejegyzésed lesz a Steam-könyvtárban saját ikonokkal, Steam Overlay-vel és kontrollertámogatással.

### Hogyan működik?

A Battle.net támogatja az `--exec="launch <KÓD>"` parancssori argumentumot, amivel utasítható a launcher, hogy azonnal indítson el egy adott játékot. Több olyan nem-Steames parancsikon létrehozásával, amelyek mind ugyanarra a Battle.net launcher-re mutatnak (ugyanabban a Proton prefixben), de eltérő indítókóddal, tiszta, játékonkénti élményt kapsz.

### Játék indítókódok

| Játék | Kód | Megjegyzések |
|------|------|-------|
| World of Warcraft (Retail) | `WoW` | |
| WoW Classic | `WoWC` | Hogy melyik Classic verzió (Era/MoP/stb.) indul, azt a Battle.net launcher-ben lehet váltani |
| Diablo IV | `Fen` | Natívan is elérhető Steamen |
| Diablo III | `D3` | |
| Diablo II: Resurrected | `OSI` | |
| Diablo Immortal | `ANBS` | |
| Hearthstone | `WTCG` | |
| StarCraft II | `S2` | |
| StarCraft Remastered | `S1` | |
| Overwatch 2 | `Pro` | Natívan is elérhető Steamen |
| Heroes of the Storm | `Hero` | |
| Warcraft III: Reforged | `W3` | |
| Warcraft Remastered | `RTRO` | |
| Warcraft II: Remastered | `W2` | |
| Call of Duty (HQ/Warzone) | `AUKS` | Natívan is elérhető Steamen |
| Call of Duty: Black Ops 6 | `SPOT` | |
| Crash Bandicoot 4 | `WLBY` | |

> A kódok a közösségi [Steam Overlay útmutatóból](https://steamcommunity.com/sharedfiles/filedetails/?id=1113049716) származnak. A Blizzard launcher-frissítésekkel megváltoztathatja ezeket.

### Lépésről lépésre: WoW közvetlen indítású Steam parancsikonként

Ez a példa létrehoz egy "World of Warcraft" bejegyzést a Steamben, ami közvetlenül indítja a WoW-ot. Ugyanez a folyamat működik a fenti táblázat bármelyik játékával.

#### 1. Jegyezd fel a meglévő Battle.net prefix ID-dat

A fő telepítésből már van egy működő prefixed. Keresd meg az ID-ját:

```bash
ls -lt ~/.local/share/Steam/steamapps/compatdata/ | head -5
```

Jegyezd fel a `<PREFIX_ID>`-t (egy hosszú szám). Itt van telepítve a Battle.net és a játékaid.

#### 2. Adj hozzá egy új nem-Steames játékot, ami a Battle.net Launcher-re mutat

1. A Steamben kattints a **"Játék hozzáadása"** → **"Nem-Steames játék hozzáadása..."** → **Tallózás...**
2. Állítsd a fájlszűrőt **"Minden fájl"**-ra.
3. Navigálj a Battle.net launcher-hez a meglévő prefixen belül:
   ```
   ~/.local/share/Steam/steamapps/compatdata/<PREFIX_ID>/pfx/drive_c/Program Files (x86)/Battle.net/Battle.net Launcher.exe
   ```
4. Válaszd ki, és kattints a **"Kiválasztott programok hozzáadása"** gombra.

#### 3. A parancsikon konfigurálása

1. A Steam-könyvtáradban keresd meg az új `Battle.net Launcher.exe` bejegyzést.
2. **Jobb klikk** → **Tulajdonságok...**
3. A **Parancsikon** fülön:
   - **Nevezd át** a parancsikont `World of Warcraft`-ra (vagy amelyik játékot szeretnéd).
   - Az **Indítási opciók** (Launch Options) mezőbe (a Parancsikon fül alján) írd be:
     ```
     --exec="launch WoW"
     ```
     Más játékoknál cseréld ki a `WoW`-ot a fenti táblázat megfelelő kódjára.
4. A **Kompatibilitás** fülön kényszerítsd ugyanazt a Proton-verziót, amit a fő Battle.net telepítésnél használtál.

#### 4. Az új prefix átirányítása a meglévőre

Amikor hozzáadtad az új nem-Steames játékot, a Steam egy **új** prefix ID-t rendelt hozzá. De a Battle.net az eredeti prefixben van telepítve, nem ebben az újban. Ezt egy szimbolikus linkkel kell megoldanunk.

```bash
# Keresd meg az ÚJ prefix ID-t (ez lesz a legutóbb létrehozott mappa)
ls -lt ~/.local/share/Steam/steamapps/compatdata/ | head -5

# Jegyezd fel az új prefix ID-t (nevezzük NEW_PREFIX_ID-nek)
# Töröld az üres új prefixet, és linkeld az eredetire
rm -rf ~/.local/share/Steam/steamapps/compatdata/<NEW_PREFIX_ID>
ln -s ~/.local/share/Steam/steamapps/compatdata/<PREFIX_ID> \
      ~/.local/share/Steam/steamapps/compatdata/<NEW_PREFIX_ID>
```

Ez elhiteti a Steammel, hogy az új parancsikonnak saját prefixe van, miközben valójában az eredeti Battle.net telepítést osztja meg.

#### 5. Indítás és tesztelés

Kattints a **Játék** gombra a "World of Warcraft" parancsikonon. A Battle.netnek el kell indulnia, automatikusan a WoW-ra navigálnia, és készen kell állnia a Játék gombra kattintásra. Az első bejelentkezés után a Battle.net megjegyzi a belépési adataidat (ha a tippek szerint állítottad be).

#### 6. (Opcionális) Egyéni ikon és borítókép beállítása

Testre szabhatod, hogyan néz ki a parancsikon a Steam-könyvtáradban:

- **Ikon:** Jobb klikk → Tulajdonságok → kattints az ikon négyzetre → válassz egy `.png` vagy `.jpg` fájlt (256×256 ajánlott). Ikonokat a [SteamGridDB](https://www.steamgriddb.com/) oldalról szerezhetsz.
- **Borítókép:** Jobb klikk a játékra a könyvtár rácsnézetében → Kezelés → Egyéni borítókép beállítása.

A Steam az ikon hivatkozását `steam_icon_<APPID>` néven tárolja a `~/.local/share/icons/hicolor/` mappában. Az app ID-t a `.desktop` fájlból tudod kikeresni:

```bash
grep -l "World of Warcraft" ~/.local/share/applications/steam_app_*.desktop
```

### Ismételd meg más játékoknál

További játékok (pl. Diablo IV, StarCraft II) hozzáadásához ismételd meg a 2–6. lépést a megfelelő indítókóddal. Minden új parancsikonnak saját prefix-szimbolikus linkre van szüksége, ami visszamutat az eredetire.

> **Tipp:** WoW Classic esetén a `WoWC` kód a Classic szekciót nyitja meg, de hogy melyik *verzió* (Era, MoP, TBC Anniversary stb.) indul, azt az határozza meg, mit választottál ki utoljára a Battle.net launcher legördülő menüjében. Nincs külön indítókód minden Classic verzióhoz.

### Battle.net Launcher beállítások játékonkénti parancsikonokhoz

A legtisztább élmény érdekében állítsd be ezeket a Battle.net beállításaiban (a launcher megnyitása után érhető el):

- **Beállítások → Általános → Játék indításakor (On Game Launch):** Válaszd a **"Battle.net kis méretre állítása a tálcára" (Minimize Battle.net to the system tray)** opciót, és pipáld be a **"Battle.net ablak visszaállítása a játék bezárásakor"** opciót.
- **Beállítások → Általános → Az X gombra kattintva (When Clicking X):** Válaszd a **"Kilépés a Battle.netből" (Exit Battle.net completely)** opciót.
- **Beállítások → Általános → Indítás (Startup):** Pipáld be a **"Maradjak bejelentkezve" (Keep me logged in)** és az **"E-mail címek és telefonszámok megjegyzése"** opciókat.

Így a Battle.net nem lesz útban játék közben, és bejelentkezve marad a munkamenetek között.

## Opcionális: CachyOS-specifikus optimalizációk és indítási opciók

### Az indítási opciók felépítése

A Steam indítási opciók szigorú szerkezetet követnek. A környezeti változók és wrapper parancsok a `%command%` **elé** kerülnek, az alkalmazás argumentumai (mint az `--exec`) pedig **utána**:

```
<KÖRNYEZETI_VÁLTOZÓK> <WRAPPEREK> %command% <APP_ARGUMENTUMOK>
```

Ahol:
- **`<KÖRNYEZETI_VÁLTOZÓK>`**: Proton/rendszer környezeti változók (`PROTON_ENABLE_WAYLAND=1`, stb.)
- **`<WRAPPEREK>`**: Programok, amelyek becsomagolják a játék folyamatát (`mangohud`, `gamemoderun`)
- **`%command%`**: A Steam ezt lecseréli a tényleges Proton + játék futtatható fájl meghívására
- **`<APP_ARGUMENTUMOK>`**: Az indított programnak átadott argumentumok (`--exec="launch WoW"`)

### Elérhető környezeti változók

| Változó | Hatás | Megjegyzések / Korlátok |
|----------|--------|---------|
| `PROTON_USE_NTSYNC=1` | NTSync használata szálkezeléshez (simább képkockaidőzítés) | Kísérleti; ellenőrizhető: `lsof /dev/ntsync` |
| `PROTON_ENABLE_WAYLAND=1` | Natív Wayland (XWayland kihagyása) | **Eltöri a Steam Overlay-t**; kísérleti; a Battle.netnek kell az `--in-process-gpu` a `%command%` után |
| `PROTON_ENABLE_HDR=1` | HDR kimenet engedélyezése | Szükséges hozzá a `PROTON_ENABLE_WAYLAND=1` vagy a Gamescope `--hdr-enabled` kapcsolóval |
| `PROTON_NO_WM_DECORATION=1` | Ablakkeretek letiltása | Javítja a keret nélküli teljes képernyős / áttkattintási problémákat |
| `ENABLE_HDR_WSI=1` | HDR WSI réteg (csak NVIDIA) | AMD-n nem kell; NVIDIA-n szükséges hozzá a `vk-hdr-layer-kwin6-git` |

### Elérhető wrapperek

| Wrapper | Mit csinál | Telepítés |
|---------|-------------|---------|
| `mangohud` | Képernyőn megjelenő FPS/GPU/CPU overlay | `sudo pacman -S mangohud` |
| `gamemoderun` | Feral Gamemode (CPU governor, ütemező optimalizációk) | `sudo pacman -S gamemode lib32-gamemode` |

### Példák: Csak Battle.net Launcher

A fő Battle.net parancsikonhoz (`--exec` nélkül):

```bash
# Alap: csak NTSync
PROTON_USE_NTSYNC=1 %command%

# MangoHud overlay-vel
PROTON_USE_NTSYNC=1 mangohud %command%

# Natív Wayland + HDR (nincs Steam Overlay)
PROTON_ENABLE_WAYLAND=1 PROTON_ENABLE_HDR=1 %command% --in-process-gpu
```

### Példák: Játékonkénti parancsikonok (`--exec`-kel)

A Bónusz szakaszban lévő játékonkénti parancsikonokhoz tedd az `--exec`-et a `%command%` **után**:

```bash
# WoW Retail: NTSync + MangoHud + Gamemode
PROTON_USE_NTSYNC=1 mangohud gamemoderun %command% --exec="launch WoW"

# WoW Classic: NTSync + MangoHud
PROTON_USE_NTSYNC=1 mangohud %command% --exec="launch WoWC"

# Diablo IV: Natív Wayland + HDR + NTSync (nincs Steam Overlay)
PROTON_ENABLE_WAYLAND=1 PROTON_ENABLE_HDR=1 PROTON_USE_NTSYNC=1 %command% --in-process-gpu --exec="launch Fen"

# StarCraft Remastered: minimális, csak Gamemode
gamemoderun %command% --exec="launch S1"

# Hearthstone: pehelysúlyú, nem kellenek extrák
%command% --exec="launch WTCG"
```

### Gyors másolás-beillesztés referencia

| Játék | Ajánlott indítási opciók |
|------|---------------------------|
| WoW (Retail) | `PROTON_USE_NTSYNC=1 mangohud gamemoderun %command% --exec="launch WoW"` |
| WoW Classic | `PROTON_USE_NTSYNC=1 mangohud gamemoderun %command% --exec="launch WoWC"` |
| Diablo IV | `PROTON_USE_NTSYNC=1 mangohud gamemoderun %command% --exec="launch Fen"` |
| Diablo II: Resurrected | `PROTON_USE_NTSYNC=1 gamemoderun %command% --exec="launch OSI"` |
| StarCraft II | `PROTON_USE_NTSYNC=1 gamemoderun %command% --exec="launch S2"` |
| Hearthstone | `%command% --exec="launch WTCG"` |
| Overwatch 2 | `PROTON_USE_NTSYNC=1 mangohud gamemoderun %command% --exec="launch Pro"` |

> **HDR felhasználók:** Add hozzá a `PROTON_ENABLE_WAYLAND=1 PROTON_ENABLE_HDR=1` részt a fenti sorok bármelyikének elejére, és az `--in-process-gpu` kapcsolót közvetlenül a `%command%` után (különben a Battle.net ablaka fehér marad). Tartsd észben, hogy ez kikapcsolja a Steam Overlay-t. AMD kártyán (mint pl. az RX 9070 XT) nincs szükség extra csomagokra, csak győződj meg róla, hogy a KDE Plasma kijelzőbeállításaiban engedélyezve van a HDR.

## Hibaelhárítás

### A Battle.net üres/fehér ablakot mutat vagy lefagy bejelentkezéskor

- Ha natív Waylandet használsz, add hozzá az `--in-process-gpu` kapcsolót a `%command%` után. A HDR-hez is natív Wayland kell, így ez ott is érvényes. A Battle.net ablaka Chromium alapú, és Proton Wayland mód alatt a különálló GPU-folyamata nem rajzol. Ez a kapcsoló a fő folyamaton belül futtatja helyette, ahogy a [proton-cachyos#142](https://github.com/CachyOS/proton-cachyos/issues/142) hibajegy is javasolja. Játékonkénti parancsikonon tedd az `--exec` mellé: `%command% --in-process-gpu --exec="launch WoW"`.
- Próbálj meg másik Proton-verzióra váltani (pl. `proton-cachyos-slr`-ről `Proton Experimental`-ra, vagy telepíts GE-Protont a ProtonUp-Qt segítségével).
- Töröld a prefixet és kezdd elölről:
  ```bash
  rm -rf ~/.local/share/Steam/steamapps/compatdata/<PREFIX_ID>/
  ```
  Majd futtasd újra a telepítőt a 4. lépéstől.

### "Battle.net Agent Went to Sleep" (A Battle.net ügynök alvó módba lépett) hiba

Töröld az agent gyorsítótárát a prefixen belül:

```bash
PFXDIR=~/.local/share/Steam/steamapps/compatdata/<PREFIX_ID>/pfx/drive_c/ProgramData
rm -rf "$PFXDIR/Battle.net"
rm -rf "$PFXDIR/Blizzard Entertainment"
```

Ezután indítsd újra a Battle.netet.

### A tálcaikon lebegő ablakként jelenik meg a rendszertálca helyett

Ez egy ismert Wine/KDE Plasma probléma. A Wine a régi XEmbed tálcaprotokollt használja, míg a KDE Plasma a StatusNotifierItem (SNI) protokollt. Az `xembed-sni-proxy` híd (ami a `plasma-workspace` része) nem mindig tudja elkapni a Wine tálcaikonokat.

**Megoldások:**

- A Battle.net Beállítások → Általános menüpontban állítsd a "When I close Battle.net" opciót **teljes kilépésre** a tálcára tétel helyett.
- Adj hozzá egy KWin ablak-szabályt a lebegő ablak elrejtéséhez:
  - Rendszerbeállítások → Ablakkezelés → Ablakszabályok
  - Ablakosztály (részsztring): `wine`
  - Ablakcím (részsztring): `Wine System Tray`
  - Alkalmazás: Tálca kihagyása → Kényszerítés → Igen, Mindig alul → Kényszerítés → Igen

### A játékok telepítési helye eltűnt a prefix törlése után

Ezért fontos a 7. lépés. Ha a játékokat a prefixen belül tároltad és törölted azt, akkor sajnos elvesztek. Mindig használd a szimbolikus link módszert, hogy a játékfájlok a prefixen kívül legyenek.

### A Steam nem mutatja a proton-cachyos-t a kompatibilitási listában

Indítsd újra a Steamet a csomag telepítése után:

```bash
sudo pacman -S proton-cachyos-slr
# Majd indítsd újra teljesen a Steamet
```

A legördülő menüben `proton-cachyos-<verzió> (steam linux runtime)` néven fog megjelenni.

## Blizzard játékok, amelyek natívan is elérhetők Steamen

Néhány Blizzard/Activision játék már közvetlenül elérhető a Steamen natív Proton támogatással, Battle.net launcher nélkül:

- **Overwatch 2** (Ingyenesen játszható)
- **Diablo IV**
- **Call of Duty** (Modern Warfare, Warzone, Black Ops 6)
- **Crash Bandicoot 4**

Ezeket egyszerűen telepítsd a Steamen keresztül a szokásos módon. Nincs szükséged ehhez az útmutatóra.

## Köszönetnyilvánítás és források

- [GamingOnLinux: How to install Battle.net on Linux](https://www.gamingonlinux.com/guides/view/how-to-install-battle-net-on-linux-steamos-and-steam-deck-for-world-of-warcraft-and-starcraft/)
- [Steam Community Guide: Run Games from Battlenet Launcher with Steam Overlay](https://steamcommunity.com/sharedfiles/filedetails/?id=1113049716) (a játék indítókódok forrása)
- [CachyOS Gaming Wiki](https://wiki.cachyos.org/configuration/gaming/)
- [ProtonDB](https://www.protondb.com/)
- [CachyOS Proton-CachyOS GitHub](https://github.com/CachyOS/proton-cachyos)

---

**Kulcsszavak:** CachyOS, Battle.net, Blizzard, Linux, Arch Linux, Steam, Proton, Wine, KDE Plasma 6, Wayland, World of Warcraft, WoW, WoW Classic, Diablo, Diablo IV, StarCraft, Hearthstone, Overwatch, játék Linuxon, proton-cachyos, telepítési útmutató, közvetlen indítás, játékonkénti parancsikon, Steam overlay, indítókódok, --exec
