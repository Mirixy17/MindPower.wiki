For petlje ponavljaju kod izmedu zagrada *(programeri to zovu "Scope"-om)* dok je uvijet for petlje zadovoljen *(istinit)*

Primjer u kojem ispisujemo brojeve od 0 do 9:

    for (int broj = 0; broj < 10; broj++)
    {
    	std::cout << broj << "\n";
    }

For petlja se sastoji od tri bitna dijela:

>  1. Kod koji se izvrsi prije provjere uvijeta
>  2. Provjera uvijeta
>  3. Kod koji se izvrsi na kraju for petlje

    for(<1 dio>;<2dio>;<3 dio>)

1 dio se dogodi prije nego sto petlja provjeri je li uvijet za izvrsavanje petlje zadovoljen.

    int broj = 0
    for(int drugiBroj = 7; broj < 10, broj++)
    {
    	...
   Kada bi isli prevesti ovaj kod u tekst to bi izgledalo ovako:
   

> kreiraj varijablu tipa int imena broj i dodijeli joj vrijednost nula
> kreiraj varijablu tipa int imena drugiBroj i dodijeli joj vrijednost sedam
> provjeri je li broj manji od deset, ako je izvrsi kod unutar zagrade

2 dio se dogodi odmah nakon prvog dijela. Ovdje zelimo provjeriti je li neki uvijet istinit, ako je izvodimo kod unutar zagrada(scope-a), inace preskacemo scope i nastavljamo izvodenje nakon zatvorene zagrade }

3 dio se dogodi na kraju for petlje, kod iteracije za koje su for petlje najvise koristene, obicno zelimo provecati iterator za  jedan. U primjeru s ispisivanjem brojeva od 0 do 9, iterator se uveca na kraju for petlje za jedan. Odmah nakon sto se izvrsi 3 dio for petlje, vracamo se na 2 dio for petlje gdje ponovno provjerimo je li uvijet zadovoljen, ako je nastavljamo s izvodenjem for petlje od pocetka prema kraju, inace izlazimo iz petlje izvodenjem koda neposredno nakon }

Primjer u kojemu ispisujemo brojeve od 0 do 9 s skokom od 2

    for(int broj = 0; broj < 9; broj += 2) //broj += 2, je isto kao broj = broj + 2
    {
    	std::cout << broj << "\n";
    }
Ispis 0, 2, 4, 6, 8

1, 2 i 3 dio for petlje su potpuno opcionalini.
Kao sto znamo 1 i 3 dio izvode kod. taj kod moze biti bilo sto, pa cak i prazan kod

    Par primjera kako 1 i 3 dio for petlje moze izgledati
    for(int broj = 0; 2 dio; broj++) 
    //kreiraj varijablu broj i uvecaj ju za jedan u svakom prolazu kroz for petlju
    
    int broj = 8;
    for(PozivFunkcije(); 2 dio; broj++)
    //pozovi neku funkciju prije nego sto se dogodi 2 dio for petlje, te svaki put kada se for petlja izvede uvecaj varijablu broj za 1
    
    for(;2 dio;) 
    //ispitaj vrijednost u drugom dijelu, no ne zelim izvesti nikakav kod u prvom i trecem dijelu

2 dio je jednako tako opcionalan, u slucaju kada ne napisemo nikakav kod u drugi dio petlje, for petlja ce nastaviti izvodenje koda u beskonacnost.

Primjer beskonacne for petlje koja ispisuje moje ime zauvijek:

    for(;;;)
    {
    	std::cout << "Luka" << "\n";
    }
