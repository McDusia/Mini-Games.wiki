## 1. Wstęp
Projekt jest częścią większego systemu - aplikacji mobilnej udostępniającej wiele gier logicznych online.
Celem projektu jest stworzenie jednego nowego komponentu - gry oraz przeniesienie jednej istniejącej gry ze starszej wersji  systemu i dostosowanie jej do nowej aplikacji.

### 1.1 Słownik
Aplikacja mobilna z grami logicznymi - system, którego częścią będzie ten projekt, umożliwia granie online, składa się z wielu pojedynczych, krótkich gier logicznych.
  
## 2. Opis problemu
Oczekiwane jest dostarczenie jednej ciekawej gry logicznej oraz przeniesienie ze starszej wersji systemu do nowszej jednej już zaimplementowanej gry. Gry mają być krótkie, niezbyt skomplikowane, a jednocześnie potrafiące zaciekawić. Celem jest napisanie najciekawszej gry, docenianej przez użytkowników.

## 3. Opis użytkownika i zewnętrznych podsystemów
Użytkownikami aplikacji mobilnej będą osoby w wieku od 14 do 30 lat. Projekt będzie częścią aplikacji mobilnej.
 
## 4. Opis produktu
Poniżej kilka propozycji gier:
### 4.1 Gra 1
"Przeszukiwanie grafu wszerz i w głąb" -  na początku krótka instrukcja wyjaśniająca jak działa przeglądanie wszerz, jest rysowany graf i zaznaczany na czerwono wierzchołek startowy, użytkownik ma za zadanie klikać na kolejne wierzchołki, które będą kolejno kolorowane (przeglądane) zgodnie z algorytmem BFS lub DFS, liczy się czas, po błędnej odpowiedzi 0 pkt.
### 4.2 Gra 2
"Zabłocone miasto" - dużo domków połączonych ścieżkami zabłoconymi, trzeba sprawić aby każdy do każdego mógł dotrzeć i tak aby koszt wybudowania drogi łączącej całe miasto był jak najmniejszy (bo burmistrz nie chce dużo płacić) - czyli minimalne drzewo rozpinające w grafie, ścieżki są podzielone na kawałki, skąd wiemy jaką ma długość dana lub są dopisane wagi na ścieżkach
### 4.3 Gra 3
Szyfrowanie - kod Huffmana, za każdym razem lista, która literka na co się koduje np A "..-" B "-." i potem jakieś słowo do odkodowania albo zakodowania, albo inny szyfry, albo mieszanie różnych szyfrów np jeszcze Gaderypoluki albo szyfr Cezara
### 4.4 Gra 4
Zapałki - ułożone jakieś równanie i trzeba przestawić jedną zapałkę, żeby równanie było prawdziwe

## 5. Wymagania funkcjonalne i ich priorytety
(po wyborze gry należy dopisać resztę wymagań)
* zakończenie gry, gdy gracz popełni błąd i gdy rozwiąże całe zadanie poprawnie
* po zakończeniu gry informacja o tym, ile punktów się zdobyło
* na początku gry wyświetla się krótka instrukcja gry

## 6. Wymagania niefunkcjonalne
* interfejs komponentu zgodny z wymaganiami serwera
* gra z białym tłem i kolorowymi elementami
* gra powinna działać zarówno na komputerze jak i na telefonie
* brak zależności w Internecie