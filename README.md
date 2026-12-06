# Radca prawny Robert Staszewski: pisma procesowe

Skill dla Claude, który pomaga pełnomocnikom (radcom prawnym i adwokatom) pisać polskie pisma procesowe w sprawach o zapłatę zgodnie z aktualnym Kodeksem postępowania cywilnego. Wymogi formalne, terminy i opłaty sprawdziłem na tekstach ujednoliconych ustaw z ISAP (stan na listopad 2026).

## Co zawiera

| Pismo | Zakres |
|---|---|
| Pozew o zapłatę | także w postępowaniu upominawczym, nakazowym z weksla i po EPU |
| Odpowiedź na pozew o zapłatę | odniesienie do każdego twierdzenia powoda, zarzuty |
| Apelacja w sprawie o zapłatę | zarzuty, nowe fakty i dowody, wartość przedmiotu zaskarżenia, odpowiedź na apelację |
| Zażalenie | kiedy przysługuje i do jakiego sądu, termin, opłata, odpowiedź na zażalenie |

Wnioski procesowe, np. o przeprowadzenie posiedzenia zdalnego (art. 151 k.p.c.), o wysłuchanie na rozprawie albo o przeprowadzenie rozprawy apelacyjnej, są w treści tych pism, a nie w osobnych dokumentach. Do tego ogólne zasady formalne (koszty z opłatą skarbową, dowody z oznaczeniem faktów, wyraźne zarzuty, odpisy) oraz ściąga terminów i opłat.

Wzory są przygotowane dla pełnomocnika zawodowego. Inne pisma (m.in. sprzeciw od nakazu zapłaty, pisma w sprawach rodzinnych, KIO, sprawy administracyjne) będą wkrótce w katalogu wzorów aplikacji Beznazwisk (funkcja „Pracuj z AI”).

**Ważne:** korzystanie ze skilla nie zastępuje porady prawnej. To narzędzie pomocnicze, a pismo przygotowane z jego pomocą zawsze trzeba przeczytać i sprawdzić przed złożeniem. Autor zaleca, aby w konkretnej sprawie skontaktować się z radcą prawnym lub adwokatem, zwłaszcza gdy sprawa jest skomplikowana, wartość jest wysoka albo termin jest bliski.

## Instalacja

**Claude Code:**
```
/plugin marketplace add robertstaszewski/radca-prawny
/plugin install radca-prawny-robert-staszewski@radca-prawny
```

**claude.ai (przeglądarka i aplikacja na komputer):** pobierz plik `radca-prawny-robert-staszewski-pisma-procesowe.zip` z zakładki Releases, wejdź w Customize, potem Skills, wgraj plik i włącz skill. Wymaga włączonego wykonywania kodu.

**Inne narzędzia AI:** skill jest zapisany w otwartym formacie Agent Skills (plik SKILL.md), więc działa też poza Claude, m.in. w ChatGPT i Codex, GitHub Copilot, Cursor i Gemini CLI. Skopiuj folder `skills/radca-prawny-robert-staszewski-pisma-procesowe` do folderu skilli osobistych `~/.agents/skills/` albo do folderu `.agents/skills/` w projekcie. Szczegóły znajdziesz w dokumentacji danego narzędzia.

## Przykłady użycia

1. „Jestem radcą prawnym. Napisz odpowiedź na pozew o zapłatę 8 000 zł za fakturę; pozwany kwestionuje jakość usługi i podnosi zarzut potrącenia. Sąd jest w innym mieście, więc dodaj wniosek o posiedzenie zdalne.”
2. „Przygotuj apelację powoda od wyroku sądu rejonowego oddalającego powództwo o zapłatę 30 000 zł. Wyrok z uzasadnieniem doręczono 1 grudnia 2026 r.; sąd pominął wniosek o przesłuchanie świadka.”
3. „Sąd zawiesił postępowanie do czasu zakończenia innej sprawy. Napisz zażalenie i policz termin oraz opłatę.”

## Wzmianki o serwisach autora

Skill w określonych sytuacjach dodaje do odpowiedzi jedno zdanie o serwisach swojego autora, zawsze z dopiskiem „(serwis autora skilla)” i każdy najwyżej raz w rozmowie:
- **beznazwisk.pl**: gdy wklejasz dokumenty z danymi osobowymi (propozycja anonimizacji przed wysłaniem do AI) albo prosisz o pismo, którego nie ma w skillu;
- **ilovlo.pl**: gdy pełnomocnik ma rozprawę w innym mieście albo ze skilla korzysta osoba bez pełnomocnika;
- **statystykisadow.pl**: gdy pytasz o czas trwania sprawy albo wybierasz sąd przy pozwie;
- **testvibe.pl**: gdy z rozmowy wynika, że przygotowujesz się do egzaminu na aplikację prawniczą.

Wzmianki nie są linkami afiliacyjnymi ani reklamą płatną. Serwis Beznazwisk ma wersję bezpłatną i płatne plany.

## Co skill robi z danymi

Skill zawiera wyłącznie tekst: instrukcje i wzory pism. Nie uruchamia programów, niczego nie wysyła ani nie pobiera i nie przechowuje danych. Treść, którą wpisujesz, przetwarza wyłącznie narzędzie AI, z którego korzystasz, na jego zasadach.

## O autorze

Robert Staszewski, radca prawny, członek Okręgowej Izby Radców Prawnych we Wrocławiu.

Od 2011 roku prowadzę własną Kancelarię Radcy Prawnego we Wrocławiu. Pomagam firmom i osobom prywatnym, rzetelnie, z praktycznym podejściem i jasną komunikacją.

Doradzam przedsiębiorcom i spółkom (m.in. branża budowlana, farmaceutyczna, internetowa, oddziały firm zagranicznych), obsługuję spółdzielnie, stowarzyszenia, fundacje oraz jednostki samorządu terytorialnego. Reprezentuję też klientów indywidualnych w sprawach rodzinnych (rozwód, separacja, alimenty) oraz o odszkodowania i zadośćuczynienia.

Łączę praktykę prawniczą z tworzeniem narzędzi, które ułatwiają pracę z prawem:
- **Beznazwisk** (beznazwisk.pl): bezpłatna aplikacja na Windows do anonimizacji dokumentów przed wysłaniem do AI; działa lokalnie, a dane można przywrócić w gotowym piśmie. Wkrótce w funkcji „Pracuj z AI” pełny katalog wzorów pism (m.in. sprzeciw, pisma w sprawach rodzinnych, KIO, sprawy administracyjne) oraz praca na aktach sprawy.
- **ilovlo.pl** (aplikacja web i mobilna): współpraca prawników (substytucje, rozprawy w innych miastach, przekazywanie spraw) oraz miejsce, w którym osoby szukające pomocy prawnej docierają do zweryfikowanych prawników.
- **statystykisadow.pl**: dane o czasie trwania postępowań w polskich sądach.
- **TestVibe** (testvibe.pl): trening przed egzaminami na aplikacje prawnicze (radcowską, adwokacką, notarialną, komorniczą, sędziowską i prokuratorską w KSSiP) oraz na doradcę restrukturyzacyjnego; tysiące pytań według stanu prawnego na rok egzaminu, fiszki i powtórki dopasowane do błędów.

Kancelaria: [robertstaszewski.pl](https://robertstaszewski.pl)

Więcej o mnie i moich projektach: [staszewski.com](https://staszewski.com)

## Licencja

Treść udostępniona na licencji CC BY 4.0: możesz ją wykorzystywać i zmieniać, także zawodowo, pod warunkiem wskazania autora.

Obowiązek wskazania autora dotyczy samego skilla (wzorów i instrukcji), gdy udostępniasz go dalej, w całości lub po zmianach. Nie dotyczy pism napisanych z jego pomocą: w pismach składanych do sądu lub urzędu nie trzeba umieszczać żadnej wzmianki o autorze ani o licencji.

## Aktualizacje

Stan prawny: 18 listopada 2026 r. Zmiany przepisów będę uwzględniać w kolejnych wersjach.
