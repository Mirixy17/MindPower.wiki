**4 faze izrade programa:**

1. pisanje izvornog koda - integrated development enviroment, _.cpp_

2. prevođenje izvornog koda - pregled sintakse, ispis upozorenja aka pogresci pri prevođenju - _compile-time errors_ = rezultat je datoteka OBJECT CODE _.o_ / _.obj_

3. povezivanje u izvedbeni kod - povezivanje koda s _library_ = gotovim podacima/funkcijama, povezivanjem se provjerava mogućnost realizacije koda, 
- pogreske pri izvođenju - _link time errors_ - nakon ispravljanja njih slijedi ponovno prevođenje i povezivanje = rezultat IZVEDBENI KOD 
- pogreske pri izvođenju - _run time errors _- debugger

4. testiranje programa 


Int main():

main() je GLAVNA FUNKCIJA, izvođenje svakog programa počinje naredbama koje se nalaze u njoj, svaki program mora imati točno jednu main() funkciju int = integer - cijeli broj, on ispred _main() _ukazuje na to da ce main() po zavrsetku izvođenja naredbi i funkcija vratiti cijeli broj main() se pokreće iz nekog operacijskog sustava što znači da se njegov rezultat vraća operacijskom sustavu () - unutar njih trebali bi doći opisi podataka koji se iz operacijskog sustava prenose u main() ti podaci = argumenti ili parametri int main() (int argc, char*arg[]) **argc 1. argument i broj parametra koji se prenosi programu iz radne okoline unutar koje je program pokrenut ** OVA ZADNJA 3 REDA UOPCE NE RAZUMIJEM!!!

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