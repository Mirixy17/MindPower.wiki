**4 faze izrade programa:**

1. pisanje izvornog koda - integrated development enviroment, _.cpp_

2. prevođenje izvornog koda - pregled sintakse, ispis upozorenja aka pogresci pri prevođenju - _compile-time errors_ = rezultat je datoteka OBJECT CODE _.o_ / _.obj_

3. povezivanje u izvedbeni kod - povezivanje koda s _library_ = gotovim podacima/funkcijama, povezivanjem se provjerava mogućnost realizacije koda, 
- pogreske pri izvođenju - _link time errors_ - nakon ispravljanja njih slijedi ponovno prevođenje i povezivanje = rezultat IZVEDBENI KOD 
- pogreske pri izvođenju - _run time errors _- debugger

4. testiranje programa 


Int main():

main() je GLAVNA FUNKCIJA, izvođenje svakog programa počinje naredbama koje se nalaze u njoj, svaki program mora imati točno jednu main() funkciju 
int = integer - cijeli broj, on ispred _main() _ukazuje na to da ce main() po zavrsetku izvođenja naredbi i funkcija vratiti cijeli broj
 main() se pokreće iz nekog operacijskog sustava što znači da se njegov rezultat vraća operacijskom sustavu 
() - unutar njih trebali bi doći opisi podataka koji se iz operacijskog sustava prenose u main() 
ti podaci = argumenti ili parametri int main() (int argc, char*arg[]) **argc 1. argument i broj parametra koji se prenosi programu iz radne okoline unutar koje je program pokrenut ** 

{} - blok naredbi, ; - kraj naredbe, nakon toga nove
#include <iostream>  - ukljucivanje biblioteke <iostream>, u njoj nalazi se izlazni tok _output stream_ te funkcije koje omogucavaju ispis podataka. Nije naredba C++-a vec pretprocesorskoj naredbi, sve PPC naredbe pocinju znakom #
<iostream> je datoteka zaglavlja, header file
_using namespace std_ i _using namespace_ - namespace - imenik, std - imenik + funkcije iz iostream
Imenici uvedeni da se izbjegne istoimenih razlicitih funkcija iz razlicitih biblioteka








``#include <iostream>``
``using namespace std;``

``int main()``
``{``
	``**int a, b, c;**``

	``cout << "Upisi prvi broj:";``
	``cin >> a;``

	``cout << "Upisi drugi broj:";``
	``cin >> b;``

	``c = a + b;``

	``cout << "Njihov zbroj je:" << c << endl;``

``}``

kljucnom rijeci int deklarirali smo _a, b i c_ kao cijelobrojne, tipa int. Deklaracijom smo pridijelili simbolicko, nama razumljivo i lako pamtljivo ime memorijskom prostoru u koji ce se pohranjivati vrijednost tih varijabli. 

cin - definiran u iostreamu. Podaci s tipkovnice upucuju se u memoriju varijabli 

raspon int varijabli - 32767 -  -32768 - unos veceg/manjeg broja daje krivi rezultat.

komentari //  , /*  */  


`int main()`
`{`
	`// pogreska: nepravilno razdvojeni niz`
	`cout << "Pojavom jezika C++ ostvaren je \`
		     `tisucljeci san programera" << endl;`
	`return 0;`

`}`

Backslash \  - da uoci da se niz nastavlja u drugom redu
bolja alternativa

int main()
{
	// pogreska: nepravilno razdvojeni niz
	cout << "Pojavom jezika C++ ostvaren je "
		     "tisucljeci san programera" << endl;
	return 0;

}


#include <iostream> 

using namespace std;

int main()
{
	// pogreska: nepravilno razdvojeni niz

	cout << "Pojavom jezika C++ ostvar"
"en je tisucljeci san programera" << endl;

	return 0;

}



Moguce je vise naredbi napisati u jednom retku ali je jako NECITLJIVO:

#include <iostream> 

using namespace std;

int main()
{
	int a, b, c; cout << "Upisi prvi broj:"; cin >> a;
	cout << "Upisi drugi broj"; cin >> b; c = a + b;
	cout << "Njihov zbroj je:" << c << endl;
	return 0;

}

2. OSNOVNI TIPOVI PODATAKA

Programi u sebi sadrze podatke - nepromijenjive - KONSTANTE i promijenjive - VARIJABLE (predstavljaju se simbolicki - imenom varijable)
Svaki podatak ima tip koji govori kako se pohranjuje u memoriju, koji su rasponi vrijednosti, kakve su operacije moguce. Razlikujemo cjelobrojne, realne, logicke i pokazivacke podatke.

Identifikatori - A-Z, 0-9, '_' (underscore), 1. znak mora biti slovo ili underscore, ne smije biti jednak kljucnoj rijeci iz tablice 2.1 ili alt. operatorima iz 2.2,no moze biti dio npr. moj_int_, izbjegavati pocinjati sa __ ili celikim slovima (rezervirano za std biblioteke _ _FILE_ _), ne koristiti dijakriticke znakove. C++ razlikuje velika i mala slova, MalaMiriam malaMiriam su razliciti nazivi   


Svaki program sastoji se od niza naredbi koje mijenjaju vrijednosti objekta pohranjenih u memoriji racunala. Racunalo dijelove memorije u kojima su smjesteni objekti razlikuje pomocu pripadajuce memorijske adrese = simbolicki nazivi. Objekt - dio memorije u koji je pohranjena vrijednost u binarnom obliku. Tip objekta odredjuje raspored bitova prema kojem je taj objekt pohranjen. 


Jednostavni objekti - pamte jedan cijeli ili realni broj - varijable. Da bi se pravilno preveo kod varijablu treba deklarirati - odrediti njen tip
int a, b, c; - varijable a, b i c su cjelobrojne, varijable postaj realna zbiljnost tek kada im se pristupi, tj pridruzi vrijednost - 
a = 2; b = a; c = a + b;

int a(2);
int b(a);
koristi se za inacijalizaciju slozenih korisnicki definiranih tipova koji iziskuju dva ili vise parametra prilikom inicijalizacije (pogledati poglavlje razredi)

l vrijednosti

(tip) int (varijabla) i = 5; (inicijalizirana vrijednost)
i = i + 3;

#include <iostream> 

using namespace std;

int main()
{
	int i = 5;
	i = i + 3;

	cout << i;
}

rezultat je 8

dozvoljeno vise operatora pridruzivanja u istoj naredbi
a=b=c=0;

Brojevi: cijeli (integers - mijenja vrijednost u memoriji zauzima 2 bytea tj 16 bitova = predznak + 15 bitova za pohranu vrijednosti) i realni (floating)

varijablom tipa int se moze obuhvatiti sve brojeve od -2 na 15tu =  - 32768 najmanji do 2 puta na 15tu - 1 = 32767 najveci
Ako je potreba za veci opseg  - Long int ili Long

Cjelobrojne konstante se mogu u izvornom kodu prikazati u razlicitim brojevnim sustavima:
dekadski (0-9), oktalni (0-8) i heksadekadski (0 -F)
Binarni - puno prostora
oktalna konstanta int dosada = 010;
heksadekadska int nepotrebno? = 0x0C;

#include <iostream> 

using namespace std;

int main()
{
	int i = 32;

	cout << i << endl;

	i = 040;
	cout << i << endl;

	i = 0x20;

	cout << i << endl;
}

ISPISUJE tri puta 32

Float - tip varijable za decimalne brojeve (+e), ogranicene na 7 decimalnih mjesta, ako je dulji samo ga ne ispise do kraja

broj PI i slicne matematicke konstante su definirane u biblioteci cmath
double ako float nije dovoljan, long double isto
climits - biblioteke za cjelobrojne  
cfloats- za decimalne

INT_MIN INT_MAX u climits jednake najvecoj negativnoj i najvecoj pozitivnoj vrijednosti brojeva tipa INT


Aritmeticki operatori
***
unarni - djeluju samo na jedan objekt
binarni - neophodna dva objekta

int main()
{

	int i = 1;

	cout << i++;

}

- ispisuje 1 - 


int main()
{

	int i = 1;

	cout << ++i;

}

- ispisuje 2


{

	int i = 1;

	cout << ++i;
	cout << i;


}

- ispisuje 22



{

	int i = 1;

	cout << i++;
	cout << i;


}


- ispisuje 12


int main()
{

	int a = 5;
	int b = 2;

	cout << a%b;


}


- modulo vraca ostatak dijeljenja dva cijela broja


za potenciranje koristi se pow() iz cmath

Brojcani prelijev: pojava kada uslijed neke operacije rezultat nadmasi opseg koji doticni tip objekta pokriva
***

int main()
{

	int i = 3;
	float a = 0.5;

	cout << a * i;


}

a = 1.5 jer je float slozeniji tip i pretvara se prvo u float





{

	int brojnik = 1;
	int nazivnik = 4;
	float kvocijent = brojnik / nazivnik;

	cout << kvocijent;


}


rezultat je 0.25 a ispisuje se samo 0 zato sto su obje varijable cijelobrojne pa prevoditelj zanemaruje decimale

rijesenje - pisati brojeve s tockom, cak i kad nemaju decimalna mjesta 

int main()
{

	float kvocijent = 3. / 2.;

	cout << kvocijent;


}

ispisuje 1.5




{

	int a = 10;
	float b = 10;

	cout << a / 3 << endl;
	cout << b / 3 << endl;

}



ispisuje 3 i 3,3333


Operator dodjele tipa: 
***
static_cast - promjena tipa varijable
<     >  - tip u koji zelimo pretvoriti 
izraz unutar zagrada koji slijedi

