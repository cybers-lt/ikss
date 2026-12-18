# iKSS – naudotojo vadovas

Tas pats tekstas, kurį programoje rodo „Naudotojo vadovas“. Diegimas ir priežiūra – atskirame faile [diegimas.md](diegimas.md).

- [Pradžia ir prisijungimas](#pradzia)
- [Pagrindinės sąvokos](#savokos)
- [Nepatvirtinti įvykiai (laiškai)](#laiskai)
- [Įvykiai](#ivykiai)
- [Veiksmai ir užduotys](#veiksmai)
- [Incidentai](#incidentai)
- [Pranešimai NKSC](#nksc)
- [Terminai, įspėjimai, kalendorius](#terminai)
- [Sistemos ir serveriai](#registras)
- [Ataskaitos ir eksportas](#ataskaitos)
- [Administravimas](#admin)
- [Dažni klausimai](#patarimai)
- [Diegimas ir priežiūra](diegimas.md)

<h2 id="pradzia">Pradžia ir prisijungimas</h2>

<h3>Kas yra iKSS</h3>
<p>iKSS – informacinė kibernetinio saugumo sistema. Joje registruojami ir tiriami kibernetiniai įvykiai ir incidentai, skaičiuojami pranešimų NKSC terminai, o informacinių sistemų ir serverių registre matyti viskas, kas su kiekviena sistema ar serveriu vyko: duomenų pakeitimai, įvykiai, užduotys ir jų įvykdymas.</p>
<p>Meniu veda į pagrindines dalis: <strong>Įvykiai</strong>, <strong>Incidentai</strong>, <strong>Sistemos</strong>, <strong>Serveriai</strong>, <strong>Ataskaitos</strong>, <strong>Kalendorius</strong>, <strong>Naudotojo vadovas</strong>. Administratorius ir auditorius dar mato <strong>Nustatymai</strong> ir <strong>Audito žurnalas</strong>. Meniu apačioje – įspėjimų ženklas su skaičiumi, kalbos perjungimas (LT / EN), jūsų paskyra ir atsijungimas.</p>

<h3>Rolės</h3>
<table>
<thead><tr><th>Rolė</th><th>Ką gali</th></tr></thead>
<tbody>
<tr><td><strong>Administratorius</strong></td><td>Viską: tvarko vartotojus, nustatymus ir sąrašus, kuria sistemas ir serverius, keičia bet kurio įvykio ar incidento tyrėją, šalina artefaktus, atidaro įvykius, iš kurių jau užregistruotas incidentas.</td></tr>
<tr><td><strong>Tyrėjas</strong></td><td>Mato visus įvykius ir incidentus. Registruoja naujus, o keičia tik tuos, kurių tyrėjas yra pats. Keičia sistemų ir serverių duomenis, atsakingus asmenis ir PĮ paketus, bet naujų sistemų ir serverių nekuria. Nustatymų, vartotojų ir audito žurnalo nemato.</td></tr>
<tr><td><strong>Auditorius</strong></td><td>Mato viską (ir nustatymus, ir audito žurnalą), bet nieko nekeičia. Gali eksportuoti ir atsisiųsti artefaktus.</td></tr>
</tbody>
</table>

<h3>Pirmas prisijungimas</h3>
<ol>
<li>Administratorius sukuria jums paskyrą ir perduoda laikiną slaptažodį (arba jis atkeliauja el. paštu).</li>
<li>Prisijungimo lange įveskite el. pašto adresą ir laikiną slaptažodį.</li>
<li>Telefone atidarykite autentifikavimo programėlę (pvz. Microsoft Authenticator, Google Authenticator, Aegis) ir nuskaitykite ekrane rodomą QR kodą. Įveskite programėlės rodomą 6 skaitmenų kodą.</li>
<li>Sistema parodys 8 atsarginius kodus. Jie rodomi <strong>tik vieną kartą</strong> – nukopijuokite („Kopijuoti visus kodus“) ir laikykite saugioje vietoje atskirai nuo slaptažodžio. Kiekvienu kodu galima prisijungti vieną kartą, kai po ranka nėra telefono.</li>
<li>Susikurkite nuolatinį slaptažodį: ne trumpesnį kaip 12 simbolių.</li>
</ol>

<h3>Kasdienis prisijungimas</h3>
<p>Įveskite el. paštą ir slaptažodį, tada 6 skaitmenų kodą iš programėlės (arba atsarginį kodą). Kodą reikia įvesti per 10 min. nuo slaptažodžio. Po 5 nesėkmingų bandymų prisijungti galėsite tik po 15 min. Po 15 min. neveiklos sistema atjungia pati, o praėjus 4 val. nuo prisijungimo atjungia visada – net jei tuo metu dirbate. Abu laikus administratorius keičia nustatymuose „Bendri“.</p>
<p>Pasikeitus slaptažodžiui ar antram veiksniui, kitos jūsų sesijos (pvz. kitame kompiuteryje) nutraukiamos.</p>

<h3>Mano paskyra</h3>
<p>Puslapyje Mano paskyra (meniu apačioje, paspaudus savo vardą):</p>
<ul>
<li><strong>Keisti slaptažodį.</strong></li>
<li><strong>Sukurti naujus kodus</strong> – nauji atsarginiai kodai, senieji nustoja galioti. Matote, kiek nepanaudotų kodų liko.</li>
<li><strong>Panaikinti susiejimą</strong> (keičiant telefoną ar programėlę) – panaikinamas dabartinis susiejimas ir atsarginiai kodai, būsite atjungti, o prisijungdami nuskaitysite naują QR kodą.</li>
<li>Abiem veiksmams reikia dar kartą įvesti slaptažodį ir kodą: paspaudus mygtuką atsiranda šie laukai, veiksmą patvirtinate tuo pačiu mygtuku arba spaudžiate „Atšaukti“.</li>
<li><strong>Priminimai el. paštu</strong> – apie savo tiriamų įvykių ir incidentų terminus laiškus gaunate visada (jei priminimai įjungti nustatymuose). Administratorius čia mato, kurių tyrėjų priminimų kopijas dar gauna; paspaudęs „Redaguoti“ gali pažymėti „Visų tyrėjų“ arba konkrečius tyrėjus ir išsaugoti.</li>
</ul>
<p>Praradus telefoną ir atsarginius kodus – kreipkitės į administratorių: jis panaikins TOTP susiejimą ir prisijungdami susiesite programėlę iš naujo.</p>

<h2 id="savokos">Pagrindinės sąvokos</h2>
<dl>
<dt>Nepatvirtintas įvykis (T-1, T-2…)</dt>
<dd>El. laiškas, gautas į sistemos pašto dėžutę. Tikru įvykiu jis tampa tik jį patvirtinus; iki tol jis neturi tyrėjo, terminų ir tikro numerio.</dd>
<dt>Įvykis</dt>
<dd>Bet koks kibernetinio saugumo atvejis, kurį reikia ištirti ar sutvarkyti (pvz. įtartinas laiškas, pažeidžiamumas, sutrikimas). Bet kada gali tapti incidentu.</dd>
<dt>Incidentas</dt>
<dd>Atvejis, apie kurį gali tekti pranešti NKSC. Tipai: <strong>Vos neįvykęs</strong>, <strong>Nedidelis</strong>, <strong>Didelis</strong>. Turi savo numeraciją ir NKSC laukus.</dd>
<dt>Veiksmas</dt>
<dd>Įrašas įvykio ar incidento eigoje: kas padaryta, nuspręsta ar gauta. Veiksmai tik pildomi – įrašyto nei pakeisti, nei ištrinti negalima.</dd>
<dt>Užduotis</dt>
<dd>Veiksmas, kurį kažkas turi atlikti (pvz. IT skyrius). Turi vykdytoją, galimą terminą ir helpdesk numerį. Kol yra neatliktų užduočių, įvykio uždaryti ar incidento tyrimo baigti negalima.</dd>
<dt>Artefaktas</dt>
<dd>Prie įvykio prisegtas failas (laiškas, žurnalas, ekrano nuotrauka). Visi failai saugomi užšifruoti, kiekvieno tikrinama SHA-256 suma.</dd>
<dt>Indikatorius</dt>
<dd>IP adresas, domenas, URL, CVE, failo maiša ir pan. Sistema juos pati ištraukia iš pavadinimo, aprašo ir veiksmų teksto; galima pridėti ir ranka.</dd>
<dt>Sistema, serveris, PĮ paketas</dt>
<dd>Registro įrašai. Sistema veikia serveriuose; PĮ paketai (su versijomis) įrašomi tik serveriams.</dd>
<dt>Tyrėjas</dt>
<dd>Už įvykį ar incidentą atsakingas asmuo. Įvykis be tyrėjo negali likti.</dd>
</dl>

<h2 id="laiskai">Nepatvirtinti įvykiai (laiškai)</h2>

<h3>Kaip laiškai patenka į sistemą</h3>
<p>Jei administratorius puslapyje „Pašto dėžutė“ prijungė dėžutę ir įjungė jos tikrinimą, kiekvienas naujas laiškas nurodytame aplanke tampa <strong>nepatvirtintu įvykiu</strong> T-n. Išimtys: to paties siuntėjo vėlesnis tos pačios gijos laiškas prisijungia prie dar laukiančio laiško, o pranešėjo atsakymas į sistemos laišką – prie įvykio (žr. „Pranešėjo atsakymai“). Įvykių sąrašo viršuje mygtukas Nepatvirtinti įvykiai rodo, kiek jų laukia (jei yra – jis paryškintas).</p>
<p>Laiško puslapyje matyti tekstas, priedai, svarbiausios antraštės ir laiško kelias per serverius. Žymos padeda įvertinti siuntėją:</p>
<ul>
<li><strong>išorinis siuntėjas</strong> – laiškas ne iš domenų, kuriuos administratorius įrašė lauke „Savi pašto domenai“ (puslapis „Pašto dėžutė“);</li>
<li><strong>skiriasi siuntėjo domenai</strong> – nesutampa From, Reply-To ir Return-Path (dažnas apsimetimo požymis);</li>
<li><strong>SPF, DKIM, DMARC</strong> rezultatai; žyma „nepatikrinta“ reiškia, kad jais pasitikėti negalima (nenurodytas lauke „Priimančio pašto serverio vardas (tikrumo patikrai)“ toje pačioje kortelėje arba laiškas gautas anksčiau, nei jis įrašytas);</li>
<li><strong>DKIM (iKSS)</strong> – laiško parašą patikrino pati sistema pagal siuntėjo domeno viešą raktą, nesiremdama pašto serverio įrašais: „tinka“, „netinka“ (antraščių sąraše parašyta kodėl, pvz. laiško tekstas pakeistas po pasirašymo), „nėra parašo“ arba „nepavyko patikrinti“. Per Microsoft 365 gautuose laiškuose būna „tinka antraštėms“: Exchange laišką atiduoda perkoduotą, todėl tekstą priėmimo metu patikrina Microsoft 365, o sistema – pasirašytas antraštes;</li>
<li><strong>automatinis laiškas</strong> (atsakiklio, atšokęs, masinis) – į tokį laišką neatsakoma, atsakymai į jį patys neprisijungia, o pranešimas apie naują laišką dėl jo nesiunčiamas. Nepatvirtintų įvykių sąraše jis yra kaip ir kiti.</li>
</ul>
<p>Pats laiškas (.eml) ir priedai saugomi užšifruoti ir niekada neatidaromi naršyklėje – tik atsisiunčiami.</p>

<h3>Ką su laišku daryti</h3>
<ul>
<li><strong>Patvirtinti kaip įvykį</strong> – atsidaro naujo įvykio forma: pavadinimas, pranešėjas ir jo el. paštas užpildyti iš laiško, laiško tekstas įkeltas į „Aprašą“. Varnelė „Išsiųsti pranešėjui atsakymą, kad įvykis užregistruotas“ pažymėta iš anksto – pranešėjas gauna laišką su įvykio numeriu temoje, o jo atsakymai patys prisijungia prie įvykio. Automatiniam laiškui atsakymas nesiunčiamas.</li>
<li><strong>Registruoti kaip incidentą</strong> – atsidaro incidento forma, laiško tekstas įkeltas į lauką „Pranešimas“. Atsakymas pranešėjui šiuo keliu nesiunčiamas.</li>
<li><strong>Prijungti prie esamo įvykio</strong> – laiškas tampa veiksmu pasirinktame atvirame įvykyje ar incidente, priedai – jo artefaktais. Tyrėjas sąraše mato tik savo tiriamus, administratorius – visus atvirus.</li>
<li><strong>Atmesti</strong> – laiškas dingsta iš sąrašo, bet lieka puslapyje „Atmesti“ (priežastis neprivaloma). Per klaidą atmestą grąžinti gali administratorius.</li>
</ul>
<p>Patvirtinus laišką, jis pats (.eml) ir priedai tampa įvykio artefaktais, o vėlesni tos pačios gijos laiškai – veiksmais.</p>
<p>Laiškų sąraše yra paieška (tema, siuntėjas, tekstas) ir eksportas į PDF bei CSV; mygtukas „Atmesti (n)“ veda į atmestų laiškų sąrašą. Administratoriaus pasirinkti vartotojai (lauke „Kam pranešti apie naują gautą laišką“) gauna laišką apie naujus nepatvirtintus įvykius.</p>
<p>Tvarkyti laiškus gali administratorius ir tyrėjas; auditorius juos tik mato.</p>

<h3>Pranešėjo atsakymai</h3>
<p>Kai pranešėjas atsako į sistemos laišką, atsakymas automatiškai įrašomas kaip to įvykio veiksmas, jei: temoje laužtiniuose skliaustuose yra įvykio numeris (pvz. [ĮV-12]), rašo jo pranešėjas (tas pats adresas kaip „Pranešėjo el. paštas“), laiškas ne automatinis ir siuntėjas patvirtintas dviem nepriklausomomis patikromis – priimantis pašto serveris patvirtino siuntėją (DMARC) ir pati sistema patikrino laiško parašą (DKIM) pagal siuntėjo domeno viešą raktą. Reikia abiejų: laiškas be siuntėjo domeno parašo arba pakeistas pakeliui (pvz. persiųstas per tarpinę sistemą, kuri keičia tekstą) pats neįrašomas. Kai dėžutė – Microsoft 365, laiško tekstą priėmimo metu patikrina Microsoft 365 (jo įraše turi būti siuntėjo domeno „dkim=pass“), o sistema – pasirašytas antraštes. Jei įvykis jau uždarytas, toks atsakymas jį vėl atidaro; jei įvykis tapęs incidentu – laiškas tvarkomas kaip naujas pranešimas. Laiškas su įvykio numeriu, kurio siuntėjas nepatvirtintas arba kurį rašo ne įvykio pranešėjas, lieka nepatvirtintuose su raudonu įspėjimu „GALIMA KLASTOTĖ“ – sąraše ir laiško puslapyje. Jei jis vis dėlto tikras, prijunkite jį mygtuku „Prijungti prie esamo įvykio“. Kad sistema galėtų patvirtinti siuntėjus, puslapyje „Pašto dėžutė“ turi būti įrašytas priimančio pašto serverio vardas – kol jo nėra, raudonai žymimi visi tokie laiškai.</p>

<h2 id="ivykiai">Įvykiai</h2>

<h3>Įvykių sąrašas ir paieška</h3>
<p>Įvykių sąrašas – pradinis puslapis. Incidentai jame nerodomi (jie – meniu punkte „Incidentai“), bet prie įvykio, iš kurio užregistruotas incidentas, matyti jo numeris.</p>
<p>Paieška ieško pagal numerį, pavadinimą, aprašą, veiksmų tekstą, pranešėją, helpdesk numerį, sistemą, serverį ir įvykio indikatorius (IP, domeną, CVE). Filtrai: <strong>Būsena</strong> (pagal nutylėjimą – tik atviri; galima „Uždarytas“ ar „Visi“), <strong>Užduotį arba tyrimą atlieka</strong> („Tik mano“, administratoriui – ir kiti tyrėjai), <strong>Svarba</strong>, <strong>Įvykio tipas</strong>, <strong>Taksonomija</strong>. Sąrašą su tais pačiais filtrais galima eksportuoti į PDF ar CSV. Žyma <strong>vėluoja</strong> rodo, kad praėjo įvykio atlikimo terminas arba vėluoja kuri nors jo užduotis.</p>
<p>Mygtukas Indikatorių paieška randa, kuriuose įvykiuose minimas IP adresas, domenas ar kitas indikatorius (galima ieškoti ir pagal potinklį, pvz. 10.1.2.0/24). Įrašius pilną failo SHA-256 maišą randami ir įvykiai bei incidentai, kuriuose toks failas įkeltas artefaktu, – net jei maiša tekste neminima.</p>

<h3>Naujo įvykio registravimas</h3>
<p>Įvykių sąraše spauskite <strong>Naujas įvykis</strong>. Užpildykite:</p>
<ul>
<li><strong>Pavadinimas</strong> ir <strong>Aprašas</strong>;</li>
<li><strong>Įvykio tipas</strong> (privalomas; užregistravus nebekeičiamas) ir <strong>Svarba</strong> (neprivaloma);</li>
<li><strong>Taksonomija „Incidentas“</strong> – NKSC klasifikacija; rodoma ir privaloma tik tipams, kurie sąraše „Įvykių tipai“ pažymėti „Reikalauja taksonomijos“;</li>
<li><strong>Užduotį arba tyrimą atlieka</strong> – registruojantis tyrėjas įrašomas pats; kitą parinkti gali tik administratorius;</li>
<li><strong>Pranešėjas</strong> – vardas ir el. paštas, jei kas nors pranešė;</li>
<li><strong>Atlikimo terminas</strong> – neprivalomas; jam praėjus įvykis pažymimas „vėluoja“;</li>
<li><strong>Sistemos</strong>, <strong>serveriai</strong>, <strong>PĮ paketai</strong>, kuriuos įvykis paliečia – tik tipams, pažymėtiems „Naudojama SSP“;</li>
<li><strong>Kartoti</strong> – tik tipams, pažymėtiems „Gali kartotis“: kas savaitę (pasirinktomis dienomis), kas mėnesį (pasirinktą dieną arba paskutinę mėnesio dieną), kasmet. Lauke „Kas kiek savaičių ar mėnesių kartoti“ įrašomas skaičius: pasirinkus „kas mėnesį“ 3 reiškia kartą per ketvirtį, 6 – kartą per pusmetį (mėnesiai skaičiuojami nuo registravimo mėnesio); pasirinkus „kas savaitę“ 2 reiškia kas antrą savaitę. Galima nurodyti datą, iki kurios kartoti; iki jos turi tilpti bent vienas kartojimas. Sistema kiekvieną kartojimo dieną pati užregistruoja šio įvykio kopiją (pavadinimas, aprašas, tipas, tyrėjas, sistemos, serveriai, terminas už tiek pat dienų) su numeriu iš tos pačios eilės ir žyma gale, pvz. ĮV-12-PAS. Jei sistema tą dieną neveikė, įvykis užregistruojamas vėliau su žyma „sukurta pavėluotai“. Kartojimas sustabdomas uždarant bet kurį kartą ir pažymint „Nebekartoti“;</li>
<li><strong>Prisegti failus</strong> – tik registruojant (vėliau failai pridedami įvykio puslapyje).</li>
</ul>
<p>Renkantis sistemą, serverių sąraše lieka tos sistemos serveriai, o paketų sąraše – tų serverių paketai.</p>
<p>Jei sistema sako, kad numeracija nenustatyta, – registruoti dar negalima: administratorius pirma turi nustatyti numeraciją (jis nukreipiamas į jos puslapį pats).</p>

<h3>Įvykio puslapis</h3>
<p>Viršuje – duomenys ir susiję sąrašai (sistemos, serveriai, PĮ paketai, indikatoriai, artefaktai), žemiau – veiksmų eiga. Mygtukai antraštėje:</p>
<ul>
<li><strong>Keisti duomenis</strong> – keisti gali administratorius ir įvykio tyrėjas, kol įvykis atviras. Tyrėją keičia tik administratorius.</li>
<li><strong>Duomenų istorija</strong> – kas, kada ir ką pakeitė (sena ir nauja reikšmė).</li>
<li><strong>Registruoti incidentą</strong> – žr. skyrių „Incidentai“.</li>
<li><strong>Artefaktai (N)</strong> – visų įvykio failų sąrašas su SHA-256 ir įkėlimu.</li>
<li><strong>Uždaryti įvykį</strong>, <strong>Atidaryti iš naujo</strong>, <strong>Eksportuoti PDF</strong>. Įvykį, iš kurio užregistruotas incidentas, iš naujo atidaryti gali tik administratorius. Atidarius iš naujo, užbaigimo rezultatas panaikinamas (lieka istorijoje).</li>
</ul>

<h3>Kai tą patį įrašą keičia du žmonės</h3>
<p>Gali nutikti, kad kol jūsų forma „Keisti duomenis“ atidaryta, tą patį įvykį pakeičia kitas žmogus (arba jūs pats kitame naršyklės lange). Sistema to nepraleidžia tyliai. Tas pats galioja incidentams, sistemoms ir serveriams.</p>
<ul>
<li><strong>Keitėte skirtingus laukus.</strong> Išsaugoma kaip įprastai: jūsų pakeitimai įrašomi, kito žmogaus pakeitimai lieka. Po išsaugojimo geltonas pranešimas „Kol redagavote, … pakeitė“ pasako, kas ir kuriuos laukus tuo metu pakeitė. Nieko daryti nereikia – tik žinokite, kad įrašas dabar kitoks nei matėte atidarę formą.</li>
<li><strong>Abu keitėte tą patį lauką.</strong> Niekas neišsaugoma. Forma grįžta su visomis jūsų įvestomis reikšmėmis, o viršuje raudoname bloke – lentelė: laukas, dabar įrašyta kito žmogaus reikšmė ir jūsų reikšmė. Pasirinkite:
<ul>
<li><strong>Išsaugoti mano</strong> – tuose laukuose įrašoma jūsų reikšmė; kito žmogaus reikšmė lieka matoma duomenų istorijoje;</li>
<li><strong>Palikti kito</strong> – tuose laukuose lieka kito žmogaus reikšmė, o visi kiti jūsų pakeitimai išsaugomi.</li>
</ul>
Prieš spausdami dar galite pataisyti bet kurį formos lauką. Kol nepaspaudėte nė vieno mygtuko, jūsų pakeitimai neišsaugoti – neuždarykite puslapio.</li>
</ul>
<p>Kas ir kada ką pakeitė, visada matyti puslapyje „Duomenų istorija“.</p>

<h3>Indikatoriai</h3>
<p>Iš įvykio pavadinimo, aprašo ir veiksmų teksto sistema pati ištraukia IP adresus, domenus, URL, el. pašto adresus, CVE ir failų maišas (supranta ir „apsaugotus“ užrašus, pvz. <code>evil[.]com</code>, <code>hxxp://</code>). Ištraukiami tik tie tipai, kuriems sąraše „Indikatorių laukai“ yra naudojamas laukas. Kitus (prievadą, MAC adresą, paskyrą ir pan.) galima pridėti ranka. Ranka pašalintas indikatorius iš to paties teksto nebegrįžta. Paspaudus reikšmę – matyti, kur ji dar minima.</p>

<h3>Artefaktai</h3>
<p>Failai įkeliami registruojant įvykį, veiksmo formoje arba puslapyje „Artefaktai“ (iki 10 failų vienu kartu). Įkelti gali įvykio tyrėjas ar administratorius, kol įvykis atviras; atsisiųsti gali visi. Kiekvienas atsisiuntimas įrašomas. Mygtukas <strong>Tikrinti vientisumą</strong> iššifruoja failą ir palygina SHA-256 – tai galima ir uždarytame įvykyje. <strong>Pažymėti pašalintu</strong> gali tik administratorius (su priežastimi, slaptažodžiu ir kodu) – įrašas lieka su žyma „pašalintas“.</p>

<h3>PĮ paketai įvykyje</h3>
<p>Jei prie įvykio ar užduoties susietas PĮ paketas, prieš uždarant sistema paklaus, kas su juo padaryta: <strong>pakeista versija</strong> (įveskite naują – ji įsirašys į serverio paketų istoriją), <strong>pašalintas</strong> arba <strong>nepakeistas</strong>. Žyma „laukia sprendimo“ prie paketo leidžia tai pažymėti bet kada, nieko neuždarant.</p>

<h3>Įvykio uždarymas</h3>
<p>Spauskite <strong>Uždaryti įvykį</strong> ir pasirinkite <strong>užbaigimo rezultatą</strong>. Jei įvykis paliktas neišspręstas – pažymėkite priežastis ir aprašykite, kas liko (tai patenka į „Neišspręstų statistiką“). Uždaryti negalima, kol yra neatliktų užduočių. Uždarytas įvykis nebekeičiamas; prireikus spauskite <strong>Atidaryti iš naujo</strong>.</p>

<h2 id="veiksmai">Veiksmai ir užduotys</h2>

<h3>Veiksmo įrašymas</h3>
<p>Įvykio puslapyje spauskite <strong>Kurti veiksmą</strong> – forma yra po veiksmų sąrašu. Įrašykite, kas padaryta, nuspręsta ar gauta; galima nurodyti datą ir laiką, sistemą, serverį, PĮ paketą ir prisegti failus. Įrašyto veiksmo pakeisti ar ištrinti negalima – klaidą taisykite nauju veiksmu.</p>
<p>Varnelė <strong>Išsiųsti šį veiksmą pranešėjui el. paštu</strong> (rodoma, kai įvykis turi pranešėjo adresą) išsiunčia veiksmo tekstą pranešėjui toje pačioje laiškų gijoje. Nepažymėti veiksmai lieka tik sistemoje.</p>

<h3>Medis ir laiko juosta</h3>
<p>Prie bet kurio veiksmo spauskite <strong>Atsakyti</strong> – naujas veiksmas taps jo šaka (pvz. tyrimo atšaka). Vaizdas <strong>Medis</strong> rodo šakas, <strong>Laiko juosta</strong> – visus veiksmus iš eilės pagal laiką. Rikiavimą (seniausi ar naujausi viršuje) galima perjungti.</p>
<p>Mygtukas <strong>Naujas įvykis</strong> prie veiksmo sukuria atskirą įvykį, kilusį iš šio veiksmo; naujame įvykyje lieka nekeičiamas blokas „Kilmė“.</p>

<h3>Užduotys</h3>
<p>Veiksmo formoje pasirinkite tipą <strong>Užduotis</strong> ir nurodykite:</p>
<ul>
<li><strong>Kam</strong> (privaloma) – vykdytojas (pvz. IT skyrius);</li>
<li><strong>Įvykdymo terminas</strong> – iš to vykdytojo terminų sąrašo, dienomis, arba <strong>Arba įvykdymo data</strong> – sava data (neprivaloma);</li>
<li><strong>Helpdesk bilieto nr.</strong> – jei užduotis perduota į IT pagalbos sistemą (sistema su ja nesusijusi – užduotį ten reikia įrašyti ranka).</li>
</ul>
<p>Atlikus spauskite <strong>Pažymėti atlikta</strong> prie užduoties, įrašykite prierašą (tuščias – „Užduotis atlikta.“), datą ir užbaigimo rezultatą. Praėjus terminui užduotis pažymima „vėluoja“, patenka į įspėjimus, kalendorių ir priminimų laiškus.</p>

<h2 id="incidentai">Incidentai</h2>

<h3>Incidento registravimas</h3>
<p>Incidentą galima registruoti trimis būdais:</p>
<ul>
<li><strong>Iš įvykio</strong> – įvykio puslapyje <strong>Registruoti incidentą</strong> (gali to įvykio tyrėjas ir administratorius). Perkeliami pavadinimas, taksonomija, sistemos, serveriai, įvykio aprašas – į NKSC lauką „Pranešimas“, tyrėjas – kai registruoja administratorius. Įvykis uždaromas (iš naujo atidaryti jį gali tik administratorius), pranešėjui išsiunčiamas paskutinis laiškas; neatliktos užduotys tęsiamos incidente, neišspręsti PĮ paketai perkeliami. Iš vieno įvykio – vienas incidentas.</li>
<li><strong>Naujas</strong> – puslapyje Incidentai mygtukas <strong>Naujas incidentas</strong>.</li>
<li><strong>Iš nepatvirtinto laiško</strong> – „Registruoti kaip incidentą“.</li>
</ul>
<p>Pirmiausia pasirinkite <strong>tipą</strong> – nuo jo priklauso rodomi NKSC laukai. Privalomi visi laukai su žvaigždute; jei reikšmė dar nežinoma – rašykite „Nežinoma“. Laukas „Vieta, įranga ar IS“ užsipildo iš pasirinktų sistemų ir serverių. Sutrikimo pašalinimo laikas negali būti ankstesnis už „Kada sužinojome“.</p>
<p>Registruojant iš įvykio į lauką „Data ir laikas, kada kibernetinis incidentas įvyko ar buvo nustatytas“ (incidento puslapyje – „Kada sužinojome“) perkeliama įvykio registracijos data – ją reikia patikslinti, nes nuo jos skaičiuojami NKSC terminai.</p>

<h3>Tipo keitimas</h3>
<p>Užregistruoto incidento tipas nekeičiamas. Jei paaiškėjo, kad tipas kitas, administratorius spaudžia <strong>Naujas incidentas (iš šio incidento)</strong>: atsidarys forma su visa informacija, kurioje galima pasirinkti kitą tipą. Abu incidentai bus susieti, senasis lieka nepakeistas.</p>

<h3>Incidento puslapis</h3>
<p>Viršuje – blokas <strong>Duomenys</strong> (jame suskleista <strong>Informacija iš įvykio</strong> – tik peržiūrai), toliau <strong>Incidento laukai</strong> (NKSC laukai), <strong>Pranešimai NKSC</strong> ir <strong>Veiksmai</strong>. Veiksmai, užduotys, artefaktai ir indikatoriai veikia taip pat kaip įvykyje.</p>

<h3>Tyrimo pabaiga</h3>
<p>Spauskite <strong>Tyrimas baigtas</strong>. Atsidariusiame puslapyje matyti, kas dar trukdo (neatliktos užduotys, nepatvirtinti privalomi pranešimai NKSC). Jei kliūčių nėra – trumpai įrašykite, kuo remiantis tyrimas baigiamas (pvz. išvados patvirtintos, incidentas suvaldytas), ir spauskite <strong>Išsaugoti ir baigti tyrimą</strong>. Pati tyrimo ataskaita įkeliama anksčiau kaip veiksmas ar artefaktas. Prireikus – <strong>Atnaujinti tyrimą</strong> (tyrimo pabaigos įrašas panaikinamas, baigiant reikės naujo).</p>

<h2 id="nksc">Pranešimai NKSC</h2>

<h3>Terminai pagal incidento tipą</h3>
<p>Terminai skaičiuojami nuo lauko „Kada sužinojome“. Numatytos reikšmės (administratorius gali jas keisti nustatymuose):</p>
<table>
<thead><tr><th>Tipas</th><th>Etapai ir terminai</th></tr></thead>
<tbody>
<tr><td><strong>Didelis</strong></td><td>Ankstyvasis perspėjimas – per 24 val.; pranešimas apie incidentą – per 72 val.; tarpinė ataskaita – tik NKSC paprašius; galutinė ataskaita – per 1 mėn. nuo pranešimo (arba nuo suvaldymo, jei pateikta pažangos ataskaita; ją pasirinkite etapo „Galutinė ataskaita“ formoje).</td></tr>
<tr><td><strong>Nedidelis</strong></td><td>Pranešimas – per 72 val.; galutinė ataskaita – per 1 mėn. (jei jos nereikia, tai pažymima etapo „Galutinė ataskaita“ formoje).</td></tr>
<tr><td><strong>Vos neįvykęs</strong></td><td>NKSC nepranešama – tokiame incidente NKSC laukų kopijavimo puslapio ir pranešimų kortelės nėra; terminų ir įspėjimų nėra.</td></tr>
</tbody>
</table>
<p>Kai iki termino lieka mažiau nei nustatyta dalis (numatyta 25 %), etapas pažymimas „artėja terminas“ ir tyrėjas gauna laišką; antras laiškas – terminui praėjus.</p>

<h3>Kaip pranešti ir patvirtinti</h3>
<ol>
<li>Incidento puslapyje spauskite <strong>Pranešimas NKSC</strong> – matysite visus NKSC formos laukus jos tvarka su mygtukais „Kopijuoti“ ir „Kopijuoti viską“. Į NKSC sistema pati nieko nesiunčia – reikšmes nukopijuokite į NKSC sistemą.</li>
<li>Pateikę pranešimą, incidento kortelėje <strong>Pranešimai NKSC</strong> patvirtinkite etapą: kada, kaip (NKSC sistema, el. paštu, telefonu), registracijos numeris, kas pranešė, pastaba ir, jei reikia, kopija (failas). Patvirtinimą galima pataisyti.</li>
</ol>
<p>Kortelės juostoje visada rodomas artimiausias laukiantis etapas ir jo terminas. Patvirtinus pranešimą apie incidentą, nepateiktas ankstyvasis perspėjimas laikomas nebereikalingu.</p>

<h3>Pažangos ataskaita ir suvaldymas (Didelis)</h3>
<p>Jei per mėnesį incidentas dar nesuvaldytas, vietoj galutinės ataskaitos patvirtinkite <strong>pažangos ataskaitą</strong>. Tada kas mėnesį primenamas etapas „Informacijos atnaujinimas“, kol mygtuku <strong>Incidentas suvaldytas</strong> neįrašysite suvaldymo datos. Galutinės ataskaitos terminas – mėnuo nuo suvaldymo.</p>
<p>Jei NKSC paprašė tarpinės ataskaitos – spauskite <strong>NKSC paprašė tarpinės ataskaitos</strong> ir įrašykite terminą.</p>

<h2 id="terminai">Terminai, įspėjimai, kalendorius</h2>

<h3>Įspėjimai</h3>
<p>Varpelio ženklas meniu apačioje rodo aktyvių įspėjimų skaičių. Puslapyje Įspėjimai – NKSC etapai (ankstyvasis perspėjimas ir pranešimas – nuo incidento užregistravimo, kiti – kai terminas artėja ar praėjo), vėluojančios užduotys, vėluojantys įvykiai ir laukiantys nepatvirtinti įvykiai. Tyrėjas mato savo įvykių įspėjimus, administratorius ir auditorius – visų. Administratorius čia mato ir sistemos būklės įspėjimus (pašto dėžutė nepasiekiama, kopija nepavyko, baigiasi sertifikato galiojimas ir pan.). Trys iš jų dingsta patys: „Pašto dėžutėje liko nepaimtų laiškų“ – kai kitas tikrinimas paima visus; „Vakar atsarginė kopija nepadaryta“ – padarius kitą kopiją (praleista kopija nekartojama); „įkeltas sertifikatas neįdiegtas“ (žiniatinklio serveris jo nepatvirtino per minutę) – įkėlus sertifikatą dar kartą. Sistemos laiškai nekartojami: jei laiško išsiųsti nepavyko, tai įrašoma į audito žurnalą ir rodoma čia, kol nebelieka to, dėl ko laiškas siųstas, arba kol kitas toks laiškas (pvz. kitos dienos) išsiunčiamas.</p>

<h3>Kalendorius</h3>
<p>Kalendoriuje matyti visi darbai su terminais: užduotys, įvykių atlikimo terminai, NKSC etapai. Spalvos: vėluoja, artėja, numatyta, atlikta. Filtrai: kieno, darbo rūšis, svarba, įvykio tipas, būsena (pažymėjus „be termino“ rodomos ir užduotys be termino). Virš kalendoriaus – darbai, vėluojantys iš ankstesnių mėnesių.</p>

<h3>Priminimai el. paštu</h3>
<p>Jei administratorius juos įjungė, tyrėjas kartą per dieną nustatytu laiku gauna laišką su artėjančiais ir praleistais savo įvykių terminais (jei nėra ko priminti – laiškas nesiunčiamas). NKSC terminų laiškai siunčiami iškart, o artėjantys ir praleisti etapai dar kartojami dienos laiške. Išjungus priminimus nesiunčiami ir NKSC laiškai (įspėjimai sistemoje ir kalendorius veikia toliau). Administratorius kitų tyrėjų priminimų kopijas gali užsisakyti puslapyje „Mano paskyra“.</p>

<h2 id="registras">Sistemos ir serveriai</h2>

<h3>Registras</h3>
<p>Sistemos ir Serveriai – informacinių sistemų registras. Mato visos rolės. Naujas sistemas ir serverius kuria administratorius; esamų duomenis keičia administratorius ir tyrėjas. Nebenaudojamas įrašas netrinamas – administratorius jį pažymi „nenaudojama“, jis lieka su visa istorija.</p>
<p>Paieška sistemų sąraše randa ir pagal jos serverių PĮ paketus ir versijas.</p>

<h3>Sistema</h3>
<p>Sistemos duomenys: aprašas, versija, svarbos kategorija, kūrėjas, diegimo pradžia, įvedimo į eksploataciją pradžia, atsakingi asmenys (rolė + asmuo), serveriai (architektūros elementas + serveris), architektūros aprašas. Įvedimo į eksploataciją pradžia negali būti ankstesnė už diegimo pradžią. Sistemos puslapio mygtukai:</p>
<ul>
<li><strong>Architektūros schema</strong> – sistema ją nubraižo pati: naudotojai → tinklo perimetras → naudotojo sąsaja → pagrindinės programos → integralumas ir ryšiai → duomenys; šone – pagalbinės paslaugos ir nepriskirti. Elemento vietą schemoje lemia „Sąrašai → Architektūros elementai“. Sluoksniai:
<ul>
<li><strong>Tinklo perimetras</strong> – pro ką užklausa pirmiausia patenka į tinklą: ugniasienė, WAF, apkrovos balansavimas, proxy, VPN.</li>
<li><strong>Naudotojo sąsaja</strong> – ką naudotojas mato ir kur jungiasi: svetainė, portalas, žiniatinklio serveris.</li>
<li><strong>Pagrindinės programos</strong> – programos logika, kuri atlieka darbą už sąsajos: programų serveriai, API.</li>
<li><strong>Integralumas ir ryšiai</strong> – tarp programų ir duomenų perduoda ar laikinai laiko užklausas: pranešimų eilės (MQ, Kafka, RabbitMQ), magistralė (ESB), podėlis (Redis).</li>
<li><strong>Duomenys</strong> – kur duomenys saugomi: duomenų bazės, failų saugyklos (NAS, SAN).</li>
<li><strong>Pagalbinės paslaugos</strong> – užklausų kelyje nedalyvauja, bet sistemai reikalinga: kopijos, stebėjimas, katalogas (AD, LDAP), DNS, NTP, paštas, žurnalai. Schemoje rodoma šone.</li>
<li><strong>Nepriskirta</strong> – elementai, kurių sluoksnis neatpažintas. Schemoje rodoma šone; sluoksnį galima pataisyti „Sąrašai → Architektūros elementai“.</li>
</ul></li>
<li><strong>Serverių PĮ paketai</strong> – visų sistemos serverių paketai vienoje lentelėje (tik peržiūrai).</li>
<li><strong>Keisti duomenis</strong>, <strong>Duomenų istorija</strong>, <strong>Laiko juosta</strong>, <strong>Eksportuoti PDF</strong>.</li>
</ul>

<h3>Serveris</h3>
<p>Serverio duomenys: pavadinimas (DNS vardas), aprašas, tipas, aplinka, vieta, ar serveris domene ir domeno vardas, operacinė sistema ir jos versija, IP adresai, atsakingi asmenys. Pavadinime tinka tik lotyniškos raidės, skaitmenys, brūkšnelis ir taškas (pvz. „srv-01.imone.lt“); tarpų būti negali. Kiekvienam IP adresui galima nurodyti VLAN – tada adresas privalo būti to VLAN potinklyje; nenurodžius VLAN parenkamas pagal adresą.</p>
<p><strong>PĮ paketai</strong> tvarkomi serverio paketų puslapyje: naujas paketas pridedamas apatine eilute, prie esamo – „Keisti versiją“ arba „Šalinti“. Visur galima nurodyti įvykį, dėl kurio keičiama (tyrėjas – savo atvirą įvykį, administratorius – bet kurį atvirą), – tada pakeitimas matomas ir įvykyje. Įvykyje pažymėjus paketą „pašalintas“, jis pašalinamas ir iš serverio paketų, „pakeista versija“ – pakeičia serverio paketo versiją. Apačioje – PĮ paketų istorija.</p>

<h3>Istorija ir laiko juosta</h3>
<p><strong>Duomenų istorija</strong> – kiekvienas lauko pakeitimas su sena ir nauja reikšme, autoriumi ir data. Jei lauko, asmens, IP ar paketo pakeitimų yra daugiau nei vienas, jo pavadinimas tampa nuoroda – paspaudus rodoma tik jo istorija. Tokia istorija išlieka ir pervadinus serverį, sistemą, asmenį, paketą ar domeną: rodomi ir įrašai su ankstesniu vardu, pati pervadinimo eilutė, o viršuje – buvęs vardas ir iki kada jis galiojo. Tas pats galioja su įvykiu susietoms sistemoms ir serveriams bei domeno AD serveriams puslapyje „Sąrašai“.</p>
<p><strong>Laiko juosta</strong> – viskas, kas vyko su sistema ar serveriu, vienoje sekoje: pakeitimai, susiję įvykiai ir incidentai, užduotys (kada užduotos, atliktos ar vėluoja) ir veiksmai, kuriuose jis minimas.</p>

<h3>Reikšmės iš sąrašų</h3>
<p>Daug laukų (asmenys, rolės, operacinės sistemos, vietos, VLAN, paketai ir kt.) renkami iš sąrašų. Jei reikiamos reikšmės nėra – ją galima įrašyti tiesiai formoje. Sąrašus tvarko administratorius; pervadinta reikšmė pasikeičia visur.</p>

<h2 id="ataskaitos">Ataskaitos ir eksportas</h2>

<h3>Ataskaitos</h3>
<p>Meniu punkte Ataskaitos – keturi skyriai; pirmi trys – su laikotarpio pasirinkimu. Įvykių ir incidentų statistika be laikotarpio rodo šiuos metus (grupuoti galima savaitėmis, mėnesiais arba metais), „Neišspręstų statistika“ – visą laikotarpį:</p>
<ul>
<li><strong>Įvykių statistika</strong> – nauji įvykiai, pasiskirstymas pagal tipus ir svarbą, užduotys, reakcijos laikai;</li>
<li><strong>Incidentų statistika</strong> – incidentai pagal tipą, NKSC pranešimų etapai, laikai nuo „Kada sužinojome“ iki registravimo, pirmo veiksmo ir tyrimo pabaigos;</li>
<li><strong>Neišspręstų statistika</strong> – uždaryti įvykiai ir užduotys, palikti neišspręsti, su priežastimis (filtrai: priežastis, sistema, serveris, tyrėjas);</li>
<li><strong>PĮ paketai</strong> – pasirinkus paketą rodomi serveriai, kuriuose jis įdiegtas, įdiegta versija ir tuos serverius naudojančios sistemos. Versija nebūtina; įrašyta lyginama pagal pradžią („8.4“ randa 8.4.1 ir 8.4.12). Pašalinti paketai nerodomi.</li>
<li><strong>Pasikartojantys įvykiai</strong> – visi kartojimai: kada ir kas pradėjo, įvykis, dažnis, kiek kartų užregistruota, kada kitas kartas, ar veikia. „Sustabdyti“ atveria paskutinio karto uždarymą su pažymėtu „Nebekartoti“; jei paskutinis kartas jau uždarytas – jį reikia atidaryti iš naujo ir uždaryti su „Nebekartoti“. Administratorius čia pakeičia veikiančio kartojimo tyrėją (kitiems kartams).</li>
</ul>
<p>Ataskaitas mato ir eksportuoja visos rolės.</p>

<h3>Eksportas į PDF ir CSV</h3>
<ul>
<li><strong>Įvykis ar incidentas</strong> – mygtukas „Eksportuoti PDF“: visi duomenys, eiga chronologiškai ir artefaktų sąrašas su SHA-256. Numatytai į eigą dedami tik pranešėjui išsiųsti veiksmai ir jo laiškai; viena varnelė prideda ir vidinius veiksmus. Galima įdėti paveikslėlius-artefaktus.</li>
<li><strong>Sistema ar serveris</strong> – dabartiniai duomenys ir pasirinkto laikotarpio laiko juosta.</li>
<li><strong>Sąrašai</strong> (įvykiai, incidentai, nepatvirtinti įvykiai, sistemos, serveriai, laiko juosta, kalendorius, audito žurnalas), <strong>duomenų istorija</strong> ir <strong>ataskaitos</strong> – PDF ir CSV. Eksportuojamas visas sąrašas su pritaikytais filtrais; PDF daromas ne daugiau kaip iš 500 eilučių siauram sąrašui (audito žurnalas, duomenų istorija, paketų ataskaita) ir iš 200 eilučių kitiems – ilgesniam sąrašui sistema PDF nedaro ir pasiūlo susiaurinti filtrus arba eksportuoti į CSV, kuris ribos neturi.</li>
</ul>
<p>Kiekvienas eksportas įrašomas į audito žurnalą.</p>

<h2 id="admin">Administravimas</h2>
<p>Šį skyrių mato administratorius ir auditorius. Auditorius nustatymus tik peržiūri.</p>

<h3>Kaip keičiami nustatymai</h3>
<p>Nustatymų meniu: Bendri, Vartotojai, Numeracija, Pašto dėžutė, Laiškai pranešėjui, Priminimai, NKSC pranešimų terminai, Artefaktai, S3 saugyklos, Sąrašai, Atsarginės kopijos, Vientisumo patikra, HTTPS sertifikatas, Atnaujinimas.</p>
<p>Išsaugotos reikšmės rodomos tekstu, slaptažodžiai – tik „Įrašytas“ arba „Neįrašytas“. Pakeisti: paspauskite <strong>Redaguoti</strong> – atsiras laukai su paaiškinimais, tada <strong>Išsaugoti</strong> arba <strong>Atšaukti</strong>. Kiekvienas skyrius ar kortelė saugomi atskirai. Nepavykus išsaugoti, forma lieka atidaryta su jūsų įvestomis reikšmėmis ir klaidos paaiškinimu.</p>

<h3>Pirmi žingsniai naujoje sistemoje</h3>
<ol>
<li>Numeracija – kol ji neišsaugota, įvykių ir incidentų registruoti negalima.</li>
<li>Bendri – organizacijos pavadinimas, kalba, laiko juosta, sesijos trukmė (atjungimas po neveiklos ir ilgiausia trukmė nuo prisijungimo) ir papildomi adresai, kuriais sistema atsako.</li>
<li>HTTPS sertifikatas – kol neįkeltas organizacijos sertifikatas, naršyklės rodo įspėjimą.</li>
<li>Pašto dėžutė – laiškų gavimas ir siuntimas.</li>
<li>Vartotojai, Sąrašai (asmenys, vykdytojai ir jų terminai, operacinės sistemos, VLAN…), tada sistemos ir serveriai.</li>
<li>Atsarginės kopijos ir Vientisumo patikra – patikrinkite, ar įjungtos.</li>
</ol>

<h3>Vartotojai</h3>
<p><strong>Naujas vartotojas</strong>: vardas, el. paštas, rolė. Išsaugojus parodomas laikinas slaptažodis (tik vieną kartą) – nukopijuokite arba išsiųskite el. paštu. Vartotojo puslapyje: <strong>Sukurti naują laikiną slaptažodį</strong> ir <strong>Panaikinti TOTP susiejimą</strong> (praradus telefoną). Rolė keičiama ir paskyra išjungiama per <strong>Keisti duomenis</strong> – nuimama varnelė „Paskyra aktyvi“, vartotojo įrašai lieka. Sau šių veiksmų atlikti negalima: savo slaptažodį ir TOTP keiskite „Mano paskyroje“. Paskutinio aktyvaus administratoriaus rolės pakeisti ir paskyros išjungti negalima. Tyrėjo, kuris tiria neužbaigtus įvykius ar incidentus arba turi veikiančių pasikartojančių įvykių, išjungti ar padaryti auditoriumi negalima – keitimo formoje rodoma, ką pirma perduoti kitam.</p>

<h3>Numeracija</h3>
<p>Įvykiai ir incidentai numeruojami atskirai: pastovus tekstas (pvz. „ĮV-“, „INC-“) + didėjantis skaičius. Pažymėjus „Kasmet pradėti nuo 1“ sistema pati įterpia metus (INC-2026-1). Lauke „Kitas numeris“ – nuo kurio tęsiama; nuliai priekyje (pvz. 0001) nusako skaitmenų skaičių. Įvykių ir incidentų tekstas turi skirtis, „T-“ ir laužtiniai skliaustai negalimi. Keičiant galima palikti esamus numerius arba perrašyti visus (reikia pažymėti „Suprantu, kad esami numeriai bus pakeisti“) – perrašant pasikeis ir jau NKSC nurodyti numeriai, todėl to reikia vengti; ankstesni numeriai lieka paieškai ir atsakymams į senus laiškus. Nepatvirtinti įvykiai visada numeruojami T-1, T-2… Pasikartojantys įvykiai numeruojami iš tos pačios įvykių eilės, tik numerio gale pridedama žyma (numatyta „PAS“, pvz. ĮV-12-PAS); žymą galima pakeisti arba palikti tuščią.</p>

<h3>Pašto dėžutė ir laiškai</h3>
<p>Puslapyje „Pašto dėžutė“ visi nustatymai – vienoje kortelėje: varnelė „Tikrinti pašto dėžutę“ (kol nepažymėta, laiškai neimami), gavimo būdas ir jo duomenys, kas kiek minučių tikrinti (ne dažniau kaip kas 5 min.; per vieną tikrinimą paimama ne daugiau kaip 20 laiškų, pradedant nuo seniausių, likę – kitų tikrinimų metu), ką daryti su perskaitytais laiškais, nuo kada imti laiškus, priimančio pašto serverio vardas (kuriuo serveriu tikėti, kai jis patvirtina siuntėją: Microsoft 365 – „mx.microsoft.com“, iCloud – „icloud.com“, Gmail – „mx.google.com“) ir savi pašto domenai (pagal juos žymimas išorinis siuntėjas). Du pastarieji privalomi, kai dėžutė tikrinama; savų domenų lauką palikus tuščią įrašomas dėžutės adreso domenas. Ten pat pažymima, kas gauna pranešimus apie naujus laiškus. Perjungus gavimo būdą ir išsaugojus, kito būdo prisijungimo duomenys ištrinami.</p>
<p>Du būdai: <strong>IMAP</strong> (serveris, vartotojas, slaptažodis, aplankas; siuntimui – SMTP serveris, prievadas ir siuntėjo adresas, jungiamasi tuo pačiu vartotoju; kol SMTP serveris neįrašytas, sistema laiškų nesiunčia; ryšys visada šifruojamas – pasirinkus „STARTTLS“ serveris privalo jį pasiūlyti, kitaip laiškai nesiunčiami) arba <strong>Microsoft 365</strong> (Entra registruota programa: nuomotojo ID, programos ID, raktas, dėžutės adresas). Kaip užregistruoti programą ir suteikti jai teises tik vienai dėžutei – žingsnis po žingsnio skyriuje <a href="diegimas.md">Diegimas ir priežiūra</a>, 10 dalyje „Microsoft 365 pašto dėžutės prijungimas“. Teisių per Entra „API permissions“ neduokite – jos galiotų visoms organizacijos dėžutėms. Per tą pačią dėžutę siunčiami ir visi sistemos laiškai. Naudokite dėžutę ar aplanką, skirtą tik pranešimams apie įvykius – kiekvienas ten patekęs laiškas tampa nepatvirtintu įvykiu.</p>
<p>Mygtukai „Tikrinti ryšį su pašto dėžute“ ir „Išsiųsti bandomąjį laišką“ (jis ateina jūsų adresu) tikrina išsaugotus nustatymus. Laiškas, kuris per didelis (daugiau nei 60 MB) arba kurio nepavyksta perskaityti ar įrašyti, praleidžiamas, kad nesustabdytų kitų: dėžutėje jis lieka nepaliestas, o audito žurnale atsiranda įrašas „Laiškas praleistas“ su priežastimi. Taip pat praleidžiamas pačios sistemos išsiųstas laiškas, grįžęs į tą pačią dėžutę (pvz. kai laikinas slaptažodis ar priminimas siunčiamas dėžutės adresu): jis netampa nepatvirtintu įvykiu. Savu laikomas tik laiškas iš sistemos siuntimo adreso, kurio siuntėjas patvirtintas (DMARC ir DKIM); nepatvirtintas laiškas su tuo pačiu adresu priimamas įprasta tvarka.</p>
<p>Skyriuje <strong>Laiškai pranešėjui</strong> – trys laiškai: „Įvykis užregistruotas“, „Tyrėjo atsakymas (veiksmas)“ ir „Paskutinis laiškas įvykiui tapus incidentu“. Kiekvienam nustatoma tema ir tekstas su žymomis (:number, :title, :text, :org, :app). Numeris temoje „[:number]“ būtinas – pagal jį pranešėjo atsakymas prisijungia prie įvykio; jei jo neįrašysite, sistema pridės pati.</p>
<p>Microsoft 365 programos raktas turi galiojimo pabaigą – likus mėnesiui sistema įspėja.</p>

<h3>Priminimai ir NKSC terminai</h3>
<p><strong>Priminimai</strong>: įjungti ar ne, siuntimo laikas, prieš kiek dienų priminti (pvz. „3, 1, 0“), kaip dažnai priminti apie vėluojančius. <strong>NKSC pranešimų terminai</strong>: valandos ir mėnesiai pagal Kibernetinio saugumo įstatymą ir Nacionalinį kibernetinių incidentų valdymo planą, „artėja terminas“ riba procentais. Išjungus priminimus nesiunčiami ir NKSC terminų laiškai; įspėjimai sistemoje ir kalendorius veikia toliau. Administratoriai dar gauna atskirą laišką <strong>Sistemos įspėjimai</strong>: kartą per parą, pusvalandžiu anksčiau už dienos laišką, ir tik kai yra galiojančių sistemos įspėjimų (pašto dėžutė, pašto rakto ar HTTPS sertifikato galiojimas, atsarginės kopijos, vientisumo patikra). Jame – visi tuo metu galiojantys įspėjimai; jis siunčiamas ir išjungus priminimus apie terminus. Kiekvienas sistemos išsiųstas laiškas (priminimas ar įspėjimas) įrašomas audito žurnale: kam, koks laiškas ir kada; neišsiųstas – taip pat.</p>

<h3>SIEM: audito žurnalo įrašų siuntimas</h3>
<p>Skyriuje SIEM įjungiamas audito žurnalo įrašų siuntimas į SIEM ar žurnalų serverį. Kiekvienas naujas įrašas (prisijungimas, peržiūra, keitimas, eksportas) išsiunčiamas iškart, syslog žinute pagal RFC 5424. Seni įrašai nesiunčiami – juos galima eksportuoti puslapyje „Audito žurnalas“. Mygtukas <strong>Išsiųsti bandomąją žinutę</strong> patikrina ryšį (veiksmas <code>siem.test</code>).</p>
<p><strong>Ryšys.</strong> TLS (numatyta, prievadas 6514) – šifruotas, serverio sertifikatas tikrinamas; jei jį išdavė vidinė sertifikatų įstaiga arba jis pasirašytas pats, jos sertifikatą įrašykite į lauką „Serverio CA sertifikatas“. TCP ir UDP – nešifruoti, tik uždaram tinklui; UDP dar ir nepraneša, ar žinutė gauta. Per TLS ir TCP siunčiama po vieną žinutę eilutėje (kiekviena baigiasi eilutės pabaiga), per UDP – po žinutę pakete.</p>
<p><strong>Jei serveris nepasiekiamas</strong>, įrašai nedingsta: sistema atsimena paskutinį išsiųstą įrašą ir serveriui atsiliepus išsiunčia visus praleistus (dalimis, kas minutę). Po 3 nepavykusių bandymų iš eilės atsiranda įspėjimas ir administratoriams išsiunčiamas laiškas; kol nesutvarkyta, kasdien primena laiškas „Sistemos įspėjimai“. Išjungus siuntimą arba pakeitus adresą senam serveriui nebesiunčiama, o naujam – tik nuo pakeitimo atsiradę įrašai. Pats įjungimo, išjungimo ar adreso pakeitimo įrašas (<code>settings.updated</code>) išsiunčiamas: senam serveriui – kaip paskutinė žinutė, naujam – kaip pirma; taip SIEM mato, kas ir kada siuntimą išjungė. Jei senas serveris tuo metu nepasiekiamas, ši paskutinė žinutė neišeina. Per UDP nepristatytos žinutės nepastebimos ir nekartojamos.</p>
<p><strong>Žinutės pavidalas</strong> (JSON formatas; viena eilutė):</p>
<p><code>&lt;110&gt;1 2026-12-12T18:25:03.000Z ikss.imone.lt ikss - event.created - {"app":"ikss","version":"1.0.0","id":1234,"time":"2026-12-12T18:25:03Z","action":"event.created","user_id":7,"user":"Ona Onaitė &lt;ona@imone.lt&gt;","ip":"10.1.2.3","subject_type":"event","subject_id":55,"subject":"ĮV-12 Pavadinimas","method":"POST","path":"/events","data":{…}}</code></p>
<table>
<thead><tr><th>Dalis</th><th>Reikšmė</th></tr></thead>
<tbody>
<tr><td><code>&lt;110&gt;</code></td><td>syslog svarba: grupė 13 (audito žurnalas), lygis 6 (info). <code>&lt;108&gt;</code> – lygis 4 (warning): nepavykę prisijungimai ir pakartotiniai patvirtinimai, nepavykusios kopijos, rasta vientisumo pakeitimų, atmesti įkėlimai, nepavykęs atnaujinimas.</td></tr>
<tr><td>laikas</td><td>Įrašo laikas UTC.</td></tr>
<tr><td>serveris, programa</td><td>Sistemos adreso vardas ir <code>ikss</code>.</td></tr>
<tr><td>veiksmas</td><td>Audito veiksmo kodas (syslog MSGID), tas pats kaip lauke <code>action</code>.</td></tr>
<tr><td><code>id</code>, <code>time</code>, <code>action</code></td><td>Įrašo numeris audito žurnale, laikas UTC ir veiksmo kodas.</td></tr>
<tr><td><code>user_id</code>, <code>user</code>, <code>ip</code></td><td>Kas atliko veiksmą („Vardas &lt;el. paštas&gt;“) ir iš kokio adreso; sistemos pačios veiksmams – <code>console</code> arba tuščia.</td></tr>
<tr><td><code>subject_type</code>, <code>subject_id</code>, <code>subject</code></td><td>Su kuo atliktas veiksmas: rūšis (<code>event</code>, <code>user</code>, <code>system</code>, <code>server</code>…), numeris ir pavadinimas.</td></tr>
<tr><td><code>method</code>, <code>path</code></td><td>Užklausos metodas ir adresas.</td></tr>
<tr><td><code>data</code></td><td>Papildomi veiksmo duomenys (skiriasi pagal veiksmą); slaptažodžių ir kodų čia nebūna.</td></tr>
</tbody>
</table>
<p>CEF formatu tie patys duomenys siunčiami taip: <code>CEF:0|CYBERS.LT|iKSS|versija|veiksmo kodas|veiksmo pavadinimas|svarba|externalId=… rt=… suser=… suid=… src=… requestMethod=… request=… cs1Label=subject cs1=… cs2Label=subjectType cs2=… cn1Label=subjectId cn1=… cs3Label=data cs3=…</code> (svarba 3 arba 6).</p>
<p><strong>Veiksmų kodai</strong> (laukas <code>action</code>):
<code>login</code> – Prisijungė;   <code>login.failed</code> – Nepavykęs prisijungimas;   <code>login.totp_failed</code> – Neteisingas TOTP kodas;   <code>login.lockout</code> – Užblokuota dėl bandymų skaičiaus;   <code>logout</code> – Atsijungė;   <code>session.ended</code> – Sesija nutraukta;   <code>view</code> – Peržiūra;   <code>user.created</code> – Sukurtas vartotojas;   <code>user.updated</code> – Pakeistas vartotojas;   <code>user.admin_recovered</code> – Administratoriaus prieiga atkurta iš serverio;   <code>password.changed</code> – Pasikeitė slaptažodį;   <code>password.reset</code> – Sukurtas laikinas slaptažodis;   <code>password.emailed</code> – Laikinas slaptažodis siųstas el. paštu;   <code>totp.enrolled</code> – Susietas TOTP;   <code>totp.reset</code> – Panaikintas TOTP susiejimas;   <code>totp.recovery_regenerated</code> – Sukurti nauji atsarginiai kodai;   <code>reauth.failed</code> – Nepavykęs pakartotinis patvirtinimas;   <code>settings.updated</code> – Pakeisti nustatymai;   <code>system.created</code> – Sukurta sistema;   <code>system.updated</code> – Pakeista sistema;   <code>list.created</code> – Sąrašo reikšmė įrašyta;   <code>list.updated</code> – Sąrašo reikšmė pakeista;   <code>server.created</code> – Sukurtas serveris;   <code>server.updated</code> – Pakeistas serveris;   <code>event.created</code> – Užregistruotas įvykis;   <code>event.updated</code> – Pakeistas įvykis;   <code>event.closed</code> – Įvykis uždarytas;   <code>event.reopened</code> – Įvykis atidarytas iš naujo;   <code>event.assigned</code> – Pakeistas įvykio tyrėjas;   <code>recurrence.created</code> – Pradėtas įvykio kartojimas;   <code>recurrence.stopped</code> – Sustabdytas įvykio kartojimas;   <code>recurrence.assigned</code> – Pakeistas pasikartojančio įvykio tyrėjas;   <code>action.added</code> – Įrašytas veiksmas;   <code>task.closed</code> – Užduotis atlikta;   <code>indicator.added</code> – Pridėtas indikatorius;   <code>indicator.removed</code> – Pašalintas indikatorius;   <code>package.added</code> – Įdiegtas PĮ paketas;   <code>package.updated</code> – Pakeista PĮ paketo versija;   <code>package.removed</code> – Pašalintas PĮ paketas;   <code>artifact.added</code> – Įkeltas artefaktas;   <code>artifact.downloaded</code> – Atsisiųstas artefaktas;   <code>artifact.download_failed</code> – Artefakto atsisiųsti nepavyko;   <code>artifact.checked</code> – Patikrintas artefakto vientisumas;   <code>artifact.removed</code> – Artefaktas pažymėtas pašalintu;   <code>nksc.reported</code> – Patvirtintas pranešimas NKSC;   <code>nksc.requested</code> – Įrašytas NKSC paprašytos ataskaitos terminas;   <code>profile.notifications</code> – Pakeistas priminimų kopijų gavimas;   <code>numbering.updated</code> – Pakeista numeracija;   <code>mail.received</code> – Gautas laiškas;   <code>mail.confirmed</code> – Nepatvirtintas įvykis patvirtintas;   <code>mail.attached</code> – Laiškas prijungtas prie įvykio;   <code>mail.rejected</code> – Nepatvirtintas įvykis atmestas;   <code>mail.restored</code> – Atmestas nepatvirtintas įvykis grąžintas;   <code>mail.reporter_notified</code> – Pranešėjui išsiųstas atsakymas apie užregistruotą įvykį;   <code>mail.skipped</code> – Laiškas praleistas;   <code>mail.tested</code> – Patikrintas ryšys su pašto dėžute;   <code>mail.send_tested</code> – Išsiųstas bandomasis laiškas;   <code>mail.notice_sent</code> – Išsiųstas sistemos laiškas;   <code>mail.notice_failed</code> – Sistemos laiško išsiųsti nepavyko;   <code>export</code> – Eksportas į failą;   <code>tls.uploaded</code> – Įkeltas HTTPS sertifikatas;   <code>tls.rejected</code> – Įkeltas HTTPS sertifikatas atmestas;   <code>backup.created</code> – Padaryta atsarginė kopija;   <code>backup.failed</code> – Atsarginės kopijos padaryti nepavyko;   <code>backup.requested</code> – Užsakyta atsarginė kopija;   <code>backup.downloaded</code> – Atsisiųsta atsarginė kopija;   <code>backup.restored</code> – Atkurta iš atsarginės kopijos;   <code>backup.s3_uploaded</code> – Atsarginė kopija nusiųsta į S3 saugyklą;   <code>backup.s3_failed</code> – Atsarginės kopijos nusiųsti į S3 saugyklą nepavyko;   <code>backup.s3_fetched</code> – Atsarginė kopija parsisiųsta iš S3 saugyklos;   <code>s3.created</code> – Įrašytas S3 serveris;   <code>s3.updated</code> – Pakeisti S3 serverio duomenys;   <code>s3.deleted</code> – Pašalintas S3 serveris;   <code>transfer.started</code> – Pradėtas perkėlimas tarp saugyklų;   <code>transfer.finished</code> – Perkėlimas tarp saugyklų baigtas;   <code>transfer.cancelled</code> – Perkėlimas tarp saugyklų sustabdytas;   <code>transfer.delete_failed</code> – Perkeliant nepavyko pašalinti failo iš senos saugyklos;   <code>backup.s3_purged</code> – Ištrinti kopijų dublikatai iš S3 serverio;   <code>integrity.downloaded</code> – Atsisiųstas vientisumo patikros failas;   <code>integrity.requested</code> – Paprašyta vientisumo patikros;   <code>integrity.checked</code> – Atlikta vientisumo patikra;   <code>siem.tested</code> – SIEM ryšio patikra;   <code>audit.pruned</code> – Ištrinti pasenę audito žurnalo įrašai;   <code>audit.compacted</code> – Atlaisvinta audito žurnalo vieta;   <code>db.duplicates_merged</code> – Atnaujinant sutvarkyti pasikartojantys įrašai;   <code>update.requested</code> – Įkelta nauja versija diegti;   <code>update.rejected</code> – Įkeltas versijos failas atmestas;   <code>update.finished</code> – Atnaujinimas baigtas;   <code>system.wiped</code> – Viskas ištrinta (tuščias diegimas);   <code>wipe.failed</code> – Bandymas viską ištrinti su netinkamu raktu .</p>
<p><strong>Pavyzdžiai SIEM sistemoms.</strong> Tai atspirties taškai – pritaikykite savo sistemos versijai; su konkrečiomis SIEM versijomis jie nebandyti.</p>
<ul>
<li><strong>Elastic / OpenSearch (Logstash):</strong> <code> filter { grok { match =&gt; { "message" =&gt; "&lt;%{POSINT:pri}&gt;1 %{TIMESTAMP_ISO8601:ts} %{NOTSPACE:host} ikss - %{NOTSPACE:action} - %{GREEDYDATA:body}" } } json { source =&gt; "body" target =&gt; "ikss" } } </code></li>
<li><strong>Splunk</strong> (props.conf): <code> [ikss] SHOULD_LINEMERGE = false | TIME_PREFIX = ^&lt;\d+&gt;1\s | SEDCMD-ikss = s/^[^{]+// | KV_MODE = json </code> (kiekvienas nustatymas – atskiroje eilutėje).</li>
<li><strong>Microsoft Sentinel</strong> (KQL): <code> Syslog | where ProcessName == "ikss" | extend d = parse_json(SyslogMessage) | project TimeGenerated, action = tostring(d.action), user = tostring(d.user), ip = tostring(d.ip), subject = tostring(d.subject) </code></li>
<li><strong>Wazuh</strong> (dekoderis): <code> &lt;decoder name="ikss"&gt;&lt;prematch&gt; ikss - \S+ - &lt;/prematch&gt;&lt;plugin_decoder offset="after_prematch"&gt;JSON_Decoder&lt;/plugin_decoder&gt;&lt;/decoder&gt; </code>; taisyklėse naudokite <code>&lt;decoded_as&gt;ikss&lt;/decoded_as&gt;</code> ir laukus <code>action</code>, <code>user</code>, <code>ip</code>.</li>
<li><strong>QRadar, ArcSight:</strong> pasirinkite CEF formatą – šios sistemos jį supranta be papildomo aprašo (QRadar – žurnalo šaltinio tipas „Universal CEF“).</li>
</ul>

<h3>Artefaktai ir S3 saugyklos</h3>
<p>Skyriuje <strong>Artefaktai</strong> – vieno failo dydžio riba ir kur dedami nauji failai: šio serverio tome arba S3 saugykloje (S3 serveriai įrašomi skyriuje S3 saugyklos, įrašant ryšys patikrinamas). Keičiant saugyklą galima perkelti ir jau įkeltus failus – perkėlimas vyksta fone, kiekvienas failas patikrinamas.</p>
<p>S3 saugykloje laikomi artefaktai į iKSS atsargines kopijas neįeina – jų kopijomis reikia pasirūpinti pačioje S3 saugykloje.</p>

<h3>Sąrašai</h3>
<p>Puslapyje Sąrašai – reikšmės, iš kurių renkamasi formose. Esama reikšmė keičiama mygtuku <strong>Redaguoti</strong> jos eilutėje, tada <strong>Išsaugoti</strong> arba <strong>Atšaukti</strong>. <strong>Nauja reikšmė</strong> – mygtukas po lentele: atsiranda eilutė su visais tos reikšmės laukais. Toks pat pavadinimas tame sąraše (ir kitomis raidėmis) laikomas klaida. Reikšmės netrinamos: nuėmus „Naudojama“ reikšmė nebesiūloma, bet lieka ten, kur jau įrašyta; pervadinta pasikeičia visur. Prie reikšmės, kuri po sukūrimo buvo keista, rodoma nuoroda <strong>istorija</strong> – visi jos pakeitimai: kas, kada, kas buvo ir kas tapo.</p>
<p>Nebenaudojama reikšmė formose nebesiūloma; jei formoje ją įrašote ranka tokiu pačiu pavadinimu, ji vėl tampa naudojama.</p>
<p>Ypatingi sąrašai: <strong>Įvykių tipai</strong> – žymos „Reikalauja taksonomijos“ ir „Naudojama SSP“ (užrakinamos, kai jau yra to tipo įvykių) ir „Gali kartotis“ (keičiama bet kada); tipai „Saugumo įvykis, reikalaujantis tyrimo“ ir „Pasikartojantis įvykis“ įdiegti su sistema ir nekeičiami; <strong>Vykdytojai</strong> – užduočių terminai dienomis; <strong>VLAN</strong> – numeris, potinklis ir šliuzas (serverio formoje VLAN tik pasirenkamas iš šio sąrašo, naujas kuriamas čia); <strong>Domenai</strong> – AD serveriai (vienas Master); <strong>Indikatorių laukai</strong> – lauko tipas; <strong>Architektūros elementai</strong> – sluoksnis schemoje iš pastovaus sąrašo (naujam elementui galima „Pagal pavadinimą“).</p>

<h3>Atsarginės kopijos ir atkūrimas</h3>
<p>Kopija daroma kasdien nustatytu laiku arba mygtuku „Daryti kopiją dabar“. Joje – duomenų bazė, šio serverio artefaktai, programos raktas ir įkeltas sertifikatas; visa kopija – vienas užšifruotas failas. Galima laikyti nurodytą skaičių naujausių kopijų ir siųsti dublikatus į S3 saugyklą.</p>
<p>Kopija užšifruota artefaktų pagrindiniu raktu, kuris į kopiją nededamas. Be jo kopijos atkurti neįmanoma – laikykite raktą atskirai nuo kopijų.</p>
<p>Atkuriama viena komanda serveryje (aprašyta puslapyje „Atsarginės kopijos“ ir skyriuje <a href="diegimas.md">Diegimas ir priežiūra</a>); tinka ir tuščiam, ką tik įdiegtam serveriui. Prieš keisdama duomenis komanda patikrina visą kopiją.</p>

<h3>Vientisumo patikra, sertifikatas, atnaujinimas</h3>
<ul>
<li><strong>Vientisumo patikra</strong> – kasdien tikrina, ar programos failai nepakeisti (atskiras konteineris be tinklo; laiką ar išjungimą keičia kortelė „Tvarkaraštis“, numatyta 03:00). Mygtukas „Tikrinti dabar“ rodo eigą (užklausa, tikrinami failai, rezultatas), baigus puslapis atsinaujina pats. Patikimesnei patikrai iš kito kompiuterio – atsisiunčiamas tikrintojas (Windows, macOS, Linux). Radus neatitikimų ir jų nedarius patiems – elkitės kaip įsilaužimo atveju.</li>
<li><strong>HTTPS sertifikatas</strong> – įkeliamas sertifikatas ir raktas; prieš įjungiant tikrinama, ar jie tinka vienas kitam, vardui ir ar grandinė tvarkinga. Įsigalioja iškart.</li>
<li><strong>Atnaujinimas</strong> – įkeliami du failai (versija ir kontrolinė suma su parašu). Nutrūkus ryšiui įkėlimas tęsiamas nuo tos vietos, kur sustojo. Atnaujinti galima tik po švarios vientisumo patikros; prieš diegiant padaroma kopija, o nepasileidus naujai versijai grąžinama ankstesnė.</li>
<li><strong>Ištrinti viską</strong> (puslapyje „Atsarginės kopijos“) – lieka tuščias diegimas: ištrinami visi duomenys, vartotojai (ir trinantysis) bei audito žurnalas; atsarginės kopijos – tik pažymėjus atskirą varnelę. Reikia pagrindinio rakto; atšaukti neįmanoma. Pirmas administratorius po to kuriamas serveryje komanda <code>ikss:admin</code>.</li>
</ul>

<h3>Audito žurnalas</h3>
<p>Audito žurnale – prisijungimai, nesėkmingi bandymai, nustatymų ir vartotojų pakeitimai, eksportai, artefaktų atsisiuntimai ir kiti svarbūs veiksmai su vartotoju, IP adresu ir laiku. Įrašų pakeisti ar ištrinti po vieną negalima. Žurnalas saugomas ribotą laiką: puslapių peržiūros – iki 6 mėnesių, visi kiti įrašai – iki 24 mėnesių (nustatymų skyriuje Audito žurnalas terminus galima sutrumpinti); senesni įrašai ištrinami kartą per parą, o pats valymas įrašomas į žurnalą. Ten pat mygtukas „Atlaisvinti vietą“ grąžina diskui po valymo likusią vietą. Ilgiau saugoti žurnalą galima tik išorėje – siunčiant jį į SIEM. Galima filtruoti pagal laikotarpį, vartotoją ir veiksmą bei ieškoti pagal objektą, adresą ar IP. Puslapių peržiūros rodomos tik pažymėjus „rodyti ir puslapių peržiūras“.</p>

<h2 id="patarimai">Dažni klausimai</h2>

<h3>Neleidžia uždaryti įvykio ar baigti tyrimo</h3>
<p>Yra neatliktų užduočių – pažymėkite jas atliktomis. Incidente dar gali trūkti patvirtintų privalomų pranešimų NKSC.</p>

<h3>Suklydau veiksmo tekste</h3>
<p>Veiksmų keisti negalima – tai sąmoningas sprendimas, kad eiga būtų patikima. Įrašykite naują veiksmą su pataisymu (galima per „Atsakyti“ į klaidingą veiksmą).</p>

<h3>Nematau mygtuko „Keisti duomenis“</h3>
<p>Keisti gali tik įvykio tyrėjas ir administratorius, ir tik kol įvykis atviras (incidentas – kol tiriamas). Uždarytą įvykį pirma reikia atidaryti iš naujo. Įvykio, iš kurio užregistruotas incidentas, atidaryti gali tik administratorius.</p>

<h3>Išsaugant parodė raudoną lentelę su dviem reikšmėmis</h3>
<p>Tą patį lauką tuo pačiu metu pakeitė kitas žmogus. Jūsų pakeitimai dar neišsaugoti: pasirinkite „Išsaugoti mano“ arba „Palikti kito“. Plačiau – skyriuje „Įvykiai“, dalyje „Kai tą patį įrašą keičia du žmonės“.</p>

<h3>Reikia perduoti įvykį kitam tyrėjui</h3>
<p>Paprašykite administratoriaus – jis pakeis tyrėją per „Keisti duomenis“.</p>

<h3>Pakeičiau telefoną</h3>
<p>„Mano paskyra“, kortelė „Antras veiksnys (TOTP)“ → <strong>Panaikinti susiejimą</strong>: įveskite slaptažodį ir kodą iš senos programėlės (arba atsarginį kodą), prisijungę iš naujo susiekite naują programėlę. Jei nėra nei telefono, nei atsarginio kodo – kreipkitės į administratorių.</p>
