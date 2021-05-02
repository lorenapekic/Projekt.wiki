# Operativne procedure

Sastanci među članovima redovito se održavaju tri puta tjedno, u terminima koji odgovaraju svim članovima koji su potrebni na zadanom sastanku. Sljedeća tablica opisuje pojedine sastanke koji se vrše tijekom tjedna, njihov cilj, vrijeme izvođenja, platforma i način na koji se izvodi te sudionici koji su dužni biti prisutni na sastanku.

| Cilj sastanka | Vrijeme | Platforma | Sudionici |
| ------------- | ------------- | ------------- | ------------- |
| Praćenje napretka projekta | Ponedjeljak | Messenger - poruke | svi članovi |
| Dijeljenje zadataka, iznošenje ideja | Četvrtak | Discord - glasovni poziv | svi članovi |
| Rad na projektu, mišljenja i zaključci | Subota | Messenger - poruke | svi članovi |
| *Debuggiranje, rad na kodu | Po potrebi | Discord - glasovni poziv/dijeljenje zaslona | Član koji treba pomoć + dostupni članovi |

*Nakon izvanrednih sastanaka u kojem određeni članovi rade na programskom problemu, sam problem te način na koji se riješio dokumentira se u [[Problemima|Problemi]].

# WBS stablo

<details>
<summary>Prikaži</summary>
<a href="WBS stablo"><img src="https://user-images.githubusercontent.com/46602207/116788297-139a3400-aaa9-11eb-9bde-4e3f1aa6b355.jpg" height="800" width="1000" ></a><p>
</details>

# PERT dijagram

<details>
<summary>Prikaži</summary>
<a href="PERT dijagram"><img src="https://user-images.githubusercontent.com/46602207/116788618-e484c200-aaaa-11eb-8391-173719219731.png" height="400" width="600" ></a><p>

Ovdje je prikazana PERT tablica sa predviđenim vremenom za svaki pojedini zadatak. Ukupno trajanje rada na projektu iznosilo bi 175 sati, u slučaju bez kašnjenja na zadacima.

| Oznaka | Ime | Trajanje | Početno apsolutno vrijeme |Završno apsolutno vrijeme | Kritični put | Preduvjeti |
| ------------- | ------------- |------------- | ------------- |------------- | ------------- |------------- |
| A | Planiranje i specifikacija zahtjeva | 6h | 0 | 6 | * | / |
| B | Dizajn likova | 6h | 6 | 12 | * | A |
| C | Dizajn itema | 20h | 6 | 26 |  | A |
| D | Dizajn izbornika | 16h | 6 | 22 |  | A |
| E | Dizajn mape i okruženja | 12h | 6 | 18 |  | A |
| F | Animacije likova | 24h | 12 | 36 | * | B |
| G | Programiranje nasumičnog generiranja sobe | 15h | 18 | 33 |  | E |
| H | Programiranje kretanja | 12h | 36 | 48 |  | F |
| I | Programiranje borbe | 17h | 36 | 53 |  | F |
| J | Programiranje interakcije s predmetima | 20h | 36 | 56 | * | C, D, F |
| K | Programiranje mogućnosti pauziranja i nastavljanja | 3h | 33 | 36 |  | D, G |
| L | Snimanje/pronalaženje i ukomponiranje zvučnih efekata | 24h | 56 | 80 | * | H, I, J, K |
</details>

# Dijagram korištenja (use case diagram)
<details>
<summary>Prikaži</summary>
<a href="Use case dijagram"><img src="https://user-images.githubusercontent.com/46602207/116789350-af7a6e80-aaae-11eb-8d73-f35aed958a10.jpg"  ></a><p>
</details>

# Dijagram aktivnosti (activity diagram)
<details>
<summary>Prikaži</summary>
<a href="Activity dijagram"><img src="https://user-images.githubusercontent.com/46602207/116827530-a61a0080-ab99-11eb-81ad-e48901d7242a.png"  ></a><p>
</details>

# Dijagram razreda (class diagram)
<details>
<summary>Prikaži</summary>
<a href="Class dijagram"><img src="https://user-images.githubusercontent.com/77245673/116794168-5967f400-aacb-11eb-9467-f6efaf1ff6d3.png"></a>
</details>


# Tehničko oblikovanje
### Arhitektonski obrazac
Pri izradi igrice koristit ćemo se arhitektonskim obrascem poznatim pod nazivom MVVM arhitektura. **Model-view-viewmodel** (MVVM) softverski je arhitektonski obrazac koji će nam olakšati odvajanje razvoja grafičkog korisničkog sučelja igrice od razvoja poslovne logike ili back-end logike. Tako ćemo podijeliti zadatke u grupi kako bi se određeni članovi više usredotočili na grafički dio izrade koda, a ostali na logici iza programa.