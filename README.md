# Dzwonnik

Gra przeglądarkowa w stylu 16-bit. Na wieży wisi dzwon, a ty rozbijasz nim potwory, zanim zniszczą wieżę.

https://nonahex-4.github.io/dzwonnik/

<img width="1617" height="910" alt="image" src="https://github.com/user-attachments/assets/c3028bb1-92bc-48cd-a792-ab489dcc7790" />

## Uruchomienie

Otwórz `index.html` w przeglądarce. Gra to jeden plik, działa bez instalacji i bez internetu.

## Cel

Przetrwaj dziewięć fal. Co trzecia fala ma bossa: wielkiego śluza, smoka i ducha króla.

Okna wieży pokazują jej życie. Gdy zgasną wszystkie, wieża pada. Każda ukończona fala przywraca część życia.

W menu są trzy poziomy trudności: łatwy, normalny i trudny. Pierwsza gra zaczyna się od krótkiego samouczka.

## Sterowanie

| | Mysz | Klawiatura | Pad | Dotyk |
|---|---|---|---|---|
| Dzwon | ruch | strzałki lub WASD | lewa gałka | pierwszy palec |
| Fala uderzeniowa | klik | spacja lub Enter | A lub prawy spust | drugi palec lub „Fala” |
| Złap i rzuć | trzymaj i puść prawy przycisk | trzymaj i puść E | trzymaj i puść X lub RB | trzymaj i puść „Łap” |
| Długość łańcucha | kółko | Z i X | LB i LT | przycisk z ogniwem |
| Wcześniejszy start fali | przycisk na ekranie | Enter | Y | przycisk na ekranie |
| Pauza | przycisk na ekranie | Esc lub P | Start | przycisk na ekranie |

Klawisz F włącza pełny ekran.

## Zasady

- **Uderzenie:** im szybciej leci dzwon, tym mocniej bije. Trafiony potwór może przewrócić następnych.
- **Cios sercem:** trafienie sercem dzwonu, od spodu, zadaje podwójne obrażenia.
- **Zmiana stron:** ciosy na przemian z lewej i prawej strony wieży zwiększają siłę, maksymalnie o 50%.
- **Fala uderzeniowa:** trafienia i zabójstwa ładują dzwon. Gdy zacznie świecić, fala uderza wszystkich w pobliżu.
- **Idealna fala:** fala puszczona zaraz po trafieniu jest mocniejsza i sięga dalej.
- **Uderzenie w ziemię:** dzwon rzucony mocno o ziemię puszcza falę pyłu na obie strony.
- **Rzut:** lekkiego potwora można złapać i rzucić nim w innych.
- **Wir:** kręcenie dzwonem w kółko wciąga lekkie potwory.
- **Łańcuch:** krótszy przyspiesza dzwon, dłuższy zwiększa zasięg. Przerzucony nad dużym potworem zatrzymuje go na chwilę.
- **Pociski:** strzały, bomby, kule ognia i dusze można odbić dzwonem.
- **Combo:** każde kolejne zabójstwo podnosi mnożnik punktów, maksymalnie do ×30. Przerwa dłuższa niż 1,7 sekundy go zeruje. Między falami licznik stoi.
- **Zamach:** trafienie kilku potworów jednym ruchem daje dodatkowe punkty, zależne od combo.
- **Murarz:** naprawia wieżę, dopóki nie dojdzie do niego potwór. Wraca przed następną falą.
- **Premia:** po wygranej dostajesz punkty za ocalałe życie wieży.

## Między falami

1. Wybierasz jedno z trzech ulepszeń. Za monety można wylosować inne.
2. Wybierasz drogę i widzisz skład następnej fali. Trudna droga ma więcej wrogów, ale daje dwa ulepszenia i podwójne monety. Przed bossem nie ma wyboru.
3. Masz 10 sekund na naprawę wieży. Wcześniejszy start daje punkty.

Po falach 3 i 8 jest runda bonusowa z samymi złotymi goblinami.

## Ulepszenia

Działają do końca gry.

| Ulepszenie | Działanie | Poziomy |
|---|---|---|
| Większy dzwon | dzwon większy o 14% | 3 |
| Gruby brąz | obrażenia większe o 18% | 4 |
| Długie combo | combo trwa 0,6 s dłużej | 3 |
| Wybuchowe ciała | mocno odrzucone ciało wybucha | 3 |
| Szeroka fala | fala pyłu biegnie dalej i bije mocniej | 3 |
| Kolce na murze | ranią wspinające się potwory | 3 |
| Szron | uderzenie w ziemię zamraża | 1 |
| Żar | cios sercem podpala | 1 |
| Ostre serce | cios sercem bije mocniej | 3 |
| Silny wir | wir ma większy zasięg | 2 |
| Nowy murarz | dodatkowy murarz | 3 |
| Dobry słuch | więcej czasu na idealną falę | 2 |
| Twardy rant | odbite pociski biją mocniej | 2 |
| Pełna sakwa | o 40% więcej monet za falę | 2 |

Niektóre pary dają dodatkowy efekt. Lodowy dzwon zastępuje Szron, a Ognisty zastępuje Żar.

| Połączenie | Ulepszenia | Efekt |
|---|---|---|
| Rozbicie | Szron + Szeroka fala | uderzenie w ziemię rozbija zamrożonych |
| Stos | Żar + Wybuchowe ciała | wybuchy ciał podpalają |
| Lodowy mur | Kolce na murze + Szron | kolce zamrażają |
| Młynek | Silny wir + Wybuchowe ciała | wybuchy ciał mają większy zasięg |
| Trzęsienie | Większy dzwon + Szeroka fala | fala pyłu odnawia się dwa razy szybciej |
| Egzekucja | Ostre serce + Gruby brąz | cios sercem dobija rannych, oprócz bossów |
| Procent | Długie combo + Pełna sakwa | moneta za każde 10 combo |

## Potwory

Życie zwykłych potworów rośnie z każdą falą. Tabela podaje wartości początkowe na poziomie normalnym.

| Potwór | Życie | Punkty | Zachowanie |
|---|---|---|---|
| Szkielet | 36 | 10 | idzie na wieżę i wspina się po murze |
| Goblin | 14 | 15 | biegnie szybko i wspina się po murze |
| Złoty goblin | 12 | 120 | przebiega przez ekran, nie atakuje, daje monety |
| Nietoperz | 14 | 20 | atakuje z powietrza |
| Bombka | 8 | 20 | wybucha przy wieży albo po zabiciu, raniąc inne potwory |
| Ogr | 170 | 60 | idzie wolno, bije mocno i rzuca goblinami na mur |
| Tarczownik | 46 | 30 | blokuje ciosy z przodu |
| Łucznik | 26 | 25 | strzela z daleka |
| Kapłan | 34 | 40 | wskrzesza zabitych |
| Dobosz | 34 | 35 | przyspiesza potwory w pobliżu |
| Śluz | 48 | 15 | po śmierci dzieli się na dwa mniejsze |
| Taran | 240 | 90 | zwalnia, gdy traci pchające go szkielety |
| Bombowiec | 16 | 30 | zrzuca bomby z powietrza |
| Balon | 50 | 50 | przewozi trzy szkielety |
| Wielki śluz | 950 | 400 | boss trzeciej fali, skacze i dzieli się przy połowie życia |
| Smok | 1500 | 700 | boss szóstej fali, krąży wokół wieży i zieje ogniem |
| Duch króla | 2200 | 1000 | boss dziewiątej fali, ma trzy fazy i koronę, którą można strącić |

Od drugiej fali pojawiają się elity w kolorowej obwódce. Mają jedną dodatkową cechę i dają trzy razy więcej punktów.

Po śmierci bossa reszta fali atakuje naraz, za podwójne punkty.

Opis potwora pojawia się w bestiariuszu po pierwszym zabiciu.

## Dzwony

Cztery są dostępne od początku. Pozostałe kupuje się w menu za monety, które dostajesz za ukończone fale, złote gobliny, elity i bossów.

| Dzwon | Cena | Działanie |
|---|---|---|
| Zwykły | – | średnia siła i szybkość |
| Ciężki | – | duża siła, najwolniejszy |
| Lekki | – | najszybszy, szybciej ładuje falę, bije najsłabiej |
| Lodowy | – | spowalnia trafionych i potwory obok, bije słabiej |
| Ognisty | 150 | podpala, a ogień przechodzi na innych |
| Burzowy | 220 | piorun trafia do trzech potworów w pobliżu |
| Pęknięty | 120 | bardzo duża siła, po czterech falach zmienia się w zwykły |
| Podwójny | 300 | drugi dzwon wisi pod pierwszym |
| Magnes | 180 | przyciąga potwory z żelazem, daje więcej monet |
| Krwawy | 250 | leczy wieżę co 10 combo, ma słabszą falę uderzeniową |
| Szklany | 350 | potrójna siła, wieża ma połowę życia |

## Stroje strażnika

Stroje zmieniają tylko wygląd.

| Strój | Jak go zdobyć |
|---|---|
| Strażnik | dostępny od początku |
| Mag | 40 000 punktów |
| Pirat | 100 000 punktów |
| Złoty rycerz | zabij ducha króla |
| Król duchów | dojdź do fali 15 |

## Tryb bez końca

Odblokowuje się po zabiciu ducha króla. Z menu zaczyna się od fali 10 i trzech ulepszeń. Fale są coraz większe, a co trzecia ma bossa.

## Zapis

Rekordy, monety, kupione dzwony, odblokowane stroje i ustawienia zapisują się w przeglądarce. Rekord zapisuje się po każdej fali, ale przerwanej gry nie można wznowić. Wyczyszczenie danych przeglądarki usuwa zapis.

## Licencja

© 2026 Nonahex. Wszelkie prawa zastrzeżone. Warunki są w pliku `LICENSE`.
