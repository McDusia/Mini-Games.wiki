## 1. Wstęp
Projekt jest częścią większego systemu - aplikacji mobilnej udostępniającej wiele gier logicznych online.
Celem projektu jest stworzenie jednego nowego komponentu - gry oraz przeniesienie jednej istniejącej gry ze starszej wersji  systemu i dostosowanie jej do nowej aplikacji.

### 1.1 Słownik
Aplikacja mobilna z grami logicznymi - system, którego częścią będzie ten projekt, umożliwia granie online, składa się z wielu pojedynczych, krótkich gier logicznych.
  
## 2. Opis problemu
Oczekiwane jest dostarczenie jednej ciekawej gry logicznej oraz przeniesienie ze starszej wersji systemu do nowszej jednej już zaimplementowanej gry. Gry mają być krótkie, niezbyt skomplikowane, a jednocześnie potrafiące zaciekawić. Celem jest napisanie najciekawszej gry, docenianej przez użytkowników.

## 3. Opis użytkownika i zewnętrznych podsystemów
Użytkownikami aplikacji mobilnej będą osoby w wieku od 6 do 99 lat. Projekt będzie częścią aplikacji mobilnej.
 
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

##5. Wybrane gry
###5.1 Gra Simon
link: https://github.com/Kaelinator/AGAD/tree/master/Simon
a) wyniki 0 - 1:
powyżej 10 poziomu - 1 pkt
za każdy zaliczony poziom - 0.1
b) planowanie zmian w scenariusz/grafice
dodać dźwięki, rozważyć czy zmienić żeby się na chwilę pomniejszało kółko, poziomy trudności - 3 lub 4 kółka, różna długość trwania dźwięku/naciśnięcia
c) instrukcja: 
Powtórz za komputerem. Jeśli jakieś kółko jest dłużej powiększone
to znaczy, że komputer kilka razy je powiększył, wybierz zatem je tyle samo razy co komputer.
d) zmiany jakie musza być w integracji z serwerem:
dodać plik config:
GET /{game}/config
Response: 200 OK
Body:
{
    "group": "$string",
    "nick": "$string",
    "age": "$integer",
    "config": [
     ...
    ]
}

po zakończeniu gry, odpowiedź na zapytanie POST /{game}/end
Body:
{
    "score": "$integer",
    "group": "$string",
    "nick": "$string",
    "age": "$integer"
}

##5.2 Gra Namioty
a) wyniki: bierzemy tylko plansze 8x8
mniej niż 3 min - 1 pkt
do 5 min - 0.8 pkt
więcej niż 5 min - 0.5 pkt
8x8 - 0.5 pkt
poziomy: prosty, trudny

b) bierzemy tylko plansze 8x8, dodać liczenie czasu, ale ukryte, nie wyświetlać czasu, zmienić drzewka na ładniejsze, ładnijeszy odcień zielonego, dodać napis że gra wygrana
c) instrukcja: Rozbij przy każdym drzewie namiot/ Pamiętaj aby ilość namiotów w werszu i w kolumnie była zgodna z liczbą zapisaną przy wierszu/kolumnie. Namioty nie mogą się stykać ani bokami ani rogami.
d)miany w integracji:
dodać plik config:
GET /{game}/config
Response: 200 OK
Body:
{
    "group": "$string",
    "nick": "$string",
    "age": "$integer",
    "config": [
     ...
    ]
}

po zakończeniu gry, odpowiedź na zapytanie POST /{game}/end
Body:
{
    "score": "$integer",
    "group": "$string",
    "nick": "$string",
    "age": "$integer"
}

==============================
3) GRA mapa
a) wyniki
mniej niż 3 min - 1 pkt
do 5 min - 0.8 pkt
więcej niż 5 min - 0.5 pkt
8x8 - 0.5 pkt
4 poziomy trudności

b) bierzemy tylko plansze 20x15, 30 regionów, inne kolory, zlikwidować szare tło, rozważyć czy nie zmienić wybierania kolorów na paletę kolorów u góry i wybranie koloru po kliknięciu na ten kolor

c) Instrukcja: Pokoloruj mapę tak, aby żadne sąsiadujące działki nie były tego samego koloru.

d) Zmiany:
plik config, zakończenie gry po wygranej, dodanie REST api



## 6. Wymagania funkcjonalne i ich priorytety
(po wyborze gry należy dopisać resztę wymagań)
* zakończenie gry, gdy gracz popełni błąd i gdy rozwiąże całe zadanie poprawnie
* po zakończeniu gry informacja o tym, ile punktów się zdobyło
* na początku gry wyświetla się krótka instrukcja gry

## 7. Wymagania niefunkcjonalne
* interfejs komponentu zgodny z wymaganiami serwera
* gra z białym tłem i kolorowymi elementami
* gra powinna działać zarówno na komputerze jak i na telefonie
* brak zależności w Internecie