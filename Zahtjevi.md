## Glavni izbornik
Pri uključenju igrice prvi ekran koji dočeka igrača je izbornik u kojem igrač ima izbor započeti igricu (pri čemu može namjestiti težinu igrice i odabrati dizajn glavnog lika kojim igrač upravlja), izaći iz igrice ili otići u postavke.

## Postavke
Igrač ima mogućnost pristupiti postavkama dok je u izborniku, te tijekom same igrice. U postavkama igrač može namjestiti jačinu zvuka.

## Mapa

## Glavni lik
Glavnog lika predstavlja mačka kojom igrač može kontrolirati putem određenih tipki na tipkovnici. Osim kretanja u četiri smjera (sjever, istok, jug i zapad), glavni lik može napadati neprijatelje, opremiti izabrano oružje putem inventara, te iskoristiti napitak koji povisi zdravlje glavnom liku.

## Neprijatelji
Postoji četiri vrste neprijatelja koji se razlikuju svojim grafičkim dizajnom. Svaka vrsta neprijatelja ima svoj vlastiti način napada i statistiku (jačina napada, zdravlje, brzina). Što je igrač bliže zadnjoj sobi na mapi, to je veći broj neprijatelja prisutan u sobi. Svaki od neprijatelja bit će prikazan svojom instancom klase.

## Inventar
Inventar predstavlja funkciju kojom igrač tijekom igre može spremiti određeni broj predmeta, točnije napitaka za nadopunjavanje zdravlja, te može vidjeti broj novčića koji posjeduje.

## Sistem zdravlja
Glavni lik, kao i svaki od generiranih neprijatelja, sadrži određen broj bodova koji predstavljaju njegovo zdravlje. Kada glavni lik primi udarac, njegovi bodovi zdravlja (HP - _health points_) se smanje za broj bodova koji predstavlja jačinu napada tog neprijatelja. Isto tako vrijedi da kada glavni lik udari neprijatelja, njegov HP će se smanjiti za broj bodova koji predstavlja jačinu napada oružja koji glavni lik trenutno ima opremljenog. Kada broj HP-a glavnog lika dostigne nulu, tada on "umre", tj. igrač izgubi igricu i pojavi mu se _Game over_ zaslon. Cilj igre je izbjeći taj scenarij, stoga postoje napitci koje igrač može kupiti sa novčićima u trgovini. Putem inventara igrač može iskoristiti te napitke kako bi nadopunio svoje zdravlje, tj. povećao si broj HP-a.

## Oružja

## Trgovina

## Game over zaslon
Kada glavni lik izgubi sve svoje bodove zdravlja, igrač izgubi igricu te mu se pojavi _Game over_ zaslon. Isti se zaslon pojavi i u slučaju da igrač pobjedi igricu, odnosno glavni lik uspije doći do zadnje sobe u kojoj ubi glavnog neprijatelja. Na ovom zaslonu prikažu se dva izbora igraču - "Play again" i "Exit". Ako igrač klikne na "Play again", prikazat će mu se glavni izbornik gdje će moći ponovno pokrenuti igricu. U suprotnom, ako igrač se odluči za gumb "Exit", on će izaći iz igrice.