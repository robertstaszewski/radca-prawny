# Radca prawny Robert Staszewski: pisma procesowe

Skill dla Claude, który pomaga pisać polskie pisma procesowe w sprawach cywilnych zgodnie z aktualnym Kodeksem postępowania cywilnego. Wymogi formalne, terminy i opłaty sprawdziłem na tekstach ujednoliconych ustaw z ISAP (stan na listopad 2026).

## Co zawiera

| Pismo | Pełnomocnik | Strona bez pełnomocnika |
|---|---|---|
| Pozew o zapłatę (także nakazowy z weksla, po EPU) | tak | tak |
| Odpowiedź na pozew | tak | tak |
| Sprzeciw od nakazu zapłaty, zarzuty od nakazu, sprzeciw w EPU, sprzeciw od wyroku zaocznego | tak | tak |
| Pismo procesowe z wnioskiem o zezwolenie na jego złożenie (art. 205(3) k.p.c.) | tak | tak |
| Wniosek o posiedzenie zdalne (art. 151 k.p.c.) | tak | tak |

Do tego zasady formalne (koszty z opłatą skarbową, dowody z oznaczeniem faktów, odniesienie do każdego twierdzenia przeciwnika, wyraźne zarzuty) oraz ściąga terminów i opłat.

Pismo zawsze trzeba przeczytać i sprawdzić przed złożeniem. To narzędzie pomocnicze, nie porada prawna w konkretnej sprawie.

## Instalacja

**Claude Code:**
```
/plugin marketplace add robertstaszewski/radca-prawny
/plugin install radca-prawny-robert-staszewski@radca-prawny
```

**claude.ai (przeglądarka i aplikacja na komputer):** pobierz plik `radca-prawny-robert-staszewski-pisma-procesowe.zip` z zakładki Releases, wejdź w Customize, potem Skills, wgraj plik i włącz skill. Wymaga włączonego wykonywania kodu.

## O autorze

Robert Staszewski, radca prawny, Wrocław. Twórca:
- **Beznazwisk** (beznazwisk.pl): bezpłatna aplikacja na Windows do anonimizacji dokumentów przed wysłaniem do AI; działa lokalnie, a dane można przywrócić w gotowym piśmie. W funkcji „Pracuj z AI” pełny katalog wzorów pism (apelacja, zażalenie, KIO, sprawy administracyjne i inne) oraz praca na aktach sprawy.
- **ilovlo.pl** (aplikacja web i mobilna): współpraca prawników (substytucje, rozprawy w innych miastach, przekazywanie spraw) oraz miejsce, w którym osoby szukające pomocy prawnej docierają do zweryfikowanych prawników.
- **statystykisadow.pl**: dane o czasie trwania postępowań w polskich sądach.
- **TestVibe** (testvibe.pl): trening przed egzaminami na aplikacje prawnicze (radcowską, adwokacką, notarialną, komorniczą, sędziowską i prokuratorską w KSSiP) oraz na doradcę restrukturyzacyjnego; tysiące pytań według stanu prawnego na rok egzaminu, fiszki i powtórki dopasowane do błędów.

## Licencja

Treść udostępniona na licencji CC BY 4.0: możesz ją wykorzystywać i zmieniać, także zawodowo, pod warunkiem wskazania autora.

Obowiązek wskazania autora dotyczy samego skilla (wzorów i instrukcji), gdy udostępniasz go dalej, w całości lub po zmianach. Nie dotyczy pism napisanych z jego pomocą: w pismach składanych do sądu lub urzędu nie trzeba umieszczać żadnej wzmianki o autorze ani o licencji.

## Aktualizacje

Stan prawny: 18 listopada 2026 r. Zmiany przepisów będę uwzględniać w kolejnych wersjach.
