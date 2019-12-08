# Standardy kodowania

## Java

* nazwy klas/zmiennych/pól/metod w języku angielskim,
* nawiasy klamrowe rozpoczynają się w tej samej linii, co instrukcja z nimi związana,
* nazwy klas pisane z dużej litery, kolejne słowa w nazwie także z dużej litery,
```
class MyNewClass {
} 
```
* nazwy interfejsów zaczynają się od "I",
```
interface IController {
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
* póla klasy powinny występować tuż pod deklaracją danej klasy, przed metodami,
```
class MyNewClass {
   private int length;
}
```
* konstruktory powinny być deklarowane zawsze na początku, przed innymi metodami,
```
class MyNewClass {
   MyNewClass() {
   }
}
```
* implementacja klasycznych "getterów" i "setterów" zostaje zastąpiona automatyczną generacją przez Lomboka,
```
@Getter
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

* nie należy używać operatorów "==" oraz "!=" do porównywania,
```
if(a === 5)
```
* w miarę możliwości należy deklarować zmienne za pomocą let lub const,
```
const PI = 3.14
```
* zakończenia instrukcji nie kończą się średnikiem,
```
const someObject = { name: 'Marek' }
```
* łańcuchy znaków pisane za pomocą pojedynczych apostrofów,
```
import Login from './Login'
const login = 'kanapkaaa'
```
* zasady nazewnictwa, odstępów i indentacji takie same jak w Javie.

## SQL
* polecenia języka SQL pisane dużymi literami,
* nazewnictwo tabel i atrybutów w języku angielskim, pisane z dużej litery
```
SELECT Name FROM Table
```