# Dzwonnik

Gra przeglądarkowa w stylu 16-bit. Na wieży wisi dzwon, a ty rozbijasz nim potwory, zanim zniszczą wieżę.

https://nonahex-4.github.io/dzwonnik/

<img width="1464" height="814" alt="image" src="https://github.com/user-attachments/assets/532171db-81a0-4c55-9c80-e1cfb1ba0368" />

## Uruchomienie

Otwórz `Dzwonnik.html` w przeglądarce. Gra to jeden plik, działa bez instalacji i bez internetu.

## Cel

Przetrwaj sześć fal. W szóstej przychodzi duch króla.

Okna wieży pokazują jej życie. Gdy zgasną wszystkie, wieża pada. Każda ukończona fala przywraca część życia.

## Sterowanie

| | Dzwon | Fala uderzeniowa | Pauza |
|---|---|---|---|
| Mysz | ruch | klik | przycisk na ekranie |
| Klawiatura | strzałki lub WASD | spacja lub Enter | Esc lub P |
| Pad | lewa gałka | A lub prawy spust | Start |
| Dotyk | pierwszy palec | drugi palec lub przycisk „Fala” | przycisk na ekranie |

Klawisz F włącza pełny ekran.

## Zasady

- **Uderzenie:** im szybciej leci dzwon, tym mocniej bije. Trafiony potwór może przewrócić następnych.
- **Fala uderzeniowa:** trafienia i zabójstwa ładują dzwon. Gdy zacznie świecić, fala uderza wszystkich w pobliżu.
- **Uderzenie w ziemię:** dzwon rzucony mocno o ziemię puszcza falę pyłu na obie strony.
- **Combo:** każde kolejne zabójstwo podnosi mnożnik punktów. Przerwa dłuższa niż 1,7 sekundy go zeruje.
- **Zamach:** trafienie kilku potworów jednym ruchem daje dodatkowe punkty.
- **Premia:** po wygranej dostajesz punkty za ocalałe życie wieży.

## Potwory

| Potwór | Życie | Punkty | Zachowanie |
|---|---|---|---|
| Szkielet | 22 | 10 | idzie na wieżę i wspina się po murze |
| Goblin | 10 | 15 | biegnie szybko i wspina się po murze |
| Złoty goblin | 12 | 120 | przebiega przez ekran i nie atakuje |
| Nietoperz | 10 | 20 | atakuje z powietrza |
| Bombka | 8 | 20 | wybucha przy wieży albo po zabiciu, raniąc inne potwory |
| Ogr | 150 | 60 | idzie wolno i bije mocno |
| Duch króla | 2200 | 1000 | boss szóstej fali |

Opis potwora pojawia się w bestiariuszu po pierwszym zabiciu.

## Dzwony

Wszystkie są dostępne od początku.

| Dzwon | Działanie |
|---|---|
| Zwykły | średnia siła i szybkość |
| Ciężki | największa siła, najwolniejszy |
| Lekki | najszybszy, szybciej ładuje falę, bije słabiej |
| Lodowy | spowalnia trafionych, bije słabiej |

## Stroje strażnika

Stroje zmieniają tylko wygląd.

| Strój | Jak go zdobyć |
|---|---|
| Strażnik | dostępny od początku |
| Mag | 10 000 punktów w zwykłej grze |
| Pirat | 25 000 punktów w zwykłej grze |
| Złoty rycerz | zabij ducha króla |
| Król duchów | dojdź do fali 12 |

## Tryb bez końca

Odblokowuje się po zabiciu ducha króla. Fale są coraz większe, a duch wraca co szóstą.

## Zapis

Rekordy, odblokowane stroje i ustawienia zapisują się w przeglądarce. Wyczyszczenie jej danych usuwa zapis.

## Licencja

© 2026 Nonahex. Wszelkie prawa zastrzeżone. Warunki są w pliku `LICENSE`.
