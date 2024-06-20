# Funkcionalnosti

Funkcionalnosti backenda obsegajo shranjevanje in obdalavo podatkov.

## Podatki:
* Naslovi polnilnic
* Polnilniške postaje
* Polnilniški moduli
* Tipi povezav modulov
* Status polnilnice
* Uporabniki

# Način uporabe

## Obdelava uporabniških podatkov

Če želimo poslati podatke o prijavi in registraciji moramo klicati `elektropolnilnice.eu/users/login` oziroma `elektropolnilnice.eu/users/register`. S tem se opravi POST operacija in podatki kot so uporabniško ime in geslo se obdelata in shranita v bazo.

Če bi se želeli odjaviti bi morali klicati `elektropolnilnice.eu/users/logot` kar izbriše uporabniško sejo in odjavi uporabnika.

## Obdelava podatkov polnilnic

Če bi želeli pridobiti katerega izmed zgornjih tipov podatkov bi klicali npr. `elektropolnilnice.eu/address/` ali pa `elektropolnilnice.eu/connection/` (tudi `.../connectionType/, .../elektroPolnilnice/`). Te poizvedbe pridobijo vse podatke ki so na voljo. Če bi želeli točno določen podatek bi mogli dodati id tega objecta (primer: `elektropolnilnice.eu/address/dhqpsdn3fsda542` POMEMBNO: potrebno je vedet id podatka, ki ga želimo pridobit).

Ker podatke vstavljamo preko administracijske aplikacije ([več o njen na tem naslovu](https://github.com/iMinusPlus/polnilnice-app/wiki)), so pripravljene tudi naslednje operacije. 
* Odstranitev podatka z uporabo enega izmed zgornjih naslovov ter dodano končnico `/app/remove` (primer uporabe: `elektropolnilnice.eu/users/app/remove`)
* Dodajanje ali posodobitev podatka z uporabo enega izmed zgornjih naslovov ter dodano končnico `/app`

Pri slednjih dveh se sklepa da ima vsebina pridobljenih podatkov podan `id`





