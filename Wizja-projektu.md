## 1. Wstęp
Projekt jest częścią większego systemu - aplikacji mobilnej udostępniającej wiele gier logicznych online.
Celem projektu jest stworzenie jednego nowego komponentu - gry oraz przeniesienie jednej istniejącej gry ze starszej wersji  systemu i dostosowanie jej do nowej aplikacji.

### 1.1 Słownik
Aplikacja mobilna z grami logicznymi - system, którego częścią będzie ten projekt, umożliwia granie online, składa się z wielu pojedynczych, krótkich gier logicznych.
  
## 2. Opis problemu
Oczekiwane jest dostarczenie jednej ciekawej gry logicznej oraz przeniesienie ze starszej wersji systemu do nowszej jednej już zaimplementowanej gry. Gry mają być krótkie, niezbyt skomplikowane, a jednocześnie potrafiące zaciekawić. Celem jest napisanie najciekawszej gry, docenianej przez użytkowników.

## 3. Opis użytkownika i zewnętrznych podsystemów
Użytkownikami aplikacji mobilnej będą osoby w wieku od 6 do 99 lat. Projekt będzie częścią aplikacji mobilnej.

## 4. Wybrane gry

## 4.1 Gra Namioty
* wyniki:
mniej niż 1 min - 1 pkt
więcej niż 5 min, ale ukończona gra - 0.1 pkt
w przedziale od [1 min, 5 min] - funkcja liniowa f(time[ms]) = -0.00000375 * time + 0.999775, która dla time = 60 000 ms = 1 min przyjmuje wartość 1, a dla time = 300 000 ms = 5 min przyjmuje wartość 0.1 
poziomy: prosty, trudny
* bierzemy tylko plansze 8x8, dodać liczenie czasu, ale ukryte, nie wyświetlać czasu, zmienić drzewka na ładniejsze, ładniejszy odcień zielonego, dodać napis że gra wygrana
* instrukcja: Rozbij przy każdym drzewie namiot/ Pamiętaj aby ilość namiotów w wierszu i w kolumnie była zgodna z liczbą zapisaną przy wierszu/kolumnie. Namioty nie mogą się stykać ani bokami ani rogami.
* zmiany jakie musza być w integracji z serwerem:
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

## 4.2 Gra Inertia - bezwładność
Instrukcja: Celem gry jest zdobycie wszystkich diamentów, ale jednocześnie nie wpadnięcie na bombę. Można się poruszać w lewo, prawo, w górę, w dół i po skosie. Na miejscach oznaczonych kółkiem i na ścianach piłka się zatrzymuje.
* wyniki
1 punkt za każdą wygraną grę i 0 pkt za przegraną ???
3 poziomy trudności
* bierzemy plansze 10x8 i mniejsze

* Zmiany w grze:
- wyrzucenie napisów na dole strony
- usunięcie wyboru poziomu trudności i przeniesienie tego ustawienia do innego miejsca. 
- usunięcie wyboru typu gry zupełnie. Możliwość wyboru poziomu trudności i tam możliwości ustawienia planszy 10x8 (obecnie najmniejsza) oraz jeszcze mniejszych (teraz dostępne po wybraniu Type... -> Custom) jako łatwiejsze. Większe plansze są niewygodne do grania na komórce.
- podmiana wyglądu przycisków: New game, Restart game, Undo move, Redo move, Solve game - albo dodanie ikonek, albo jeśli będą jednoznaczne to zamiana na ikonki, usunięcie napisów, aby dodać trochę nowoczesności tej grze
ostylowanie napisu po wygraniu/przegraniu gry
- zmiana diamentów i wyglądu bomby
- plik config, zakończenie gry po wygranej, dodanie REST api
Patrz punkt 4.1 d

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