# iKSS – kibernetinio saugumo incidentų ir įvykių registras

**Informacinė kibernetinio saugumo sistema** – tai sistema skirta fiksuoti įvykius, darbus, užduotis bei kibernetinio
saugumo incidentus, sekti jų tyrimo eigą, o taip pat kaupti įrodymus ir istoriją. Sprendimas atitinka geriausias
kibernetinio saugumo praktikas ir yra praktiškai naudojamas. Kuria [CYBERS.LT](https://cybers.lt).

*English summary below.*

## Ką daro

- **Įvykiai ir incidentai.** Registravimas ranka arba iš pašto dėžutės (IMAP arba Microsoft 365): kiekvienas laiškas
  tampa nepatvirtintu įvykiu, pranešėjo atsakymai prijungiami patys, kai siuntėją patvirtina DMARC ir DKIM.
  Veiksmai, užduotys su terminais, artefaktai su vientisumo patikra, indikatoriai, pasikartojantys įvykiai.
- **Pranešimai NKSC.** Ankstyvojo perspėjimo, pranešimo, tarpinės ir galutinės ataskaitos terminai skaičiuojami patys
  pagal incidento reikšmingumą; artėjantys ir praleisti terminai – įspėjimuose, kalendoriuje ir priminimų laiškuose.
- **Sistemų ir serverių registras.** Atsakingi asmenys, serveriai, IP adresai, PĮ paketai ir jų versijos, architektūros
  schema; kiekvieno lauko pakeitimų istorija ir viskas, kas su sistema ar serveriu vyko.
- **Ataskaitos ir eksportas** (CSV, PDF), audito žurnalas su perdavimu į SIEM (CEF).
- **Saugumas.** Prisijungimas su TOTP, trys rolės (administratorius, tyrėjas, auditorius), šifruojami slapti nustatymai
  ir artefaktai, atsarginės kopijos (vietoje arba S3), pasirašytos versijos ir programos failų vientisumo patikra.
- Lietuvių ir anglų kalbos.

## Kaip atrodo

| | |
|---|---|
| ![Įvykių sąrašas](docs/img/ivykiai.png) | ![Incidentų sąrašas](docs/img/incidentai.png) |
| Įvykių sąrašas | Incidentai su NKSC terminų žymomis |
| ![Incidentas](docs/img/incidentas.png) | ![Sistema](docs/img/sistema.png) |
| Incidento puslapis | Informacinė sistema: atsakingi asmenys, serveriai, įvykiai |
| ![Kalendorius](docs/img/kalendorius.png) | ![Statistika](docs/img/ataskaitos.png) |
| Kalendorius: užduotys ir NKSC terminai | Įvykių statistika |

Nuotraukose – pavyzdiniai duomenys.

## Diegimas

Sistema diegiama organizacijos serveryje (Linux, Docker) ir darbui interneto nereikalauja. Kiekviena versija – vienas
pasirašytas failas su visais vykdymo atvaizdais; atnaujinama per programą, prieš atnaujinant daroma atsarginė kopija,
nepavykus grįžtama į ankstesnę versiją.

- [Diegimo ir priežiūros instrukcija](docs/diegimas.md)
- [Naudotojo vadovas](docs/vadovas.md)

Norėdami gauti prieigą prie bandomosios iKSS versijos arba jei norite atsisiųsti programą diegimui - rašykite el. paštu: info@cybers.lt.

## Versijų parašas

Versijos pasirašomos Ed25519 raktu. Viešasis raktas (base64):

```
VVNuS+L5830bpgk/2lbNc14Fe8xqLHotJNX4XswXW4c=
```

Jis įrašytas ir pačioje programoje – atnaujinimas su kitu raktu pasirašytos versijos nepriima. Kaip patikrinti versijos
failą prieš diegiant – instrukcijos 3 dalyje.

## Klausimai ir klaidos

- Klausimai ir pasiūlymai – [Discussions](https://github.com/cybers-lt/ikss/discussions).
- Klaidos – [Issues](https://github.com/cybers-lt/ikss/issues). Nerašykite ten savo organizacijos duomenų.
- Saugumo spragos – ne viešai, žr. [SECURITY.md](SECURITY.md).

## Licencija

© 2026 CYBERS.LT. iKSS platinama pagal GNU Affero General Public License, tik 3 versiją. Programa platinama be jokių
garantijų.

---

## English summary

iKSS is a cybersecurity information system: a register of cybersecurity events and incidents with NKSC (Lithuanian
National Cyber Security Centre) reporting deadlines, and a register of information systems and servers. It is installed
on your organisation's server (Linux, Docker), needs no internet access to work, and is available in Lithuanian and
English.

- [Installation and maintenance](docs/installation.md)
- [User guide](docs/manual.md)

Screenshots above (Lithuanian interface, sample data): events, incidents with NKSC deadline badges, incident page,
information system page, calendar, statistics.

The release file and the source code are available on request – write to info@cybers.lt. Releases are signed with the
Ed25519 key shown above. Security issues – see [SECURITY.md](SECURITY.md). Licence: GNU AGPL v3 only, without any
warranty.
