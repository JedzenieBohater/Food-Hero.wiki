# Standardy kodowania

## Java

* nazwy klas/zmiennych/pól/metod w języku angielskim,
```
class User {
}
```
* nazwy klas pisane z dużej litery, kolejne słowa w nazwie także z dużej litery,
```
class MyNewClass {
} 
```
* nazwy zmiennych pisane z małej litery, kolejne słowa w nazwie z dużej,
```
int myVariable;
```
* nazwy zmiennych powinny mieć formę podmiotową, zaś zmienne logiczne formę pytającą,
```
int myVariable;
boolean isContainerEmpty;
```
* nazwy stałych pisane wyłącznie dużymi literami,
```
const float PI = 3.14;
```
* nazwy metod pisane z małej litery, kolejne słowa z dużej, powinny mieć formę czasownikową,
```
void changeUsername(String newName) {
}
```
* konstruktory powinny być deklarowane zawsze na początku, przed innymi metodami,
```
class MyNewClass {
   MyNewClass() {
   }
}
```
* odstępy (spacje) pomiędzy operatorami zgodne z automatyczną indentacją środowiska programistycznego,
```
sum = a + b--;
```
* wcięcia po każdej instrukcji warunkowej/pętli -- pojedyncza tabulacja,
```
if(a > 5) { 
    doSomething();
}
```
* odstępy między liniami kodu zgodnie z uznaniem programisty, oddzielające logicznie powiązane części metod,
```
//one part

//second part
```
* nawiasy klamrowe stosowane przy każdej pętli lub wyrażeniu warunkowym,
```
if(a == b) {
    doSomething();
}
```
* komentarze w każdym miejscu niedokończonym, stosowanie wyrażenia TODO,
```
if(a == b) {
    // TODO Zmieniamy to
}
``` 
* komentarze w języku polskim.
```
//Ta instrukcja jest do poprawy
```
## JavaScript

## SQL
* polecenia języka SQL pisane dużymi literami,
* nazewnictwo tabel i atrybutów w języku angielskim, pisane z dużej litery
```
SELECT Name FROM Table
```