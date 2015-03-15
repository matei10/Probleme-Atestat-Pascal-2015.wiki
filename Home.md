# Probleme Atestat 2015 Pascal #

Rezolvarea problemelor de la atestatul de informatica din anul 2015 in Pascal.


Unele probleme lasa loc interpretarilor si au fost catalogate ca probleme dubioase.
### Aceste probleme sunt: ###
* 12
* 15
* 24
* 25
* 27
* 28

**Daca aveti propuneri pentru interpretarea textului problemei puteti deschide o Issue si o sa discutam problema**


## Dezvoltare ##
Proiectul (rezolvarile) sunt in dezvoltarem, unele din ele se poate sa aiba erori necorectate, recomant verificarea fiecarei probleme cu exemple proprii 

**Daca ati creeat un exemplu pentru care algoritmul nu returneaza rezultatul asteptat va rugam deschideti o Issue si includeti exemplul**

**Dorim sa creeam un folder numit* teste* in folderul fiecarei probleme si in el sa stocam cat mai multe exemple de la useri **


**Acceptam orce fel de ajutor, dar in special ne-ar fi de folos ca cineva sa testeze problemele si sa creeze folderele* teste***


### Teste ###
Testele vor fi in subfolderul *teste* cu urmatoare structura :

```
#!pasacal

    -...
    -11
    -12
        *program.pas
        *DUBIOS.txt
        *teste
            ~test_1.txt
            ~test_2.txt
            ~test_3.txt
            ~nr_1.txt
            ~nr_2.txt
            ~nr_3.txt
    -...
```

Daca problema foloseste fisiere text vor fi incluse in *teste* si fiserele text ( ca de exemplu *nr_1.txt*).

Structura documentului *test_1.txt* :

```
#!bash

--------------------------------------------------------
Folosim fisierul: nr_1.txt
Rezultatul ar trebui sa fie: 'Cifre distincte'
Comentarii aditionale.
--------------------------------------------------------
```


Pentru un program care nu foloseste fisiere text structura documentului va fi :

```
#!bash

--------------------------------------------------------
Folosint n = 20
         m = 14
Rezultatul ar trebuie sa fie : 200
Comentarii aditionale.
--------------------------------------------------------
```



##  Structurare Comentarii  ##
* totul trebuie sa fie corect gramatical 
* Enultul incepe cu litera mare
* "Parametri" si "Return" incep cu litera mare
* '=>' devine '->' doar in 'Parametri si 'Return'
* in comentarii o sa gasiti nume de variabile ( v[i], n, k , True, False etc..) acestea trebuie puse intre apostrof
* comentariile scurte trebuie sa inceapa cu litera mica
