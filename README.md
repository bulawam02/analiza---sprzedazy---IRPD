# Prognozowanie zapotrzebowania i optymalizacja zapasów w aptece (IRPD) w latach 2023-2025

Projekt z zakresu uczenia maszynowego (Machine Learning), którego celem jest prognozowanie popytu na produkty apteczne w horyzoncie **4 tygodni** oraz wyznaczanie optymalnych poziomów zapasów magazynowych w celu minimalizacji braków (*stockouts*) przy jednoczesnym unikaniu nadmiernego zatowarowania (*overstocking*).

## Cel projektu i problem biznesowy

**Główne pytanie badawcze:**  
> *Czy na podstawie historycznej sprzedaży i ruchów magazynowych możemy skutecznie przewidzieć zapotrzebowanie na produkt w kolejnych czterech tygodniach, a następnie zaproponować optymalny poziom zapasu?*

W klasycznych problemach szeregów czasowych (sprzedaży) częstym błędem jest traktowanie zera jako braku popytu. W rzeczywistości produkt mógł się nie sprzedawać, ponieważ **nie było go na półce**. Dzięki uwzględnieniu stanów magazynowych, przyjęć oraz przesunięć między magazynami, projekt pozwala odróżnić rzeczywisty brak zainteresowania klientów od braków magazynowych (*censored demand*).


## Źródło danych

Projekt wykorzystuje publiczny zbiór danych **IRPD – Indonesian Retail Pharmacy Sales and Stock Transaction Dataset (2023–2025)**.

* **Link do zbioru:** [Mendeley Data – IRPD (w6zjtdjk9m/3)](https://data.mendeley.com/datasets/w6zjtdjk9m/3)
* **Zakres czasowy:** 3 lata (2023–2025)
* **Skala:** dane transakcyjne z jednej apteki:
  * **~650 tys.** wierszy sprzedaży
  * **~804 tys.** wierszy ruchów magazynowych
* **Zawartość i struktura:**
  * Dostępne są zarówno **zanonimizowane dane surowe**, jak i **wersje oczyszczone**.
  * Oprócz samej sprzedaży dane zawierają informacje o **przyjęciach towaru** oraz **przesunięciach między dwoma miejscami składowania**, co umożliwia pełną rekonstrukcję historii dostępności każdego produktu
    

## Podejście i metodologia

Projekt realizowany jest w następujących krokach:

1. **Eksploracyjna Analiza Danych (EDA) i inżynieria cech:**
   * Połączenie danych sprzedażowych z historią ruchów magazynowych.
   * Rekonstrukcja historycznych stanów magazynowych dla obu miejsc składowania i identyfikacja okresów braku towaru (*out-of-stock*).
   * Budowa cech czasowych, lagów sprzedażowych oraz wskaźników dostępności produktu.

2. **Model bazowy (Baseline):**
   * Stworzenie prostego punktu odniesienia (np. średnia ruchoma sprzedaży z ostatnich tygodni / naiwna prognoza sezonowa).

3. **Modelowanie Machine Learning:**
   * Trenowanie modeli prognostycznych do przewidywania zapotrzebowania dla poszczególnych produktów w horyzoncie 4 tygodni.
   * Porównanie jakości prognoz modeli ML z modelem bazowym (ocena za pomocą metryk błędów prognozy).

4. **Rekomendacja poziomów zapasu i symulacja:**
   * Przełożenie prognoz popytu na konkretne propozycje stanów magazynowych.
   * Ewaluacja biznesowa: sprawdzenie, czy proponowane poziomy pozwalają ograniczyć braki magazynowe bez zamrażania kapitału w zbyt dużych zapasach.


##  Struktura repozytorium 

```text
├── data/               # Dane surowe i przetworzone (niecommitowane ze względu na rozmiar)
├── notebooks/          # Notatniki Jupyter (EDA, modelowanie, ewaluacja)
├── src/                # Skrypty do przetwarzania danych i trenowania modeli
├── requirements.txt    # Zależności projektu
└── README.md           # Opis projektu i źródła danych
