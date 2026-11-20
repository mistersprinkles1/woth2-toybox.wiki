[English](Getting-Started) · [Deutsch](Getting-Started-de) · [Español (España)](Getting-Started-es) · [Español (Latinoamérica)](Getting-Started-la) · [Français](Getting-Started-fr) · [Italiano](Getting-Started-it) · **Polski** · [Português (Brasil)](Primeiros-Passos) · [Русский](Getting-Started-ru) · [日本語](Getting-Started-ja) · [简体中文](Getting-Started-zhs) · [繁體中文](Getting-Started-zht)

# Pierwsze kroki

## Pobieranie

Pobierz najnowszy plik **WOTH2-Toybox-<version>-windows-x86_64.zip** ze [strony Releases](https://github.com/mistersprinkles1/woth2-toybox/releases/latest). Ma około 160 MB i jest darmowy. Działa na Windows 10 i 11. Na Linuksa pobierz **WOTH2-Toybox-<version>-linux-x86_64.tar.gz** z tej samej strony.

Nie masz komputera albo grasz na konsoli? Skorzystaj ze strony: [woth2toybox.com](https://woth2toybox.com). Zobacz [Strona i konsole](Website-and-Consoles-pl).

## Instalacja

1. Kliknij plik zip prawym przyciskiem › **Wyodrębnij wszystkie**.
2. Otwórz folder i kliknij dwa razy **WOTH2 Toybox**.
3. Pojawi się karta **Zainstalować Toybox?**
   - **ZAINSTALUJ** dodaje go do menu Start i na pulpit, jak każdy inny program. Trwa to kilka sekund, potem Toybox otwiera się ponownie. Potem możesz usunąć pobrany folder.
   - **NIE TERAZ** uruchamia go tym razem z folderu i zapyta znowu następnym razem.
   - **ZACHOWAJ TUTAJ** uruchamia go z folderu i już nigdy nie pyta.

Odinstalować go możesz w każdej chwili w **Ustawienia Windows › Aplikacje › Zainstalowane aplikacje**. Twoje notatki i ustawienia zostają tak czy inaczej.

Działa przy włączonej funkcji Smart App Control w Windows 11. Jedyne programy w pliku zip to oficjalne pliki Godot i Node.js, oba podpisane przez ich twórców. Cała reszta to zwykłe pliki z danymi.

**Linux:** rozpakuj plik i uruchom **WOTH2 Toybox**. Niczego się nie instaluje. Działa z folderu, do którego go rozpakowano.

## Pierwsze uruchomienie

**1. Komunikat.** Duży komunikat mówi, że Toybox to nieoficjalne narzędzie fanowskie. Kliknij **Rozumiem**. Pokazuje się przy każdym uruchomieniu, dopóki nie zaznaczysz **Nie pokazuj więcej**. Możesz go przywrócić przez **Ustawienia › Pokaż komunikat ponownie**. **DOŁĄCZ DO DISCORDA** na komunikacie otwiera Discorda Toybox w przeglądarce. Komunikat zostaje na ekranie.

![Komunikat na starcie](images/notice.png)

**2. Szukanie zapisu.** Toybox sam znajduje twój zapis Way of the Hunter 2, tutaj:

```
%LOCALAPPDATA%\WOTH2\Saved\SaveGames\Account_<number>\SaveData.nrgs
```

Jeśli na komputerze gra więcej niż jedno konto Steam, używa zapisu konta, które jest teraz zalogowane w Steamie.

Jeśli nie znajdzie zapisu, zobaczysz **Nie znaleziono pliku zapisu** z trzema przyciskami:
- **Wybierz mój plik zapisu…** wybierz zapis z innego miejsca (.nrgs albo .bak).
- **Gram na konsoli** korzystaj bez zapisu: pełna mapa, każde stado i strefa potrzeb, twoje notatki i encyklopedia.
- **Spróbuj ponownie** szuka jeszcze raz.

**3. Szukanie gry.** Toybox czyta mapy i encyklopedię z plików samej gry, więc szuka gry w twoich bibliotekach Steam. Jeśli ich nie znajdzie, zobaczysz **Gdzie jest gra?** Kliknij **Znajdź folder gry** i wybierz folder o nazwie „Way of the Hunter 2”. Żeby sprawdzić, gdzie on jest: w Steamie kliknij grę prawym przyciskiem › Zarządzaj › Przeglądaj pliki lokalne.

**4. Pierwszy raz na każdej mapie.** Gdy pierwszy raz otworzysz mapę, zobaczysz *Pierwszy raz na mapie Nowa Laurencja: odczytywanie plików gry* z paskiem ładowania. To dzieje się tylko raz. Po aktualizacji gry może się powtórzyć.

**5. Jednorazowe karty.** Może pojawić się karta z nowościami i karta **Pomóż ulepszyć punktację trofeów**, która pyta o udostępnianie twoich ubić. Zobacz [Ustawienia](Settings-pl#pomóż-ulepszyć-punktację-trofeów).

## Ekran

Górny pasek jest na każdej stronie:

| Przycisk | Co robi |
|---|---|
| **Mapa** | Mapa łowiska. Zobacz [Mapa](Map-pl). |
| **Statystyki** | Twój dziennik polowań w liczbach i na wykresach. Zobacz [Statystyki](Stats-pl). |
| **Encyklopedia** | Kodeks gry oraz to, jak działają trofea, stada i nie tylko. Zobacz [Encyklopedia](Encyclopedia-pl). |
| **Zapisy** | Kopie zapasowe i kopie zapisów. Zobacz [Zapisy](Saves-pl). |
| **Wyzwania** | Wyzwania dzienne i tygodniowe oraz twoje nagrody. Zobacz [Wyzwania](Challenges-pl). |
| **Ranking** | Porównaj swoje polowania z innymi myśliwymi z Toyboxa. Zobacz [Ranking](Leaderboard-pl). |
| **Ustawienia** | Wszystkie opcje. Zobacz [Ustawienia](Settings-pl). |
| **Odśwież** | Czyta zapis jeszcze raz (F5). Bezpieczne, gdy gra działa. |
| **Nowości · v1.3.1** | Co się zmieniło, wersja po wersji. Numer to wersja, którą masz. |
| **Mod do gry** | Toybox Stats, mod, który wkłada twoją księgę łowiecką do gry: pobierz go i zobacz, jak go wgrać, na Windows i na Steam Deck / Linux. |
| **Wiki** | Otwiera tę wiki. |
| **Discord** | Otwiera Discorda Toybox w przeglądarce. |
| **Opinia** | Wyślij zgłoszenie błędu, poprawkę, prośbę albo opinię. |
| **?** | Klawisze i mysz (F1). |
| **☕** (mały kubek, całkiem po prawej) | Wesprzyj Toybox. Niczego to nie odblokowuje ani nie kupuje. |

Gdy gra działa, górny pasek pokazuje na czerwono **GRA DZIAŁA · TYLKO PODGLĄD**. Wszystko nadal działa. Tylko WCZYTAJ, IMPORTUJ ZAPIS… i ZACZNIJ OD NOWA… na stronie Zapisy czekają, aż zamkniesz grę.

## Na bieżąco z grą

Gdy gra zapisuje stan, Toybox widzi nowy zapis i sam go czyta (*Gra zapisała stan. Pokazuję nowy zapis.*). Możesz grać z Toyboxem otwartym na drugim ekranie. Jeśli wolisz klikać ręcznie, ustaw **Ustawienia › Nowe zapisy** na **Klikam ODŚWIEŻ**: przycisk ODŚWIEŻ robi się złoty, gdy jest nowy zapis.

Gra zapisuje plik tylko wtedy, gdy zapisuje stan, więc nowe pozyskania pojawią się po twoim następnym zapisie w grze.

## Aktualizacje

Gdy wyjdzie nowa wersja, karta mówi **Nowa wersja: X**:
- **ZAKTUALIZUJ TERAZ** pobiera ją (około 160 MB), instaluje i otwiera Toybox ponownie. Twoje notatki, ustawienia i zapisy zostają.
- **PÓŹNIEJ** zapyta znowu przy następnym uruchomieniu.

Na Linuksie karta ma zamiast tego **POBIERZ**: pobierz nowy plik i rozpakuj go na stary. Twoje notatki, ustawienia i zapisy zostają.

Nie chcesz czekać do następnego uruchomienia? **Ustawienia › Aktualizacje › Sprawdź aktualizacje** sprawdza od razu.

Po aktualizacji zobaczysz komunikat *Zaktualizowano do X.* Jeśli coś poszło nie tak, napisze dlaczego, a nowy plik zip możesz pobrać ręcznie ze [strony Releases](https://github.com/mistersprinkles1/woth2-toybox/releases/latest).

Kliknij **Nowości** na górnym pasku, żeby zobaczyć, co się zmieniło.

## Gdzie co jest trzymane

- Twoje notatki, pinezki i ustawienia zostają na twoim komputerze, we własnym folderze Toyboxa. Nigdy nie trafiają do zapisu gry.
- Kopie zrobione na stronie Zapisy trafiają do `%LOCALAPPDATA%\woth2-toybox\backups`.
- Chcesz mieć notatki także na innym komputerze albo telefonie? Włącz [Zapis w chmurze](Settings-pl#zapis-w-chmurze).
