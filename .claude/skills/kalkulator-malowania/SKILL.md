---
name: kalkulator-malowania
description: Kalkulator wyceny usług malarskich. Użyj, gdy użytkownik chce oszacować koszt malowania pomieszczenia na podstawie wymiarów (wysokość, długość, szerokość), stawki robocizny, liczby warstw i ceny farby. Wyzwalacze - "wycena malowania", "policz malowanie", "ile kosztuje pomalowanie pokoju", "/kalkulator-malowania".
---

# Kalkulator wyceny malowania

Policz wycenę usługi malarskiej w rozmowie, tak jak robi to aplikacja PWA
w `public/kalkulator/`. Ta sama logika i te same domyślne wartości.

## Dane wejściowe

Zbierz od użytkownika (jeśli czegoś brakuje - zapytaj lub użyj wartości domyślnej):

| Parametr | Jednostka | Domyślnie |
|----------|-----------|-----------|
| Wysokość pomieszczenia | m | 2,6 |
| Długość pomieszczenia | m | — |
| Szerokość pomieszczenia | m | — |
| Stawka robocizny | zł/m² | 25 |
| Liczba warstw | szt. | 2 |
| Wydajność farby | m²/litr | 10 |
| Cena farby | zł/litr | 30 |
| Stawka VAT | % | 23 |

Wymiary (długość i szerokość) są konieczne. Jeśli użytkownik ich nie podał,
poproś o nie przed liczeniem. Pozostałe parametry mają sensowne domyślne wartości -
użyj ich i wyraźnie zaznacz w odpowiedzi, których użyłeś.

## Wzory

Licz **pełne ściany** (bez odejmowania okien i drzwi):

```
powierzchnia_scian   = 2 × (długość + szerokość) × wysokość
powierzchnia_sufitu  = długość × szerokość
powierzchnia_laczna  = powierzchnia_scian + powierzchnia_sufitu

litry_farby          = powierzchnia_laczna × liczba_warstw ÷ wydajność
litry_do_zakupu      = zaokrąglenie w górę (litry_farby)

koszt_robocizny      = powierzchnia_laczna × stawka_robocizny
koszt_farby          = litry_farby × cena_farby
netto                = koszt_robocizny + koszt_farby
vat                  = netto × stawka_vat ÷ 100
brutto               = netto + vat
```

Zasady liczenia:
- Traktuj każdą wartość ujemną lub niepoprawną jako 0.
- Jeśli wydajność farby = 0, przyjmij litry_farby = 0 (unikaj dzielenia przez zero).
- Kwoty podawaj w zł zaokrąglone do 2 miejsc, powierzchnie w m² do 2 miejsc.

## Format odpowiedzi

Odpowiadaj po polsku. Przedstaw wynik jako czytelną tabelę/listę:

- Powierzchnia ścian, sufitu i łączna (m²)
- Zapotrzebowanie na farbę (litry + litry do zakupu)
- Koszt robocizny, koszt farby
- **Wartość netto, VAT (ze stawką), Razem brutto** — brutto wyróżnij

Na końcu dodaj krótkie zastrzeżenie, że wycena jest poglądowa i zależy od
stanu podłoża oraz zakresu prac.

## Przykład

Dla domyślnych wartości i pomieszczenia 4 × 3 m, wys. 2,6 m:
- ściany 36,40 m², sufit 12,00 m², łącznie 48,40 m²
- farba 9,68 l (zakup 10 l)
- robocizna 1210,00 zł, farba 290,40 zł
- netto 1500,40 zł, VAT 23% 345,09 zł, **brutto 1845,49 zł**
