---
title: macOS Navodila za namestitev – digna izdaja 2026.06 | digna Dokumentacija
description: Korak‑po‑korak navodila za namestitev digna izdaje 2026.06 na macOS — sistemske zahteve, nastavitev Homebrew in PostgreSQL, konfiguracija nginx ali Apache, konfiguracija backend‑a in nadzorne plošče, zagon digna kot ozadnega servisa ter nadgradnja na novo izdajo.
keywords: digna namestitev macos, digna vodnik za namestitev mac, digna backend namestitev, digna dashboard namestitev, postgresql homebrew, nginx macos, digna launchd servis, digna vodnik za nadgradnjo
image: /assets/logo_square.png
---

# Navodila za namestitev na macOS za digna izdajo 2026.06

**Izdaja:** 2026.06

**Zadnja posodobitev:** 5. september 2026


---

## Kazalo

1. [Uvod](#introduction)
2. [Sistemske zahteve](#system-requirements)
3. [Prednamestitvena priprava](#pre-installation-setup)
4. [Nastavitev PostgreSQL strežnika](#postgresql-server-setup)
5. [Konfiguracija spletnega strežnika](#web-server-configuration)
6. [Začetna namestitev](#initial-installation)
7. [Konfiguracija backend‑a](#backend-configuration)
8. [Konfiguracija nadzorne plošče](#dashboard-configuration)
9. [Zagon digna kot ozadnega servisa](#running-digna-as-a-background-service)
10. [Nadgradnja na novo izdajo](#upgrading-to-a-new-release)

---

## Uvod {: #introduction }

### O digna

digna je celovita platforma, vodena z umetno inteligenco, namenjena optimizaciji upravljanja kakovosti podatkov v različnih podatkovnih okoljih, kot so podatkovni skladi, podatkovna jezera in lakehouse‑i. Zasnovana je za visoko skalabilnost in prilagodljivost ter rešuje sodobne izzive podatkov s pomočjo avtomatizacije, spremljanja v realnem času in odkrivanja anomalij.

digna sestavljata dve glavni komponenti:

- **digna**: jedro aplikacije, odgovorno za obdelavo podatkov in izvajanje preverjanj kakovosti. Združuje zaledni del in vmesnik ukazne vrstice v eno samo izvršljivo datoteko ter nadomešča ločena programa `dignabackend` in `dignacli` iz prejšnjih izdaj.
- **dignadashboard**: spletni vmesnik gostovan na spletnem strežniku, ki omogoča enostavno interakcijo s platformo digna in vizualizacijo meritev kakovosti podatkov.

### Novosti v izdaji 2026.06

Ta izdaja prinaša zmogljivosti opazovanja podatkov neposredno v vašo kodo, kar razvijalcem omogoča spremljanje kakovosti podatkov pri izvoru. Za popolne podrobnosti si oglejte [opombe ob izdaji](http://docs.digna.ai/changelog/Release_202606/).

### Iščete Windows ali Linux?

Ta vodič pokriva macOS. Za druge platforme si oglejte [Windows Installation Guide](../../Windows/Release%202026.06/installation_guide_digna_windows_2026_06.md) ali [Linux Installation Guide](../../Linux/Release%202026.06/installation_guide_digna_linux_2026_06.md).

---

## Sistemske zahteve {: #system-requirements }

Preden začnete z namestitvijo, se prepričajte, da vaš sistem izpolnjuje naslednje minimalne zahteve:

| Zahteva | Specifikacija |
|---|---|
| **Operacijski sistem** | macOS 13 (Ventura) ali novejši |
| **Arhitektura** | Apple Silicon (arm64) ali Intel (x86_64) |
| **Pomnilnik (minimalna namestitev)** | 16 GB RAM |
| **Prostor na disku** | 10 GB razpoložljivega prostora |
| **Baza podatkov** | PostgreSQL Server 12 ali novejši |
| **Spletni strežnik** | nginx, Apache httpd ali ekvivalent |
| **Orodja ukazne vrstice** | Xcode Command Line Tools (zahtevano za Homebrew) |

### Možnosti namestitve baze podatkov

**Če je PostgreSQL že nameščen:**
Lahko dodate novo bazo za digna v obstoječi PostgreSQL strežnik.

**Če nameščate PostgreSQL na isti stroj kot digna:**

!!! info "Priporočene specifikacije"

    - **Pomnilnik**: 32 GB RAM (namesto 16 GB)
    - **Prostor na disku**: 50 GB razpoložljivega prostora (namesto 10 GB)

    Te višje specifikacije omogočajo hkratno delovanje digna in PostgreSQL baze na istem stroju.

### Preverjanje arhitekture

Nekateri poti v tem vodiču se razlikujejo za Apple Silicon in Intel Mac‑e. Da preverite, katero imate, odprite **Terminal** in zaženite:

```bash
uname -m
```

- `arm64` — Apple Silicon. Homebrew se namesti v `/opt/homebrew`.
- `x86_64` — Intel. Homebrew se namesti v `/usr/local`.

!!! tip "Namig"

    Namesto trdega kodiranja ene od poti ta vodič uporablja `$(brew --prefix)`, ki se razširi na pravilno lokacijo na obeh arhitekturah. Ukaze lahko kopirate nespremenjene.

---

## Prednamestitvena priprava {: #pre-installation-setup }

Pred namestitvijo digna poskrbite, da so prisotni trije ključni predpogoji:

1. **Homebrew** – paketni upravljalnik, uporabljen za namestitev spodnjih komponent
2. **PostgreSQL Server** – za shranjevanje izračunanih metrik in podatkov o zmogljivosti
3. **Spletni strežnik** – za gostovanje digna Dashboarda

Če ti sestavni delci še niso nastavljeni, sledite spodnjim razdelkom za namestitev in konfiguracijo.

### Namestitev Homebrew

Homebrew je standardni upravljalnik paketov za macOS in se v celotnem vodiču uporablja za namestitev PostgreSQL in nginx.

#### Korak 1: Preverite, ali je Homebrew že nameščen

Odprite **Terminal** (pritisk `Cmd + Space`, vnesite `Terminal`, pritisnite Enter) in zaženite:

```bash
brew --version
```

Če je prikazana številka različice, preskočite na razdelek [Nastavitev PostgreSQL strežnika](#postgresql-server-setup).

#### Korak 2: Namestite Homebrew

Če ukaz ni najden, namestite Homebrew po navodilih na [uradni strani Homebrew](https://brew.sh). Namestitveni program namesti tudi Xcode Command Line Tools, če še niso prisotni.

#### Korak 3: Dodajte Homebrew v svojo PATH

Na Apple Silicon instalator izpiše dva ukaza za dodajanje Homebrew v vaše okolje lupine. Zaženite jih po navodilih, nato potrdite:

```bash
brew --prefix
```

To bi moralo izpisati `/opt/homebrew` na Apple Silicon ali `/usr/local` na Intel.

---

## Nastavitev PostgreSQL strežnika {: #postgresql-server-setup }

### Če že imate PostgreSQL

Če je PostgreSQL že nameščen in teče na lokalnem stroju ali če uporabljate upravljan oddaljen PostgreSQL strežnik, lahko preskočite na [naslednji razdelek](#web-server-configuration).

### Možnosti namestitve

macOS ponuja dva preprosta načina za namestitev PostgreSQL. Izberite **eno**:

- [Homebrew](#postgresql-homebrew) — namestitev prek ukazne vrstice, priporočena za strežniške namestitve
- [Postgres.app](#postgresql-app) — grafična namestitev, priročna za lokalno evalvacijo

### Namestitev PostgreSQL z Homebrew {: #postgresql-homebrew }

#### Korak 1: Namestite formulo PostgreSQL

```bash
brew install postgresql@16
```

#### Korak 2: Dodajte PostgreSQL v svojo PATH

Verzionirane formule PostgreSQL so *keg-only*, kar pomeni, da Homebrew njihovih ukazov samodejno ne poveže v vaš PATH. Dodajte jih sami:

```bash
echo 'export PATH="'$(brew --prefix)'/opt/postgresql@16/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

!!! note "Opomba"

    To predvideva privzeto lupino `zsh`, ki jo uporablja macOS. Če uporabljate `bash`, dodajte isto vrstico v `~/.bash_profile`.

#### Korak 3: Zaženite storitev PostgreSQL

```bash
brew services start postgresql@16
```

To takoj zažene PostgreSQL in ga nastavi, da se ob prijavi samodejno ponovno zažene.

#### Korak 4: Preverite namestitev

```bash
psql --version
```

Če je namestitev uspela, boste videli različico PostgreSQL.

#### Korak 5: Povežite se s strežnikom

```bash
psql postgres
```

!!! warning "Pomembno — macOS se tu razlikuje od Windows"

    Namestitveni program za Windows vas pozove k ustvarjanju superuporabnika `postgres` in gesla. Homebrew tega ne stori. Namesto tega ustvari superuporabnika z imenom vašega **macOS računa**, brez gesla, dostopnega le z lokalnega stroja.

    To pomeni, da na sveži Homebrew namestitvi ni vloge `postgres`. Uporabite svoje uporabniško ime, kadar potrebujete superuporabnika, in ustvarite izrecnega digna uporabnika, kot je opisano v [Začetni namestitvi](#initial-installation).

#### Korak 6: Potrdite vrata

Privzeta pristanišče PostgreSQL je `5432`. Za potrditev, na katerem priključku strežnik posluša:

```bash
psql postgres -c "SHOW port;"
```

Zabeležite vrednost — potrebovali jo boste pri konfiguraciji digna backend‑a.

### Namestitev PostgreSQL z aplikacijo Postgres.app {: #postgresql-app }

Če imate raje grafični vmesnik:

1. Prenesite [Postgres.app](https://postgresapp.com) in ga povlecite v mapo **Applications**
2. Odprite aplikacijo in kliknite **Initialize**, da ustvarite nov strežnik
3. Sledite navodilom aplikacije za dodajanje njenih orodij ukazne vrstice v vaš PATH
4. Preverite namestitev:

```bash
psql --version
```

Postgres.app prav tako ustvari superuporabnika z imenom vašega macOS računa.

---

## Konfiguracija spletnega strežnika {: #web-server-configuration }

digna zahteva spletni strežnik za gostovanje nadzorne plošče. Izberite eno od naslednjih možnosti:

- [nginx](#nginx-setup) — nameščen prek Homebrew, priporočeno
- [Apache httpd](#apache-setup) — vključen v macOS

Potrebujete le namestitev in konfiguracijo **enega** izmed teh strežnikov.

Oba razdelka konfigurirata dve stvari, od katerih je odvisna nadzorna plošča:

- **Počasen fallback za enostransko aplikacijo (SPA)**, tako da osvežitev URL‑ja nadzorne plošče ne povzroči 404
- **MIME tip za `.md`**, da se Markdown datoteke strežejo pravilno

### Nastavitev nginx {: #nginx-setup }

#### Pregled

nginx je lahek, zmogljiv spletni strežnik, primeren za streženje statične digna nadzorne plošče.

#### Namestitev

```bash
brew install nginx
```

#### Zagon nginx

```bash
brew services start nginx
```

#### Preverjanje namestitve

1. Odprite brskalnik
2. Pojdite na `http://localhost:8080`
3. Videzite pozdravno stran nginx

!!! note "Opomba — privzeto priključek je 8080, ne 80"

    Homebrew konfigurira nginx, da posluša na priključku `8080`, da lahko teče brez administratorskih pravic. Na macOS‑u vezanje na priključek `80` ali katerikoli drug priključek pod 1024 zahteva root.

    Če želite streči nadzorno ploščo na priključku 80, spremenite `listen 8080;` v `listen 80;` v spodnji konfiguraciji in zaženite nginx z `sudo brew services start nginx`.

#### Konfiguracija mesta za nadzorno ploščo

Homebrew‑ova konfiguracija nginx vključi vse datoteke v imeniku `servers`. Ustvarite namensko konfiguracijsko datoteko za digna tam:

```bash
nano $(brew --prefix)/etc/nginx/servers/digna.conf
```

Prilepite naslednje in zamenjajte `/path/to/digna/dashboard` z dejansko potjo do razširjene mape `dashboard`:

```nginx
server {
    listen       8080;
    server_name  localhost;

    root   /path/to/digna/dashboard;
    index  index.html;

    # Serve Markdown files with the correct MIME type.
    types {
        text/markdown  md;
    }

    # Single-page-application fallback: unknown paths return index.html
    # instead of a 404, so dashboard routes survive a browser refresh.
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

!!! warning "Pomembno"

    Brez direktive `try_files` osvežitev katere koli strani nadzorne plošče, razen korenskega URL‑ja, vrne 404. To je ekvivalent URL Rewrite modula, potrebnega za IIS na Windows.

#### Uveljavitev konfiguracije

Preverite konfiguracijo za sintaktične napake, nato ponovno naložite nginx:

```bash
nginx -t
brew services restart nginx
```

---

### Nastavitev Apache httpd {: #apache-setup }

#### Pregled

macOS vključuje Apache httpd, zato namestitev ni potrebna. Privzeto je onemogočen.

#### Zagon Apache

```bash
sudo apachectl start
```

#### Preverjanje namestitve

1. Odprite brskalnik
2. Pojdite na `http://localhost`
3. Videli boste sporočilo "It works!"

#### Obvezno: omogočite mod_rewrite

Nadzorna plošča zahteva prepisovanje URL‑jev. Odprite Apache konfiguracijo:

```bash
sudo nano /etc/apache2/httpd.conf
```

Poiščite naslednjo vrstico in odstranite vodilni `#`, da jo odkomentirate:

```apache
LoadModule rewrite_module libexec/apache2/mod_rewrite.so
```

#### Obvezno: dovolite .htaccess preglasitve

V isti datoteki poiščite blok `<Directory "/Library/WebServer/Documents">` in spremenite:

```apache
AllowOverride None
```

v:

```apache
AllowOverride All
```

#### Obvezno: MIME tip za Markdown datoteke

Še v `httpd.conf` dodajte naslednjo vrstico, da se Markdown datoteke strežejo pravilno:

```apache
AddType text/markdown .md
```

!!! warning "Pomembno"

    Brez te nastavitve se `.md` datoteke morda ne bodo strele pravilno.

#### Uveljavitev konfiguracije

Preverite konfiguracijo za sintaktične napake, nato ponovno zaženite Apache:

```bash
sudo apachectl configtest
sudo apachectl restart
```

---

## Začetna namestitev {: #initial-installation }

### Korak 1: Nastavite digna repozitorij

Repozitorij digna hrani vse meritve, izračunane z digna. Deluje kot centralna baza za analitične in zmogljivostne podatke.

#### Ustvarite shemo repozitorija in uporabnika

Odprite svoj PostgreSQL odjemalec (psql, pgAdmin ali podoben) in izvedite naslednje SQL ukaze:

```sql
CREATE SCHEMA <digna_repo_schema>;

CREATE USER <digna_repo_user> WITH PASSWORD '<digna_repo_password>';

GRANT ALL PRIVILEGES ON SCHEMA <digna_repo_schema> TO <digna_repo_user>;
```

**Zamenjajte naslednje nadomestne vrednosti:**

- `<digna_repo_schema>` — želeno ime sheme (npr. `dignarepo`)
- `<digna_repo_user>` — želeno uporabniško ime (npr. `digna_user`)
- `<digna_repo_password>` — varno geslo za tega uporabnika

**Primer:**

```sql
CREATE SCHEMA dignarepo;

CREATE USER digna_user WITH PASSWORD 'YourSecurePassword123!';

GRANT ALL PRIVILEGES ON SCHEMA dignarepo TO digna_user;
```

Za izvedbo teh ukazov iz Terminala v enem koraku:

```bash
psql postgres
```

Nato prilepite izjave na poziv `postgres=#` in vtipkajte `\q`, da zapustite.

!!! tip "Najboljša praksa"

    Uporabljajte močna, kompleksna gesla za uporabnike baze podatkov. Izogibajte se lahko ugibljivim poverilnicam.

---

### Korak 2: Razširite namestitveni paket digna

1. Poiščite ZIP datoteko namestitvenega paketa digna, ki vam je bila posredovana
2. Razširite jo na želeno lokacijo namestitve — na primer `/opt/digna` ali `~/digna`
3. Po razširitvi bi morali videti naslednje elemente:
   - `dashboard/` — spletni vmesnik nadzorne plošče
   - `digna` — glavni izvršljivi program (backend + CLI skupaj)

!!! info "Konfiguracijskih in licenčnih datotek ni v paketu"

    Niti `config.toml` niti `dashboard/dashboard_config.toml` nista priložena namestitvi — obe
    ustvarite sami, v razdelkih [Konfiguracija backend‑a](#backend-configuration) in
    [Konfiguracija nadzorne plošče](#dashboard-configuration). Tudi `license.toml` ni priložena;
    digna jo posreduje ločeno, kot opisuje Korak 3.

Za razširitev iz Terminala:

```bash
unzip digna-2026.06-macos.zip -d /opt/digna
```

#### Dovolite zagon izvršljive datoteke

Glede na način prenosa se izvršljiva bit morda ne ohrani. Nastavite ga izrecno:

```bash
cd /opt/digna
chmod +x digna
```

#### Če macOS blokira aplikacijo

Datoteke, prenesene prek brskalnika ali pošiljatelja, imajo lahko priponko karantene. Če macOS poroča, da aplikacije *"ni mogoče odpreti, ker razvijalca ni mogoče preveriti"*, odstranite atribut iz namestitvenega imenika:

```bash
xattr -dr com.apple.quarantine /opt/digna
```

Alternativno odprite **System Settings → Privacy & Security**, poiščite blokirano postavko blizu dna strani in kliknite **Open Anyway**.

!!! note "Opomba"

    Ta korak je potreben le, če macOS dejansko blokira izvršljivo datoteko. Paketi, preneseni preko SSH ali iz notranjih deljenih map, običajno niso v karanteni.

### Korak 3: Namestite licenčno datoteko

!!! warning "Pomembno"

    Licenčna datoteka ni vključena v namestitveni paket in vam bo posredovana ločeno s strani digna.

1. Poiščite `license.toml` datoteko, ki vam je bila posredovana
2. Kopirajte jo v korenski imenik namestitve digna (kjer se nahajata `config.toml` in izvršljiva datoteka `digna`)

**Zakaj je to pomembno:**
Licenčna datoteka vsebuje informacije o stranki, datum poteka licence in digitalni podpis. **Ne spreminjajte te datoteke** — vsaka sprememba jo bo razveljavila.

**Struktura imenika po nastavitvi:**

```
/opt/digna/
├── config.toml         (configuration file)
├── license.toml        (YOUR LICENSE FILE - copy here)
├── digna               (main executable)
├── bin/                (service management scripts)
└── dashboard/          (web interface)
    └── (dashboard files)
```

---

## Konfiguracija backend‑a {: #backend-configuration }

### Korak 1: Ustvarite in uredite konfiguracijsko datoteko

V namestitvenem imeniku digna je priložena datoteka `config_template.toml`. Preimenujete jo v `config.toml`.

```bash
cd /opt/digna
mv config_template.toml config.toml
```

**Lokacija:** `/opt/digna/config.toml`

Odprite `config.toml` v urejevalniku besedil in konfigurirajte vsak spodnji odsek.

#### Sekcija [app]

Ta sekcija konfigurira nastavitve digna backend aplikacije:

```toml
[app]
digna_APP_CORS_ALLOW_ORIGINS = ["http://localhost:5173"]
digna_APP_CORS_ALLOW_CREDENTIALS = true
digna_APP_CORS_ALLOW_METHODS = ["*"]
digna_APP_CORS_ALLOW_HEADERS = ["*"]
```

| Parameter | Vrednost | Opombe |
|---|---|---|
| `digna_APP_CORS_ALLOW_ORIGINS` | URL frontenda | Če je nadzorna plošča na drugem strežniku, vključite njen URL |
| `digna_APP_CORS_ALLOW_CREDENTIALS` | `true` | Zahtevano za CORS z poverilnicami |
| `digna_APP_CORS_ALLOW_METHODS` | `["*"]` | Dovoli vse HTTP metode |
| `digna_APP_CORS_ALLOW_HEADERS` | `["*"]` | Dovoli vse glave |

!!! note "Opomba"

    Če strežete nadzorno ploščo iz Homebrew‑ovega nginx na privzetem priključku, je izvor, ki ga je treba dovoliti, `http://localhost:8080`.

#### Sekcija [repo]

Ta sekcija konfigurira povezavo s PostgreSQL bazo podatkov:

```toml
[repo]
digna_REPO_HOST = "localhost"
digna_REPO_PORT = 5432
digna_REPO_DB = "postgres"
digna_REPO_SCHEMA = "dignarepo"
digna_REPO_USER = "digna_user"
digna_REPO_PASSWORD = "YourSecurePassword123!"
```

| Parameter | Vrednost | Opombe |
|---|---|---|
| `digna_REPO_HOST` | `localhost` ali IP | Ime gostitelja/IP PostgreSQL strežnika |
| `digna_REPO_PORT` | `5432` (privzeto) | Pristanišče PostgreSQL |
| `digna_REPO_DB` | `postgres` | Ime baze podatkov |
| `digna_REPO_SCHEMA` | `dignarepo` | Shema, ustvarjena prej |
| `digna_REPO_USER` | `digna_user` | Uporabnik, ustvarjen v nastavitvi PostgreSQL |
| `digna_REPO_PASSWORD` | Vaše geslo | Geslo nastavljeno med ustvarjanjem sheme |

#### Sekcija [base]

Ta sekcija vsebuje varnostne nastavitve in nastavitve piškotkov:

```toml
[base]
DIGNA_FERNET_KEY = "DU4a0yJ-OqvbKCL4hNQn_CsknH-V1vWmHZqBUl-AY44="
digna_COOKIE_DOMAIN = "localhost"
digna_COOKIE_PATH = "/"
digna_COOKIE_SECURE = false
digna_COOKIE_HTTPONLY = true
digna_COOKIE_SAME_SITE = "lax"
digna_TOKEN_EXPIRES_IN = 86400
digna_MAX_WORKERS = 4
DIGNA_SCHEDULER_MAX_DELAY = 100
DIGNA_CLEANUP_TIME = "12:00"
```

| Parameter | Vrednost | Opombe |
|---|---|---|
| `DIGNA_FERNET_KEY` | Ključ za šifriranje | Uporablja se za šifriranje žetonov in piškotkov (privzeto priložen) |
| `digna_COOKIE_DOMAIN` | `localhost` | Ujemanje z domeno vašega frontenda |
| `digna_COOKIE_SECURE` | `false` (lokalno) / `true` (produkcija) | Uporabite `true` za HTTPS povezave |
| `digna_COOKIE_HTTPONLY` | `true` | Vedno omogočeno zaradi varnosti |
| `digna_COOKIE_SAME_SITE` | `lax` | Zmanjša tveganje CSRF napadov |
| `digna_TOKEN_EXPIRES_IN` | `86400` (24 ure) | Čas poteka seje v sekundah |
| `digna_MAX_WORKERS` | Število CPU jeder - 1 | Število vzporednih nalog inšpekcij |
| `DIGNA_SCHEDULER_MAX_DELAY` | `100` | Največja zakasnitev v sekundah, ki jo sme razporejevalnik dodati pred zagonom zapadlega opravila |
| `DIGNA_CLEANUP_TIME` | `"12:00"` | Ura dneva (24-urni zapis `HH:MM`), ob kateri se začne dnevno čiščenje |

!!! tip "Namig"

    Za ugotovitev števila CPU jeder na vašem Macu zaženite `sysctl -n hw.ncpu`.

#### Sekcija [encryption]

Ta sekcija vsebuje ključ, s katerim so šifrirane občutljive vrednosti v repozitoriju. Je **obvezna** — `config check` sekcijo `[encryption]` javi kot FAILED, če ključ manjka.

```toml
[encryption]
DIGNA_ENCRYPTION_KEY = 'REPLACE_WITH_KEY_FROM_digna_crypt_gen-key'
```

| Parameter | Vrednost | Opombe |
|---|---|---|
| `DIGNA_ENCRYPTION_KEY` | Ključ, kodiran v Base64 | Šifrira občutljive vrednosti, shranjene v repozitoriju digna |

!!! warning "Ustvarite lasten ključ in zaščitite config.toml"

    Zgoraj prikazana vrednost je nadomestna vrednost, ne delujoč ključ. Preden digna prvič zaženete, izvedite `./digna crypt gen-key` in nadomestno vrednost zamenjajte s ključem, ki ga ukaz izpiše. Ključ nastavite samo enkrat: če ga pozneje spremenite, postanejo vse skrivnosti, ki so že shranjene v repozitoriju, neberljive. Če vaša namestitev že teče s ključem, ta ključ obdržite.

    Prav ključ dešifrira občutljive vrednosti v vašem repozitoriju. Dostop do `config.toml` omejite na račun, pod katerim teče digna, datoteko hranite zunaj sistema za nadzor različic in deljenih diskov ter jo izključite iz vsake varnostne kopije, ki je shranjena manj varno kot repozitorij sam.

#### Sekcija [logging]

Ta sekcija konfigurira vedenje beleženja:

```toml
[logging]
digna_LOGGING_MODE = "INFO"
digna_LOGGING_BACKUP_COUNT = 10
```

| Parameter | Vrednost | Opombe |
|---|---|---|
| `digna_LOGGING_MODE` | `INFO` ali `DEBUG` | `INFO` za produkcijo, `DEBUG` za odpravljanje težav |
| `digna_LOGGING_BACKUP_COUNT` | `10` | Število dnevnih varnostnih kopij dnevnikov za hranjenje |

---

### Korak 2: Preverjanje Konfiguracije

Pred inicializacijo repozitorija preverite, ali je `config.toml` popoln in pravilno sestavljen. V namestitvenem imeniku digna zaženite:

```bash
digna config check
```

Vsaka sekcija se preveri posebej, tako da posamezna napaka ne prikrije stanja ostalih:

```text
Configuration validation report (source: config.toml):
 - App config: OK
 - Repository config: OK
 - Base config: OK
 - Logging config: OK
 - Encryption config: OK
 - OIDC config(s): OK

Overall: OK
```

Odpravite vse, kar je javljeno kot FAILED, in pred nadaljevanjem ukaz poženite znova. Celoten seznam možnosti najdete v [referenci CLI](../../../cli/Command_Line_Interface_202606.md).

### Korak 3: Inicializirajte repozitorij

1. Odprite **Terminal**
2. Pojdite v imenik namestitve digna (kjer sta `config.toml` in izvršljiva datoteka `digna`)
3. Zaženite test povezave:

```bash
cd /opt/digna
./digna repo check
```

Videli boste potrditev, da je povezava vzpostavljena (sam repozitorij še ni inicializiran).

!!! note "Opomba"

    Na macOS‑u ukazi v trenutnem imeniku niso v vašem PATH, zato se izvršljiva datoteka kliče kot `./digna` namesto `digna`. Če želite krajšo obliko uporabljati povsod, dodajte imenik namestitve v PATH:

    ```bash
    echo 'export PATH="/opt/digna:$PATH"' >> ~/.zshrc
    source ~/.zshrc
    ```

### Korak 4: Namestite shemo repozitorija

V istem imeniku zaženite:

```bash
./digna repo install
```

Ta ukaz namesti potrebne tabele in shemo v vašo PostgreSQL bazo podatkov.

### Korak 5: Ustvarite skrbniškega uporabnika

1. Odprite **novo** okno Terminala
2. Pojdite v imenik namestitve digna
3. Zaženite naslednji ukaz za ustvarjanje skrbniškega uporabnika:

```bash
./digna user add <email> <password> "<display_name>" --admin
```

**Primer:**

```bash
./digna user add admin@example.com 'AdminPassword123!' "Admin User" --admin
```

S tem se ustvari uporabnik z e-poštnim naslovom `admin@example.com` in polnimi skrbniškimi pravicami.

!!! tip "Namig"

    Geslo zavijte v enojne navednice. `zsh` obravnava znake kot `!`, `$` in `*` posebej, zato nezavito geslo, ki jih vsebuje, ne bo poslano tako, kot ste ga vnesli.

!!! tip "Najboljša praksa"

    Uporabite močno geslo z mešanico velikih in malih črk, številk in posebnih znakov.

---

### Korak 6: Zaženite digna strežnik

V imeniku namestitve digna zaženite strežnik z:

```bash
./digna serve --address <host> --port <port>
```

**Parametri:**
- `--address` — ime gostitelja/IP strežnika
- `--port` — pristanišče strežnika

Videli boste začetna sporočila, ki potrjujejo zagon strežnika:

```
INFO:     Started server process [1234]
INFO:     Waiting for application startup.
INFO:     Application startup complete
INFO:     Uvicorn running on http://localhost:8082
```

!!! tip "Namig"

    Ob prvem zagonu strežnika vas lahko macOS vpraša, ali želite, da aplikacija sprejema dohodne omrežne povezave. Kliknite **Allow**, sicer nadzorna plošča ne bo mogla doseči backend‑a.

!!! note "Strežnik zaseda terminal"

    `serve` teče v ospredju in deluje, dokler ga ne ustavite s ++ctrl+c++. Pustite ga teči, dokler ne dokončate namestitve; če naj se namesto tega samodejno zaganja ob zagonu sistema, glejte [Zagon digna kot Storitve v Ozadju](#running-digna-as-a-background-service).

## Konfiguracija nadzorne plošče {: #dashboard-configuration }

### Korak 1: Razmestitev nadzorne plošče na spletni strežnik

Nadzorna plošča digna prebere svojo konfiguracijo iz datoteke `dashboard/dashboard_config.toml`. Ta datoteka ni priložena namestitvi — ustvarite jo v imeniku `dashboard/` poleg datotek nadzorne plošče.

Njena vsebina je opisana v razdelku [Enotna prijava (SSO)](../../../sso/overview.md), kjer je datoteka tudi potrebna: vsebuje možnosti prijave, ki jih ponuja nadzorna plošča, in pri večinstančnih nameščanjih povezavo na backend.

Izberite spletni strežnik in sledite ustreznim korakom za namestitev.

#### Razmestitev na nginx

Če ste sledili razdelku [nginx Setup](#nginx-setup), strežniški blok že kaže na vašo mapo `dashboard` in kopiranje ni potrebno.

1. **Potrdite pot**
   - Odprite `$(brew --prefix)/etc/nginx/servers/digna.conf`
   - Preverite, da `root` kaže na vašo razširjeno mapo `dashboard`

2. **Poskrbite, da je mapa berljiva**
   ```bash
   chmod -R a+rX /opt/digna/dashboard
   ```

3. **Ponovno naložite nginx**
   ```bash
   nginx -t
   brew services restart nginx
   ```

4. **Preizkus namestitve**
   - Odprite brskalnik
   - Pojdite na `http://localhost:8080` (ali vaš konfigurirani URL)
   - Videti bi morali prijavno stran digna nadzorne plošče

#### Razmestitev na Apache httpd

1. **Kopirajte nadzorno ploščo v Document Root**
   ```bash
   sudo cp -R /opt/digna/dashboard /Library/WebServer/Documents/digna
   ```

2. **Dodajte pravila za prepisovanje**

   Ustvarite `.htaccess` datoteko v razmestjeni mapi, da poti nadzorne plošče preživijo osvežitev brskalnika:

   ```bash
   sudo nano /Library/WebServer/Documents/digna/.htaccess
   ```

   Prilepite naslednje:

   ```apache
   RewriteEngine On
   RewriteBase /digna/

   # Serve existing files and directories as-is.
   RewriteCond %{REQUEST_FILENAME} -f [OR]
   RewriteCond %{REQUEST_FILENAME} -d
   RewriteRule ^ - [L]

   # Everything else falls back to the single-page application entry point.
   RewriteRule ^ index.html [L]
   ```

3. **Ponovno zaženite Apache**
   ```bash
   sudo apachectl restart
   ```

4. **Dostop do nadzorne plošče**
   - Odprite brskalnik
   - Pojdite na `http://localhost/digna`
   - Videli bi morali prijavno stran digna nadzorne plošče

---

## Zagon digna kot ozadnega servisa {: #running-digna-as-a-background-service }

### Zakaj zagnati digna kot storitev?

Zagon digna backend‑a kot ozadnega servisa zagotavlja, da se:

- začne samodejno ob zagonu sistema
- teče v ozadju brez odprtega Terminal okna
- samodejno ponovno zažene v primeru zrušitve
- upravlja preko `launchctl`, upravitelja storitev macOS

### Datoteke za upravljanje storitve

Vse potrebne datoteke so v imeniku namestitve digna v: `bin/`

Na voljo so naslednji shell skripti:

- `install_service.sh` — registrira digna pri launchd
- `uninstall_service.sh` — odstrani registracijo storitve
- `start_service.sh` — zažene registrirano storitev
- `stop_service.sh` — ustavi tekočo storitev

!!! warning "Zahteva skrbniške pravice"

    Vse skripte je treba izvajati z `sudo`, ker registracija storitve, ki se zažene ob zagonu, zapisuje v `/Library/LaunchDaemons`.

### Naredite skripte izvršljive

Pri razširitvi morda izvršljiv bit ni ohranjen. Pred prvo uporabo:

```bash
cd /opt/digna/bin
chmod +x *.sh
```

### Namestitev storitve

1. **Odprite Terminal**

2. **Pojdite v mapo bin**
   ```bash
   cd /opt/digna/bin
   ```

3. **Zaženite namestitveni skript**
   ```bash
   sudo ./install_service.sh
   ```

digna strežnik je zdaj registriran pri launchd z omogočenim **samodejnim zagonom**. Storitve se ne zažene neposredno — naslednji razdelek prikazuje, kako jo zagnati.

### Zagon in ustavitev storitve

#### Za zagon storitve

1. Odprite Terminal
2. Pojdite v `/opt/digna/bin`
3. Zaženite:
   ```bash
   sudo ./start_service.sh
   ```

#### Zaustavitev storitve

1. Odprite Terminal
2. Pojdite v `/opt/digna/bin`
3. Zaženite:
   ```bash
   sudo ./stop_service.sh
   ```

!!! tip "Namig"

    Pred posodobitvijo datotek aplikacije vedno ustavite storitev.

### Preverjanje storitve

Za potrditev, da je storitev registrirana in teče:

```bash
sudo launchctl list | grep digna
```

Vrstica, ki se začne s procesnim ID‑jem, pomeni, da storitev teče. `-` v prvem stolpcu pomeni, da je registrirana, a ustavljena.

### Premik storitve v nov imenik

launchd shrani absolutno pot do izvršljive datoteke, zato premestitev namestitve zahteva ponovno registracijo storitve:

1. **Odstranite obstoječo storitev**
   ```bash
   cd /old/path/digna/bin
   sudo ./uninstall_service.sh
   ```

2. **Premaknite aplikacijske datoteke**
   ```bash
   sudo mv /old/path/digna /new/path/digna
   ```

3. **Ponovno namestite storitev**
   ```bash
   cd /new/path/digna/bin
   sudo ./install_service.sh
   ```

4. **Zaženite storitev**
   ```bash
   sudo ./start_service.sh
   ```

### Odstranitev storitve

1. **Ustavite tekočo storitev**
   ```bash
   cd /opt/digna/bin
   sudo ./stop_service.sh
   ```

2. **Odstranite storitev**
   ```bash
   sudo ./uninstall_service.sh
   ```

digna strežnik je sedaj odregistriran pri launchd.

---

## Nadgradnja na novo izdajo {: #upgrading-to-a-new-release }

### Pred nadgradnjo

**Najprej Preverite Vse Podatkovne Povezave**

Od izdaje 2026.06 digna do vsake izvorne tehnologije dostopa prek **ODBC**. Prejšnje izdaje so ponujale izbiro med gonilnikom za posamezno tehnologijo in ODBC, izbrano s stikalom **Use ODBC**. Ekipa digna se je odločila graditi izključno na ODBC, ker en sam standardni vmesnik ponuja več kot nabor gonilnikov po meri:

- **Preverjanje pristnosti** — preverjanje pristnosti je del ODBC, zato lahko povezava uporabi vse, kar podpira njen gonilnik: gesla, žetone in PAT-e, Kerberos in Active Directory, MFA in enotno prijavo prek brskalnika, identitete v oblaku, odjemalčka potrdila in TLS. Nove metode pridejo s posodobitvijo gonilnika, namesto da bi čakali na izdajo digna.
- **Gonilniki, ki jih vzdržujejo proizvajalci podatkovnih baz** — proizvajalčev lastni gonilnik sledi novim različicam strežnika in varnostnim popravkom, vi pa ga lahko posodabljate po svojem urniku, neodvisno od digna.
- **En sam način nastavljanja vsega** — vsaka tehnologija je seznam lastnosti ključ/vrednost, z istim vmesnikom, istim šifriranjem občutljivih vrednosti in istim odpravljanjem težav, namesto drugačnega nabora polj za vsak vir.
- **Nastavljanje in doseg** — možnosti gonilnika, kot so časovne omejitve, nastavitve TLS, posredniški strežniki in velikosti prenosa, so na voljo za vsak vir, priključiti pa je mogoče vsako tehnologijo s skladnim gonilnikom ODBC, tudi takšno, za katero digna ne objavlja lastnega vodnika.

V praksi to pomeni, da stikala **Use ODBC** ter ločenih polj za gostitelja, vrata, bazo, uporabnika in geslo ni več. **Vsako povezavo, ki še ne uporablja ODBC, je treba preklopiti na ODBC** — samodejne pretvorbe ni, zato to načrtujte pred nadgradnjo:

1. Preglejte vsako podatkovno povezavo, opredeljeno v vaši namestitvi, in si zapišite tiste, ki še ne uporabljajo ODBC — vsako od njih bo treba znova nastaviti.
2. Na gostitelja digna namestite ustrezen gonilnik ODBC — povezave se odpirajo s strežnika, na katerem teče zaledje digna, in ne iz brskalnika. Glejte [Namestitev Gonilnika ODBC na Gostitelja digna](../../../databases/overview.md#install-the-driver).
3. Za vsako prizadeto povezavo pripravite lastnosti ODBC. [Vodniki po tehnologijah](../../../databases/overview.md#technology-guides) za vsak vir navajajo preizkušen nabor lastnosti.

Po nadgradnji vsako prizadeto povezavo preklopite na ODBC in jo preizkusite z nadzorne plošče — glejte [Ustvarjanje Podatkovne Povezave](../../../databases/overview.md#create-a-database-connection) in [Preizkušanje Povezave](../../../databases/overview.md#testing-a-connection).

!!! warning "Povezave Databricks Legacy"

    Konektor Databricks Legacy je bil v tej izdaji odstranjen. Te povezave preselite na konektor [Databricks](../../../databases/databricks_connector_guide.md).

**Obvezno ustvarite varnostno kopijo digna repozitorija**

Pred nadgradnjo digna varnostno kopirajte vaš repozitorij (PostgreSQL), da se zaščitite pred izgubo podatkov.
Varnostna kopija omogoča obnovitev, če pride pri nadgradnji do nepričakovanih težav.

Za ustvarjanje varnostne kopije iz Terminala:

```bash
pg_dump -h localhost -p 5432 -U digna_user -n dignarepo postgres > digna_repo_backup.sql
```

### Postopek nadgradnje

#### Korak 1: Ustavite digna storitev

Če digna teče kot ozadna storitev, jo najprej ustavite:

```bash
cd /opt/digna/bin
sudo ./stop_service.sh
```

Če digna teče v ospredju, pritisnite `Ctrl + C` v Terminal oknu, kjer teče.

#### Korak 2: Varnostna Kopija Trenutne Namestitve

V namestitvenem imeniku digna preimenujte mape trenutne namestitve, da bo novo izdajo mogoče namestiti ob njih:

```bash
cd /opt/digna
mv dignabackend dignabackend_old
```
```bash
mv dignacli dignacli_old
```
```bash
mv dashboard dashboard_old
```

!!! info "dignabackend in dignacli nista več v uporabi"

    Od izdaje 2026.06 `dignabackend` in `dignacli` nadomešča ena sama izvršljiva datoteka `digna`, ki združuje zaledje in CLI. Mapi `dignabackend_old` in `dignacli_old` obdržite le, dokler ne preverite nadgradnje — nato ju lahko obe izbrišete. Mapo `dashboard_old` obdržite, dokler iz nje ne obnovite svojih konfiguracijskih datotek (glejte korak 4).

#### Korak 3: Razširite in razmestite novo različico

1. Razširite nov namestitveni ZIP paket digna
2. Kopirajte nov izvršljiv `digna` in mapo `dashboard` v imenik namestitve
3. Obnovite izvršljivi bit in po potrebi odstranite atribut karantene:

```bash
chmod +x /opt/digna/digna
xattr -dr com.apple.quarantine /opt/digna
```

!!! warning "Pomembno"

    Niti `config.toml` niti `dashboard/dashboard_config.toml` nista **nikoli** vključena v
    namestitveni ZIP — ekipa digna nobene od teh datotek nikoli ne dostavi. Nadgradnja vaše obstoječe
    konfiguracije zato ne spremeni, kopije v preimenovanih mapah `*_old` pa so edine, ki jih imate.

#### Korak 4: Obnovite konfiguracijske datoteke

```bash
cp dashboard_old/dashboard_config.toml dashboard/dashboard_config.toml
```

!!! warning "Izdaja 2026.06 spreminja config.toml"

    Tri nastavitve so nove in obvezne, dve pa nista več v uporabi. `config.toml`, prenešen iz prejšnje izdaje, novih nastavitev ne vsebuje in digna se ne bo zagnal, dokler manjkajo. V obstoječi `config.toml` dodajte naslednje:

    ```toml
    [base]
    DIGNA_SCHEDULER_MAX_DELAY = 100
    DIGNA_CLEANUP_TIME = "12:00"

    [encryption]
    DIGNA_ENCRYPTION_KEY = 'REPLACE_WITH_KEY_FROM_digna_crypt_gen-key'
    ```

    Dva ključa `[base]` dodajte v svojo obstoječo sekcijo `[base]`, sekcijo `[encryption]` pa dodajte kot novo in v njej nadomestno vrednost zamenjajte s ključem, ustvarjenim z ukazom `./digna crypt gen-key`. Nato iz `[app]` odstranite nastavitvi, ki nista več v uporabi, **`digna_APP_HOST`** in **`digna_APP_PORT`** — naslov in vrata strežnik zdaj dobi iz `digna serve`.

    Kaj počne posamezna nastavitev, je opisano v razdelku [Konfiguracija Zaledja](#backend-configuration).

!!! warning "Enotna Prijava: Oblika [oidc_clients] se je Spremenila"

    Izdaja 2026.06 nadomesti polje tabel z eno tabelo na ponudnika, poimenovano po ključu ponudnika. `DIGNA_OIDC_KEY` odpade — ključ je zdaj del glave razdelka.

    Prej:

    ```toml
    [[oidc_clients]]
    DIGNA_OIDC_KEY = 'microsoft'
    DIGNA_OIDC_CLIENT_ID = '<client_id>'
    DIGNA_OIDC_CLIENT_SECRET = '<client_secret>'
    DIGNA_OIDC_REDIRECT_URI = 'http://localhost:3000/oidc/callback'
    DIGNA_OIDC_CONFIGURATION_URL = 'https://login.microsoftonline.com/<tenant_id>/v2.0/.well-known/openid-configuration'
    ```

    Potem:

    ```toml
    [oidc_clients.microsoft]
    DIGNA_OIDC_CLIENT_ID = '<client_id>'
    DIGNA_OIDC_CLIENT_SECRET = '<client_secret>'
    DIGNA_OIDC_REDIRECT_URI = 'http://localhost:3000/oidc/callback'
    DIGNA_OIDC_CONFIGURATION_URL = 'https://login.microsoftonline.com/<tenant_id>/v2.0/.well-known/openid-configuration'
    ```

    Razdelek ponovite za vsakega ponudnika in vsak ključ ohranite enak vrednosti `key` v datoteki `dashboard_config.toml`. `digna config check` javi `oidc_clients` kot FAILED, dokler stara oblika ostaja. Prizadete so le namestitve, ki uporabljajo enotno prijavo.

#### Korak 5: Ponovno naložite spletni strežnik

Nadzorna plošča je nabor statičnih datotek, zato vaš spletni strežnik — in brskalnik — morda še vedno
streže prejšnjo različico. Ponovno naložite ali znova zaženite spletni strežnik, ki gosti mapo `dashboard`,
nato pa stran osvežite s trdim osveževanjem (++cmd+shift+r++).

#### Korak 6: Preverjanje Konfiguracije

Preden se dotaknete repozitorija, potrdite, da je posodobljeni `config.toml` popoln:

```bash
./digna config check
```

Vsaka sekcija mora javiti OK. Odpravite vse, kar je javljeno kot FAILED, in pred nadaljevanjem ukaz poženite znova.

#### Korak 7: Zamenjajte licenčno datoteko

Vsaka izdaja je licencirana ločeno. Datoteko `license.toml`, ki vam jo je ekipa digna posredovala za
to izdajo, kopirajte v imenik namestitve in z njo zamenjajte staro:

```bash
cp /path/to/new/license.toml /opt/digna/license.toml
```

!!! warning "Ne obdržite prejšnje licence"

    Datoteka `license.toml`, izdana za prejšnjo izdajo, ne velja za to, in vsak ukaz, ki preverja
    licenco — `user`, `inspection`, `repo` — se prekine, še preden se dotakne repozitorija, če
    preverjanje ne uspe. Preden nadaljujete, jo preverite:

    ```bash
    ./digna license check
    ```

#### Korak 8: Nadgradite shemo repozitorija

Pojdite v imenik namestitve digna in zaženite:

```bash
cd /opt/digna
./digna repo upgrade
```

To posodobi PostgreSQL shemo na najnovejšo različico ob ohranitvi vseh obstoječih podatkov.

#### Korak 9: Ponovni zagon storitev

Če tečete kot ozadna storitev:

```bash
cd /opt/digna/bin
sudo ./start_service.sh
```

Če tečete ročno, ponovno zaženite strežnik:

```bash
cd /opt/digna
./digna serve --address <address> --port <port>
```

Če uporabljate nginx ali Apache, ponovno zaženite ustrezen spletni strežnik:

```bash
brew services restart nginx
```
```bash
sudo apachectl restart
```

#### Korak 10: Preverite nadgradnjo

1. Dostopajte do digna nadzorne plošče
2. Preverite, ali se vmesnik naloži pravilno
3. Preverite dnevniške datoteke strežnika za morebitne napake
4. Vsako povezavo, ki ODBC še ni uporabljala, preklopite na ODBC, nato preizkusite vse povezave — glejte [Preizkušanje Povezave](../../../databases/overview.md#testing-a-connection)