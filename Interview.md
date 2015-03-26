## Interview proces
_Dana 17.03.2015, obavili smo intervju sa gospodinom Deanom Čupovićem, klijentom koji je zatražio softver za obračun plata._


    

**-Da li želite sistem koji će vršiti obračune plata za određenu firmu, ili želite generički sistem koji se može koristiti za različite primjene?**

> _Sistem nije namijenjen za jednu firmu. Dakle želim generički sistem, koji će se moći koristiti za obračun plata za različite firme._

**-Da li posjedujete već neki informacioni sistem za obračun?**

> _Ne, ne posjedujemo. Koristili smo dosad tabele u excelu._

**-Šta želite postići uvođenjem ovog informacionog sistema?**

> _Želimo omogućiti pristup sistemu sa više računara, i centralizovane podatke, da ne moramo ručno kopirati podatke s jednog na drugo mjesto._

**-Možete li nam objasniti kako se vrši obračun plate? Da li je početna vrijednost od koje se obračunava fiksna ili se računa(prema koeficijentu, broju sati), i kako dolazimo do tih podataka?**

> _Obračun se vrši polazeći od neto plate.Ulazni podatak je neto plata zaposlenika (npr. 1000 KM). Na osnovu fonda sati u mjesecu (npr. 22 radna dana = 176 sati) izračunamo satnicu (1000/176)._
> _Satnica se množi sa raznim kategorijama rada._
> _Stvarni rad: 160 sati -> 160 * satnica = X KM_
> _Bolovanje: 16 sati -> 16 * satncia * 80% = Y KM_
> _..._
> _Sve to skupa je "tekući rad". 
> Dakle,ulaz u sistem je neto plata (broj _radnih _dana*sati_dnevno*satnica+topli_obrok)._

 
**- Koje vrste doprinosa na platu se obračunavaju, i koliko su njihove stope (procenti)?**

> To ćete raditi po zakonu, dakle imamo sve tišične doprinose koji su zakonski propisani.

**-Kako se obračunava topli obrok?**

>  Obračunava se za dane stvarno provedene na poslu. Dakle množi se broj radnih dana radnika*dnevni topli obrok.
 
**-Postoji li u propisima o doprinosima neka greška, odnosno propust, na koji naš sistem treba obratiti pažnju?**

> _Ne, vodite se nekih osnovnih principa kako zakon propisuje._

**-Koje vrste dodataka na platu imate? Kolike su njihove stope(Minuli rad, prekovremeni rad...)?**

> _Minuli rad mora da se evidentira po zakonima.Mora biti evidentiran na platnoj listi.Zakonski propis je da se obračunava na 0.6 % za svaku godinu punog radnog staža.Prvo ćete obračunati ove osnovne elemente plate:stvarni rad, bolovanje, godišnji odmor itd.Na taj iznos, npr. ako covjek ima 10 godina radnog staza, 10*0.6=6%, , se dodaje tih 6% i to je ukupni neto iznos koji dalje obračunavate._
> _Tekući rad i minuli rad je neto plata iz koje računamo bruto platu, doprinose i porez._

**-Da li trebaju biti uključene opcije i za odbijanje od plate?**

> _Ne. Ne trebaju ni stimulacije._

**-Koliko i ko su korisnici softvera? Da li želite različite prikaze za različite korisnike? Da li će pristup imati samo računovodioc ili će pristupati menadžer firme, upravitelj?**

> _Imate operatere koji to koriste, unose podatke i obračunavaju platu.Samo treba imati nekog administratora koji ima puno pravo nad sistemom, koji može dodati korisnike i pošto smo rekli da sistem može koristiti više firmi, administrator može dodavati nove firme za koje se obračunava plata._

**-Koje sve vrste izvještaja trebaju? Mjesečna specifikacija? Pregled prijašnjih isplata? Šta izvještaju trebaju sadržavati?**

> _Trebate napraviti platnu listu na kojoj će biti svi elementi obračuna.Da se još malo vratimo na obračun, što se tiče poreza treba da vodite računa o ličnom odbitku.Svaki čovjek ima svoj koeficijent ličnog odbitkakoji je minimalno 1, ako ima elemente po kojima može imati veći koeficijent onda može imati 1.5 , 2 itd.Koeficijnet se množi sa 300 i oduzima se od neto plate.Znači ako je plata 1000 KM a koeficijent 1, to znači 1*300=300KM, a 1000-300=700KM, i to je osnovica za obračun poreza.Porez je 10%, u ovom slučaju i to znači 70 KM poreza.Taj iznos od 1000KM se umanjuje za 70KM i ono šta ide čovjeku na ruke je 930KM._
> _Treba napraviti platnu listu koja će sadržavati sve ove elemente, sve kategorije po kojima je čovjek radio.Ne treba recimo da sadrži bolovanje ako čovjek nije bio na bolovanju (može, ali nije neophodno), minuli rad, neto platu, doprinose, bruto plata, treba da se vidi koliki je lični odbitak, topli obrok._

**-Da li noćnu smjenu treba uzeti u obzir za dodatke, negdje se noćna smjena obračunava drugačije u odnosu na dnevnu?**

> _Za noćni rad se računa, recimo uvećano 50% ali to su ove kategorije što smo rekli ranije.Treba navesti kategorije stvarni rad 160 sati te odgovrajući iznos, zatim noćni rad 10 sati te iznos, za godišnji odmor sati i iznos...To su elemnti koji trebaju biti na platnoj listi, pored osnivnih podataka o čovjeku, imena i prezimena._

**-Trebaju li biti izvještaji na nivou čitave kompanije?**

> _Da.Elementi za obrazac 2001, to pogledajte na stranici poreske uprave FBiH.Ne morate praviti obrazac 2001 da izgleda tačno onako kako su oni specificirali, nego da se mogu napisati svi potrebni elementi, što je nekih 10-ak cifri ukupno, tu spadaju ukupni doprinosi isl., dakle to je neki globali izvještaj._
> _Treba spisak svih zaposlenika.Obračunska lista plata.Na njoj trebaju biti izlistani svi ljudi, bruto iznos plate, doprinosi iz plate, doprinosi na platu, neto iznos (prije i poslije oporezivanja), porez._

**-Treba li neki izvještaj na godišnjem nivou neki izvještaj?**

> _Možete isti izvještaj kao prethodni samo na godišnjem nivou.GIP i MIP obrazac ne trebate._
> _Također, trebate napraviti raspoređivanje doprinosa,koje iznose treba uplatiti... postoje načini kako se uplaćuju koji doprinosi.Recimo PIO se uplaćuje na federalni račun, doprinos za zdravstvo se uplaćuje u odnosu  ...89.8 % ide na kanton a 10.2 % na federaciju.Što se tiče doprinosa za zaposlenot, 30% ide na federaciju a 70% na kanton.Dakle potrebno je na osnovu samog obračuna da možemo dobiti te iznose, koji se mogu zatim uplatit_.

**-Da li se oni uplaćuju mjesečno?**

> _Da. Dužnost je da se prilikom svakog obračuna plata isplate..da se svi ti doprinosi isplate (dozvoljeno kasnjenje mjesec dana)_

**-Trebamo li voditi računa o regresu?**

> _Ne treba._

**-Želite li neke nefunkcionalni zahtjevi?**

> _Objasnite mi sta su to nefunkcionalni zahtjevi._

**-Da li zbog nekog razloga želit neku konkretnu vrstu baze podataka (tipa mysql)?**

> _Ne, pošto se ja ne razumijem u  baze podataka._

**-Nemate nikakav dogovor s nekim ili tako nešto?**

> _Ne.Samo je bitno da se sistem može izvršavati na Windowsu._

**-Da li je potrebna obuka radnika za korištenje softvera?**

> _Ljudi znaju obračunavati plate, te nije potrebna obuka._

**-Da li su neki dijelovi sistema podložni čestim promjenama? Kojim? Da li očekujete proširenje sistema?**

> _Za sada nema planova, ako bude potrebe to ćemo posebno ugovarati._

**-Koliko vremena imamo da završimo projekta?**

> _Do kraja semstra._
