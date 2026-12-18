# iKSS – diegimo ir priežiūros instrukcija

iKSS – Informacinė kibernetinio saugumo sistema: kibernetinių įvykių ir incidentų registras su informacinių sistemų registru. Sistema diegiama organizacijos serveryje, veikia tik per https ir darbui interneto nereikalauja (išskyrus el. paštą, jei jis nustatomas).

Šioje instrukcijoje `/srv/ikss` – katalogas, kuriame sistema įdiegta. Visos komandos leidžiamos serveryje root teisėmis.

## 1. Ko reikia

- Linux serveris (x86_64) su systemd. Išbandyta su Debian 13.
- Serveryje įdiegti paketai (Debian 13 pavadinimai): `docker.io`, `docker-cli`, `docker-compose` (2 versija), `curl`. Išbandyta su Docker 26.1 ir docker compose 2.26. Kitose Linux distribucijose – atitinkami paketai (nebandyta). Kitos naudojamos komandos (`tar`, `gzip`, `sed`, `grep`, `base64`) yra kiekviename Linux. Diegimo skriptas visa tai patikrina pats ir praneša, ko trūksta.
- PHP, žiniatinklio serverio ir duomenų bazės diegti nereikia – jie yra versijos faile (žr. „6. Atnaujinimas → Kas ką atnaujina“).
- Atmintis: ne mažiau kaip 2 GB, rekomenduojama 4 GB. Įprastai visa sistema naudoja apie 0,3 GB; daugiausia – kai vienu metu dirba visi programos procesai (iki 5 žiniatinklio ir 2 foniniai, kiekvienas iki 256 MB) – apie 2 GB kartu su duomenų baze.
- Procesorius: 2 branduoliai.
- Root teisės diegimui.
- Laisvas https prievadas (įprastai 443). 80 prievado sistema nenaudoja.
- Serverio vardas, kuriuo sistema bus pasiekiama (pvz. `ikss.imone.lt`).
- Apie 3 GB laisvos vietos programai (vien versijos failas – apie 0,6 GB) ir vieta duomenims bei atsarginėms kopijoms. Viena kopija (nesuspausta) užima maždaug tiek, kiek šiame serveryje laikomi artefaktai, ir dar duomenų bazės išrašas; laikoma tiek kopijų, kiek nustatyta.

## 2. Ką gaunate

Kiekviena versija – du failai:

- `ikss-X.Y.Z.tar` – versijos failas (programa, vykdymo atvaizdai, diegimo skriptai);
- `ikss-X.Y.Z.tar.sha256` – kontrolinės sumos failas su parašu.

Versijos failo viduje: `install.sh`, `compose.yaml`, `bin/ikss` (pagalbinis skriptas), `bin/ikss-verify` (tikrintojas), `program/` (programos failai ir jų pasirašytas sumų sąrašas), `images.tar.gz`, ši instrukcija ir licencija.

## 3. Diegimas

1. Abu failus nukopijuokite į serverį ir išpakuokite:

       tar -xf ikss-X.Y.Z.tar
       cd ikss-X.Y.Z

2. Patikrinkite, kad versijos failas pasirašytas ir nepakeistas:

       bin/ikss-verify -file ../ikss-X.Y.Z.tar

   Turi parodyti „TINKA“. Jei rodo „NETINKA“ – nediekite.

3. Paleiskite diegimą:

       sudo ./install.sh

   Skriptas pirma paklaus kalbos (lt arba en), tada:
   - **kur dėti atsargines kopijas** – katalogas serveryje arba „Enter“ (tada kopijos bus Docker tome). Įrašytą katalogą skriptas iškart patikrina: ar jis yra ir ar į jį gali rašyti programa;
   - **serverio vardo**;
   - **https prievado** („Enter“ – 443);
   - **pirmo administratoriaus** el. pašto, vardo ir slaptažodžio.

   Raktus, slaptažodžius ir katalogus skriptas sukuria pats. Diegti į kitą katalogą: `sudo ./install.sh --dir /kitas/katalogas`.

4. Pabaigoje skriptas **vieną kartą** parodo **artefaktų pagrindinį raktą**. Užsirašykite jį ir laikykite atskirai nuo serverio ir nuo atsarginių kopijų. Be jo neįmanoma nei perskaityti artefaktų, nei atkurti atsarginės kopijos, nei įvykdyti „Ištrinti viską“.

5. Atidarykite sistemą naršyklėje nurodytu adresu. Pirmą kartą prisijungiant reikės susieti TOTP programėlę.

### Po diegimo

- **HTTPS sertifikatas.** Iš pradžių sistema veikia su savo pasirašytu sertifikatu, todėl naršyklė rodo įspėjimą. Savo sertifikatą įkelkite puslapyje „Nustatymai → HTTPS sertifikatas“.
- **Adresai.** Sistema atsako tik diegiant nurodytu serverio vardu; kitokiu vardu ar IP adresu atėjusi užklausa atmetama. Jei sistemą reikia pasiekti ir kitu vardu ar IP adresu, įrašykite jį „Nustatymai → Bendri → Papildomi adresai, kuriais sistema atsako“. Kai nustatymų puslapio pasiekti nepavyksta (pavyzdžiui, iki atnaujinimo jungdavotės IP adresu), tą patį padaro komanda serveryje: `cd /srv/ikss && sudo docker compose exec app php artisan ikss:hosts --add 10.0.0.5`. Be parametrų ji parodo, kas leidžiama dabar.
- **Sesijos trukmė.** „Nustatymai → Bendri“: atjungimas po neveiklos (15–120 min.) ir ilgiausia sesijos trukmė nuo prisijungimo (4–24 val.).
- **Numeracija.** Kol nenustatyta „Nustatymai → Numeracija“, registruoti įvykių ir incidentų negalima.
- **Paštas.** Kol nenustatyta „Nustatymai → Pašto dėžutė“, sistema laiškų nei ima, nei siunčia. Microsoft 365 dėžutės prijungimas – 10 skyriuje.
- **Tikrintojas.** Puslapyje „Nustatymai → Vientisumo patikra“ atsisiųskite tikrintojo rinkinį ir laikykite jį ne šiame serveryje (žr. 7 skyrių).

## 4. Kas kur yra serveryje

| Vieta | Kas |
|---|---|
| `/srv/ikss/current` | dabar naudojami programos failai (nuoroda į `versions/X.Y.Z`); konteineriams prijungti tik skaitymui |
| `/srv/ikss/versions/` | dabartinė ir ankstesnė versija |
| `/srv/ikss/.env` | nustatymai su slaptažodžiais; skaityti gali tik root |
| `/srv/ikss/secrets/artifacts.key` | artefaktų pagrindinis raktas |
| `/srv/ikss/bin/ikss` | pagalbinis skriptas (atnaujinimas, atkūrimas, kopijų vieta) |
| `/srv/ikss/update.log` | atnaujinimų žurnalas |
| Docker tomai | duomenų bazė, artefaktai, programos žurnalai, atsarginės kopijos (jei nepasirinkta kita vieta) |

Būklė: `sudo /srv/ikss/bin/ikss status`.

### Kas šifruojama

- Užšifruota: artefaktai (prisegti failai ir gautų laiškų kopijos) – pagrindiniu raktu; atsarginės kopijos failas – visas; pašto, S3 ir Microsoft 365 slaptažodžiai bei raktai, naudotojų TOTP raktai ir sesijos – programos raktu. Naudotojų slaptažodžiai saugomi tik kaip maišos.
- Neužšifruota: visa kita duomenų bazėje – įvykiai ir incidentai, veiksmų ir laiškų tekstai, sistemų ir serverių registras, audito žurnalas. Kitaip neveiktų paieška, filtrai ir ataskaitos.
- Rekomenduojame šifruoti visą serverio diską (operacinės sistemos priemonėmis, pvz. LUKS): tada pavogus ar išmetus diską neperskaitoma ir duomenų bazė. Tai serverio nustatymas, iKSS jo nekeičia ir netikrina.

## 5. Atsarginės kopijos

- Sistema kopiją daro automatiškai kartą per parą. Kada ją daryti ir kiek naujausių kopijų laikyti, nustatoma puslapio „Nustatymai“ → „Atsarginės kopijos“ kortelėje „Tvarkaraštis“ (mygtukas „Redaguoti“). Kopiją bet kada galima padaryti ir mygtuku „Daryti kopiją dabar“ puslapyje „Atsarginės kopijos“.
- Kopija – vienas užšifruotas failas: duomenų bazė, šiame serveryje laikomi artefaktai, programos raktas ir jūsų įkeltas HTTPS sertifikatas.
- Kopija užšifruota pagrindiniu raktu, o pats raktas į kopiją nededamas.
- Nepavykus padaryti kopijos, administratoriai gauna laišką ir įspėjimą sistemoje.
- Kopijas verta reguliariai nusikelti į kitą vietą (puslapyje jas galima atsisiųsti; failas lieka užšifruotas) arba įjungti siuntimą į S3 saugyklą.
- Laisvos vietos kopijų kataloge sumažėjus tiek, kad kita kopija gali nebetilpti, administratoriai mato įspėjimą. Tada sumažinkite laikomų kopijų skaičių arba padidinkite vietą.

### Kopijos į S3 saugyklą

Kopijos dublikatą sistema gali pati nusiųsti į S3 suderinamą saugyklą (kitą įrenginį). Kopija šiame serveryje lieka.

1. „Nustatymai“, skyrius „S3 saugyklos“: įrašykite S3 serverį (adresas, regionas, talpykla, prieigos ir slaptasis raktai). Įrašius ryšys patikrinamas iškart; vėliau – mygtuku „Tikrinti ryšį“. Serverių galima įrašyti kelis.
2. „Nustatymai“ → „Atsarginės kopijos“, kortelė „Tvarkaraštis“: paspauskite „Redaguoti“, lauke „S3 saugykla kopijų dublikatams“ pasirinkite serverį ir nurodykite, kiek naujausių kopijų ten laikyti (skaičius atskiras nuo laikomų serveryje). Kopijos dedamos į talpyklos aplanką `backups`.

Artefaktams S3 serveris pasirenkamas atskirai – skyriuje „Artefaktai“. Tai gali būti tas pats serveris arba kitas.

Nepavykus nusiųsti kopija serveryje lieka gera, o administratoriai gauna laišką ir įspėjimą. Puslapyje „Atsarginės kopijos“ prie kiekvienos kopijos matyti, ar ji yra S3 saugykloje.

### Saugyklos keitimas vėliau

- **Kopijų S3 serveris.** Kortelėje „Tvarkaraštis“ paspaudus „Redaguoti“, prie serverio pasirinkimo yra varnelė „Pakeitus serverį nusiųsti į jį ir jau padarytas kopijas“: nusiunčiamos šiame serveryje esančios kopijos (čia jos lieka) ir perkeliamos kopijos iš ankstesnio S3 serverio (eiga – puslapyje „Atsarginės kopijos“). Nepažymėjus arba pasirinkus „Nesiųsti“ kopijos lieka senajame serveryje; puslapis ir įspėjimai apie jas primena, kol jas perkeliate arba ištrinate.
- **Artefaktų saugykla.** Skyriuje „Artefaktai“ paspaudus „Redaguoti“, prie „Naujų failų saugykla“ yra varnelė „Pakeitus saugyklą perkelti į ją ir jau įkeltus failus“. Nepažymėjus seni failai lieka ankstesnėje saugykloje ir toliau veikia; perkelti juos galima ir vėliau to paties puslapio dalyje „Failai saugyklose“. Perkėlimas vyksta fone, eiga matoma puslapyje, nutrūkęs tęsiamas pats. Po perkėlimo padarykite naują atsarginę kopiją.

### SVARBU: artefaktai S3 saugykloje į kopiją neįeina

Jei nustatymuose artefaktų saugykla – S3, tie failai į atsarginę kopiją **neįeina**: kopijoje lieka tik įrašai apie juos. Jų kopijomis turite pasirūpinti pačioje S3 saugykloje. Praradus S3 saugyklą tų failų iš iKSS kopijos atkurti nepavyks. Kiek tokių artefaktų yra, rodo puslapis „Atsarginės kopijos“.

### Kopijų vietos keitimas

    sudo /srv/ikss/bin/ikss backup-dir /naujas/katalogas

Komanda patikrina naują vietą, perkelia jau padarytas kopijas (tuo metu foninės užduotys sustabdomos, kad neatsirastų nauja kopija senoje vietoje) ir perleidžia sistemą. Jei į katalogą programa rašyti negali, komanda pasako, kokią teisę suteikti. Kelyje gali būti tik lotyniškos raidės, skaitmenys ir ženklai `.`, `_`, `-`, `/`.

### Atkūrimas

    sudo /srv/ikss/bin/ikss restore

parodo kopijų sąrašą, o

    sudo /srv/ikss/bin/ikss restore ikss-20261128-020000Z.ikssbak

atkuria. Prieš ką nors keisdama komanda visą kopiją patikrina: jei failas sugadintas arba užšifruotas kitu pagrindiniu raktu, niekas nepakeičiama. Komanda paprašo patvirtinimo – atsakykite `taip`. Atkūrimo metu sistema naršyklėje nepasiekiama (žiniatinklio serveris ir foninės užduotys sustabdomi, kol duomenys įkeliami) ir po jo pasileidžia pati. Po atkūrimo visiems vartotojams reikės prisijungti iš naujo.

Jei atkūrimas nutrūko (pavyzdžiui, persikrovė serveris), sistema lieka nepasiekiama naršyklėje – paleiskite tą pačią komandą dar kartą.

### Atkūrimas naujame serveryje

1. Įdiekite tą pačią arba naujesnę versiją (3 skyrius).
2. Vietoj naujai sukurto pagrindinio rakto įrašykite senąjį:

       echo 'SENASIS_RAKTAS' | sudo tee /srv/ikss/secrets/artifacts.key >/dev/null

3. Kopijos failą nukopijuokite į kopijų vietą (jei kopijos Docker tome – pirma nustatykite katalogą komanda `backup-dir`). Jei kopija yra S3 saugykloje, vietoj to į `/srv/ikss/.env` įrašykite to S3 serverio duomenis (`IKSS_S3_ENDPOINT`, `IKSS_S3_REGION`, `IKSS_S3_BUCKET`, `IKSS_S3_KEY`, `IKSS_S3_SECRET`; jei saugykla reikalauja talpyklos vardo adreso pradžioje – dar `IKSS_S3_PATH_STYLE=false`) ir perleiskite sistemą – komanda kopiją parsisiųs pati. Tuščiame serveryje nustatymų dar nėra, todėl čia duomenys nurodomi faile; po atkūrimo serverių sąrašas grįžta iš kopijos.
4. Paleiskite `sudo /srv/ikss/bin/ikss restore FAILO_VARDAS`. Sugadinta kopija atmetama dar nieko nepakeitus; jei duomenų bazės įkelti nepavyksta, grąžinami ankstesni duomenys ir komanda tai pasako.

## 6. Atnaujinimas

### Kas ką atnaujina

iKSS veikia Docker konteineriuose. Atnaujinimas dalijasi į dvi dalis:

- **Serveris** – operacinė sistema, Docker, docker compose, curl ir kiti serverio paketai. Juos atnaujina organizacijos administratorius įprastu būdu (pvz. `sudo apt update && sudo apt upgrade`), kaip ir kitus serverius. iKSS jų neatnaujina.
- **Viskas, kas veikia konteineriuose**, yra versijos faile ir atnaujinama tik įdiegus naują iKSS versiją:
  - PHP 8.4 (FPM) su plėtiniais pdo_mysql, intl, zip, gd, bcmath, opcache, pcntl, exif;
  - nginx 1.30 (Alpine Linux) – žiniatinklio serveris;
  - MariaDB 11.4 – duomenų bazė;
  - Laravel 13 ir kitos programos bibliotekos (dompdf, webklex/php-imap, zbateson/mail-mime-parser, pragmarx/google2fa, bacon/bacon-qr-code, league/flysystem-aws-s3-v3).

PHP, nginx ar MariaDB atskirai diegti ar atnaujinti nereikia: sistema naudoja tik savo atvaizdus. Jų saugumo pataisos ateina su naujomis iKSS versijomis, todėl naujas versijas diekite. Pasikeitus MariaDB versijai, duomenų bazė atnaujinama automatiškai. Po sėkmingo atnaujinimo serveryje lieka tik dabartinės ir ankstesnės versijos failai bei atvaizdai – senesnius atnaujinimo skriptas pašalina pats.

Kokios versijos įdiegtos dabar:

    cd /srv/ikss
    sudo docker compose exec app php -v
    sudo docker compose exec web nginx -v
    sudo docker compose exec db mariadb --version

### Per programą

1. Puslapyje „Nustatymai → Vientisumo patikra“ įsitikinkite, kad paskutinė patikra švari (kitaip atnaujinti neleidžiama).
2. Puslapyje „Nustatymai → Atnaujinimas“ įkelkite abu failus: versijos failą ir kontrolinės sumos failą. Failai patikrinami iškart, dar nesiunčiant: kontrolinės sumos failas turi būti su suma ir parašu, o versijos failo vardas – toks, koks įrašytas kontrolinės sumos faile (pvz. `ikss-1.2.3.tar`; pervadinto failo sistema nepriima). Versijos failas siunčiamas dalimis: nutrūkus ryšiui įkėlimas pats tęsiamas nuo tos vietos, kur sustojo. Jei ryšys neatsistato, atsiranda mygtukas „Tęsti“. Uždarius ar perkrovus puslapį pasirinkite tuos pačius failus – įkėlimas bus tęsiamas. Netęsiamas įkėlimas po paros ištrinamas.
3. Programa patikrina sumą ir parašą. Tada pagalbinis skriptas serveryje parašą patikrina dar kartą, patikrina įdiegtų failų vientisumą, padaro atsarginę kopiją ir įdiegia naują versiją.
4. Puslapis rodo eigą: failo įkėlimą (MB ir procentais) ir atnaujinimo žingsnius – parašas ir kontrolinė suma, atsarginė kopija, komponentai, konteineriai, duomenų bazė, patikra. Sistema kelioms minutėms nutrūksta – tada puslapis rodo „Sistema perkraunama…“, tikrina pats ir pabaigoje parodo rezultatą. Puslapio perkrauti nereikia.

Jei nauja versija nepasileidžia, skriptas pats grąžina ankstesnę versiją ir duomenis iš ką tik padarytos kopijos.

Jei serveris persikrauna vidury atnaujinimo, jam vėl pasileidus skriptas pats sutvarko, kas liko pusiau: jei sistema dar nebuvo perjungta – palieka ankstesnę versiją, jei jau buvo perjungiama – grąžina ankstesnę versiją ir duomenis iš kopijos. Rezultatas matomas puslapyje „Atnaujinimas“; tada atnaujinimą galima pradėti iš naujo.

### Komanda serveryje

    sudo /srv/ikss/bin/ikss update ikss-X.Y.Z.tar

(kontrolinės sumos failas turi būti šalia). Eiga ta pati. Jei komanda pradėtas atnaujinimas nutrūko (serveris persikrovė), sutvarkykite jį komanda `sudo /srv/ikss/bin/ikss recover` ir atnaujinimą paleiskite iš naujo.

## 7. Vientisumo patikra

Patikra parodo, ar programos failai nepakeisti nesankcionuotai.

- **Serveryje** sistema patikrą daro automatiškai kartą per parą atskirame konteineryje be tinklo. Kada ją daryti, nustatoma puslapio „Nustatymai“ → „Vientisumo patikra“ kortelėje „Tvarkaraštis“ (mygtukas „Redaguoti“). Patikrinti bet kada galima mygtuku „Tikrinti dabar“ tame pačiame puslapyje: eiga rodoma čia pat, baigus puslapis atsinaujina pats. Radus pakeistų, trūkstamų ar nežinomų failų, administratoriai gauna laišką ir įspėjimą; sistema nestabdoma.
- **Iš kito kompiuterio** – nešiojamu tikrintoju (Linux, Windows, macOS): paleidus atsidaro langas, kuriame įrašomas serverio adresas, vartotojas ir slaptažodis. Katalogas serveryje – `/srv/ikss/current`.

Ribos, kurias reikia žinoti:

- tikrinami tik programos failai – ne duomenys ir ne operacinė sistema;
- patikra serveryje pagauna pakeitimus, padarytus įsilaužus per pačią programą. Nuo asmens su root teisėmis serveryje ji neapsaugo;
- tikrinant iš kito kompiuterio, tikrintojas failus skaito per patį serverį. Įsilaužėlis su root teisėmis gali padaryti, kad serveris rodytų originalius failus vietoj pakeistų, ir patikra parodys, kad viskas tvarkoje. Jei įtariate tokį įsilaužimą, tikrinkite ne veikiantį serverį, o jo disko kopiją:
  1. padarykite serverio disko kopiją (pvz. virtualios mašinos momentinę kopiją arba disko atvaizdą);
  2. prijunkite ją prie kito, patikimo kompiuterio;
  3. paleiskite tikrintoją su parametru `-dir`, nurodę programos katalogą toje kopijoje (`…/srv/ikss/current`), ir parametru `-manifest` – sumų sąrašu, kurį išsisaugojote po diegimo ar atnaujinimo.

## 8. Ištrinti viską

Puslapis „Nustatymai → Atsarginės kopijos → Ištrinti viską“. Ištrinama visa duomenų bazė ir visi artefaktai, lieka tuščias diegimas. Reikalingas pagrindinis raktas. Atsarginės kopijos ištrinamos tik pažymėjus atskirą varnelę. Po to pirmą administratorių sukurkite iš naujo:

    cd /srv/ikss && sudo docker compose exec app php artisan ikss:admin

## 9. Prarasta administratoriaus prieiga

Ta pati komanda atkuria esamo administratoriaus prieigą (naujas slaptažodis, TOTP susiejamas iš naujo):

    cd /srv/ikss && sudo docker compose exec app php artisan ikss:admin

## 10. Microsoft 365 pašto dėžutės prijungimas

Šis skyrius aprašo, kaip prijungti Exchange Online dėžutę (gavimo būdas „Microsoft 365 (Exchange Online)“). Tinka ir bendra (shared), ir paprasta dėžutė – žingsniai tie patys, nes iKSS jungiasi kaip Microsoft Entra užregistruota programa, o ne kaip dėžutės vartotojas. Bendrai dėžutei licencijos nereikia, ji neturi slaptažodžio ir prie jos niekas tiesiogiai nesijungia.

### Ko reikia

- Microsoft Entra: teisė registruoti programas (bent rolė „Application Developer“).
- Exchange Online: paskyra iš grupės „Organization Management“ (teisėms suteikti).
- iKSS: administratoriaus rolė.
- Iš iKSS serverio turi būti pasiekiami `login.microsoftonline.com` ir `graph.microsoft.com` (TCP 443).

**SVARBIAUSIA: programai teisių NEDUOKITE per Entra „API permissions“.** Ten duota `Mail.*` teisė galioja visoms organizacijos dėžutėms ir panaikina ribojimą vienai dėžutei (teisės sumuojasi). Teisės duodamos tik per Exchange (žingsnis C).

### A. Dėžutė

Exchange administravimo centre sukurkite bendrą dėžutę (pvz. `incidentai@imone.lt`), jei jos dar nėra. Naudokite dėžutę, skirtą tik pranešimams apie įvykius: kiekvienas į jos aplanką patekęs laiškas iKSS tampa nepatvirtintu įvykiu.

### B. Programa Microsoft Entra (`https://entra.microsoft.com`)

1. Entra ID → App registrations → New registration.
2. Name: `iKSS`; Supported account types: „Single tenant only“; Register.
3. Puslapyje „Overview“ nusikopijuokite **Application (client) ID** ir **Directory (tenant) ID**.
4. Certificates & secrets → New client secret → nusikopijuokite stulpelio **Value** reikšmę (ne „Secret ID“; ji rodoma tik vieną kartą). Raktas turi galiojimo pabaigą – jai atėjus iKSS dėžutės nebepasieks, kol nebus įrašytas naujas. Datą iKSS sužino pati (rodo skyriuje „Pašto dėžutė“), o likus mėnesiui įspėja administratorius įspėjimų ženkle ir laišku.
5. Entra ID → Enterprise apps → `iKSS` → nusikopijuokite **Object ID**. Jis kitoks nei „Object ID“ puslapyje „App registrations“ – žingsnyje C reikia būtent „Enterprise apps“ reikšmės.
6. „API permissions“ nieko nepridėkite.

### C. Teisės tik vienai dėžutei (Exchange Online PowerShell)

Prisijungimas iš Windows: PowerShell 7, modulis `ExchangeOnlineManagement`, tada `Connect-ExchangeOnline -UserPrincipalName admin@imone.lt`.

Prisijungimas iš macOS: įdiekite PowerShell 7 (`.pkg` iš `https://aka.ms/powershell-release`; `…-osx-arm64.pkg` – Apple Silicon, `…-osx-x64.pkg` – Intel; modulio 3.10 versijai reikia PowerShell 7.6 ir macOS 14 ar naujesnės). Tada programoje Terminal:

    pwsh
    Install-Module -Name ExchangeOnlineManagement -Scope CurrentUser
    Connect-ExchangeOnline -Device

`-Device` parodo kodą – jį įveskite `https://microsoft.com/devicelogin` ir prisijunkite administratoriaus paskyra. macOS paprastas `Connect-ExchangeOnline -UserPrincipalName …` gali nutrūkti su klaida `PlatformNotSupportedException` (nepavyksta atidaryti naršyklės) – tada naudokite `-Device`.

Komandose pakeiskite tris reikšmes: `<client ID>`, `<Enterprise apps Object ID>` ir dėžutės adresą.

    New-ServicePrincipal -AppId <client ID> -ObjectId <Enterprise apps Object ID> -DisplayName "iKSS"
    New-ManagementScope -Name "iKSS dezute" -RecipientRestrictionFilter "PrimarySmtpAddress -eq 'incidentai@imone.lt'"
    New-ManagementRoleAssignment -App <client ID> -Role "Application Mail.ReadWrite" -CustomResourceScope "iKSS dezute"
    New-ManagementRoleAssignment -App <client ID> -Role "Application Mail.Send" -CustomResourceScope "iKSS dezute"

- `Application Mail.ReadWrite` – laiškams skaityti ir žymėti skaitytais. Jei iKSS režimas bus „Tik skaityti (dėžutėje nieko nekeisti)“, pakanka `Application Mail.Read`.
- `Application Mail.Send` – visiems sistemos laiškams siųsti iš tos pačios dėžutės.

### D. Patikra

    Test-ServicePrincipalAuthorization -Identity <client ID> -Resource incidentai@imone.lt
    Test-ServicePrincipalAuthorization -Identity <client ID> -Resource <bet kuri kita dėžutė>
    Disconnect-ExchangeOnline

Pirmoje komandoje `InScope` turi būti `True` (abiem rolėms), antroje – `False`. Jei ir antroje `True`, programa mato ne tik savo dėžutę: patikrinkite filtrą ir ar Entra „API permissions“ nėra `Mail.*` teisių. Teisės įsigalioja per 30 min.–2 val.

### E. iKSS nustatymai („Nustatymai → Pašto dėžutė“)

Visi dėžutės nustatymai – vienoje kortelėje. Išsaugotos reikšmės rodomos tekstu; paspauskite „Redaguoti“ – atsiras laukai.

1. „Tikrinti pašto dėžutę“ – pažymėkite.
2. „Gavimo būdas“ – „Microsoft 365 (Exchange Online)“.
3. „Nuomotojo ID“ – Directory (tenant) ID; „Programos ID“ – Application (client) ID; „Programos raktas“ – client secret reikšmė „Value“ (saugoma užšifruota ir neberodoma; tuščias laukas vėliau reiškia „nekeisti“); „Dėžutės adresas“ – dėžutės el. pašto adresas.
4. „Aplankas“ – `Inbox` (gautieji, kad ir kokia dėžutės kalba). Kitas aplankas nurodomas pavadinimu, poaplankis – per „/“ (pvz. `Inbox/Incidentai`); tada patys pasirūpinkite, kad pranešimai ir pranešėjų atsakymai į jį patektų.
5. „Tikrinti kas kiek minučių“ (mažiausiai 5), „Ką daryti su perskaitytais laiškais“, „Imti laiškus, gautus nuo“ – įrašykite prijungimo laiką: senesni laiškai neimami, o atsukus datą atgal seni laiškai virs nepatvirtintais įvykiais.
6. Paspauskite mygtuką „Išsaugoti“. Tada ten pat – „Tikrinti ryšį su pašto dėžute“ (tikrinama pagal išsaugotus nustatymus; jei pažymėta „Tikrinti pašto dėžutę“, iškart patikrinama ir dėžutė – paimami nauji laiškai, atnaujinamas „Paskutinis tikrinimas“) ir „Išsiųsti bandomąjį laišką“ (jis ateina jūsų, prisijungusio administratoriaus, adresu – taip patikrinama teisė `Application Mail.Send`).
7. Tame pačiame puslapyje lauke „Priimančio pašto serverio vardas (tikrumo patikrai)“ įrašykite `mx.microsoft.com` – tokiu vardu Exchange Online pasirašo SPF, DKIM ir DMARC rezultatus gautuose laiškuose. Laukas privalomas, kai dėžutė tikrinama: be jo sistema nepatvirtina nė vieno siuntėjo. Lauką „Savi pašto domenai“ galite palikti tuščią – bus įrašytas dėžutės adreso domenas. Pastaba: Exchange Online laišką sistemai atiduoda perkoduotą, todėl pati sistema gali patikrinti tik pasirašytas laiško antraštes, o tekstą priėmimo metu patikrina Microsoft 365. Laiško puslapyje tai rodoma žyma „DKIM (iKSS): tinka antraštėms“; siuntėjas laikomas patvirtintu, kai Microsoft 365 įraše yra siuntėjo domeno „dkim=pass“ ir „dmarc=pass“.

Ką gali parodyti ryšio patikra:

- „Ryšys su pašto dėžute veikia. Laiškų aplanke: n.“ – viskas gerai. Pirmas tikras tikrinimas įvyksta per minutę, iki tol rodoma „dar netikrinta“.
- „programa neturi teisių šiai dėžutei“ – teisės nesuteiktos (žingsnis C) arba dar neįsigaliojo.
- „Microsoft nepriėmė nuomotojo ID, programos ID arba rakto“ – suklysta ID arba raktas neteisingas ar pasibaigęs.
- „tokios dėžutės nėra“ – suklysta adrese.
- „nepavyko pasiekti Microsoft serverių“ – serveris nepasiekia `login.microsoftonline.com` ar `graph.microsoft.com` (užkarda, tarpinis serveris).

### Ką verta žinoti

- Pasirinkus Microsoft 365, VISI sistemos laiškai siunčiami iš tos pačios dėžutės ir lieka jos „Sent Items“: laiškai pranešėjams, priminimai apie terminus, NKSC įspėjimai, laikini slaptažodžiai, pranešimai apie naujus laiškus. Atskiro SMTP nereikia.
- Siuntėjo vardą Exchange pakeičia dėžutės rodomu vardu (pvz. „Incidentai“). Gijos antraštės (In-Reply-To, References) ir Message-ID išlieka, todėl pranešėjų atsakymai prisijungia prie įvykio.
- Perjungus gavimo būdą (Microsoft 365 ↔ IMAP) ir išsaugojus, kito būdo prisijungimo duomenys iš iKSS ištrinami. Grįžtant juos reikia įvesti iš naujo, o rakto „Value“ Entra nebeparodo – tektų sukurti naują client secret.
- Rakto galiojimui baigiantis: Entra → App registrations → `iKSS` → Certificates & secrets → New client secret, naują „Value“ įrašykite skyriuje „Pašto dėžutė“ ir išsaugokite. Senąjį raktą ištrinkite, kai patikra rodo, kad ryšys veikia.

Microsoft dokumentacija: RBAC for Applications – `https://learn.microsoft.com/en-us/exchange/permissions-exo/application-rbac`; programos registravimas – `https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app`; prisijungimas prie Exchange Online PowerShell – `https://learn.microsoft.com/en-us/powershell/exchange/connect-to-exchange-online-powershell`.

## 11. Licencija

© 2026 CYBERS.LT iKSS platinama pagal GNU Affero General Public License – tik 3 versiją (failas `LICENSE`); programa platinama be jokių garantijų. Programos išeities kodas yra versijos failo kataloge `program/`. Trečiųjų šalių bibliotekos yra kataloge `program/vendor/`, kiekviena su savo licencija.
