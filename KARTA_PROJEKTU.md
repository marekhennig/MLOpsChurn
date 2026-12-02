# Karta projektu MLOps — faza 1

## Zakres i odpowiedzialność
- **Nazwa projektu:** Projekt DzikMonster - System Prewencji Odplywu Klientow
- **Autorzy / podział ról:** 
    Marek Hennig - pipe owner, executor 
    Patryk Kosmider - decyzje oraz dane
    
- **Problem i użytkownik:** 
Firma traci klientow, co generuje koszty utraconych przychodow, zadaniem systemu jest identyfikacja klientow o wysokim ryzyku rezygnacji. Ma to umozliwic dzialowi obslugi klienta w pore skierowac spersonalizowane oferty promocyjne
- **Typ zadania:** klasyfikacja
- **Co nie wchodzi do fazy 1:** API, chmura, monitoring produkcyjny, adaptacja do wlasnych danych zewnetrznych (sciezka B), wysylanie surowych danych i artefaktow modeli do git.

## Dane
- **Źródło i licencja / zgoda:**Zrodlem danych jest syntetyczny zbior danych wygenerowany na potrzeby projektu z pomoca scripts/generate_data.py
- **Liczba rekordów i cech:** 10000 rekordow oraz 9 cech objasniajacych + 1 kolumna docelowa
- **Jednostka obserwacji / klucz:** Jeden wiersz reprezentuje jednego unikalnego klienta rozpoznawanego po customer_id
- **Kolumna docelowa i jej znaczenie:** churn - 1 klient zrezygnowal z uslug 0 - klient pozostal aktywny
- **Znane braki, ograniczenia i możliwe uprzedzenia:**
Brak danych historycznych obejmujacych szersze zakresy czasowe (z dynamicznymi roznicami makroekenomiecznymi i innymi malo przewidywalnymi wydarzeniami)
- **Podział danych:** Podzial na zbior treningowy 80/20

## Kryteria sukcesu
- **Metryka główna i próg:** ROC-AUC na zbiorze testowym - oczekiwany wynik ok. 0,79% - model powinien dzialac i rozrozniac klasy lepiej niz model losowy.
- **Metryka pomocnicza:** F1
- **Model bazowy do porównania:** Baseline z pipelinu fazy 1 trenowany na wygenerowanym syntetycznym zbiorze (metryki reports/evaluation_metrics.json)
- **Warunek jakości danych:** Wersjonowanie danych przez DVC, przejscie reports/validation.json, brak powielonych customer_id po preprocessingu, zaliczenie testow pytest (tests/unit tests/data -q).
- **Warunek powtarzalności:** Wygenerowanie danych (python scripts/generate_data.py), odtworzenie pipeline-u dvc repro, preprocess, validate, train, evaluate, zaliczenie testow pytest oraz skryptu scripts/check_phase1.py

## Plan minimum fazy 1
- [x] Repozytorium i środowisko uruchomieniowe
- [x] Dane surowe i ich wersjonowanie
- [x] Powtarzalny preprocessing / podział
- [x] Baseline i jawnie wybrane metryki
- [x] Walidacja danych przed treningiem
- [x] Instrukcja uruchomienia i krótki raport wyników

## Decyzje i ryzyka
- **Decyzje podjęte (data, uzasadnienie):**[
22.11.2026] Wybor sciezki A, aby uniknac ryzyka nieznanego schematu oraz potencjalnych problemow z dostepem do zewnetrznych danych. Umozliwi nam to skupienie sie na odtwarzalnym pipeline DVC i testach
- **Największe ryzyko / plan ograniczenia:**
Syntetyczny charakter danych moze nie przekladac sie na dane rzeczywiste i zawierac nieodtwarzalne realnie artefakty. Potencjalnie bledy srodowiskowe wywolane praca na VM. Do ograniczen nalezy traktowanie baseline tylko i wylacznie jako punktu wyjscia
- **Następny mały krok po fazie 1:**
Repozytorium na Github oraz odtworzenie baseline na VM kazdego czlonka zespolu
