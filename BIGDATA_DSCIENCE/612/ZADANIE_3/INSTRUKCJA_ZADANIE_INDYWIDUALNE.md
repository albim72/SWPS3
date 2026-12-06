# SWPS | Big Data & Data Science
## Zadanie indywidualne: Medical Data Recovery Challenge
**Temat:** audyt, czyszczenie, imputacja i ocena jakości modelu.  
**Czas orientacyjny:** 90 minut. **Forma:** praca samodzielna w Pythonie. **Punktacja:** 30 pkt + 3 pkt bonusowe.

### 1. Sytuacja problemowa
Fikcyjny szpital chce przewidywać, czy pacjent ponownie trafi do szpitala w ciągu 30 dni od wypisu. Model ma działać w momencie wypisu. Otrzymujesz 50 000 syntetycznych rekordów w pliku `03_medyczny_zadanie_50000.csv`. Dane zawierają braki, nieprawidłowości i niespójności. Nie wszystkie wartości nietypowe są błędami. Twoim zadaniem jest samodzielnie zidentyfikować problemy, przygotować dane i porównać jakość modelu w kontrolowanym eksperymencie.

Dane nie pochodzą od rzeczywistych pacjentów i nie nadają się do zastosowań klinicznych.

**Zmienna docelowa:** `readmisja_30d` (0 = brak ponownej hospitalizacji, 1 = ponowna hospitalizacja). Używaj wyłącznie cech dostępnych w momencie wypisu. Nie używaj identyfikatorów jako predyktorów.

### 2. Słownik danych
| Kolumna | Znaczenie |
|---|---|
| `patient_id` | Syntetyczny identyfikator pacjenta |
| `wiek`, `plec` | Wiek w latach, kategoria płci |
| `bmi` | Wskaźnik masy ciała |
| `cisnienie_skurczowe` | Ciśnienie skurczowe, mmHg |
| `glukoza`, `cholesterol` | Stężenia, mg/dl |
| `palenie`, `aktywnosc` | Palenie tytoniu, aktywność fizyczna |
| `kreatynina` | Stężenie, mg/dl |
| `hba1c` | Hemoglobina glikowana, % |
| `wizyty_rok` | Liczba wizyt w poprzednim roku |
| `liczba_lekow` | Liczba leków przy wypisie |
| `pobyt_dni` | Długość zakończonego pobytu |
| `przyjecie_wczesniej` | Wcześniejsza hospitalizacja, 0/1 |
| `oddzial`, `tryb` | Oddział i tryb przyjęcia |
| `readmisja_30d` | Zmienna docelowa |
| `status_po_30d` | Status odnotowany 30 dni po wypisie |

### 3. Zestaw zadań

#### Zadanie 01. Wczytanie danych (5 min, 1 pkt)
Wczytaj CSV przez pandas. Wyświetl pięć pierwszych rekordów, wymiary, nazwy kolumn i typy danych. Rozpoznaj zmienne liczbowe i kategoryczne.

**Oczekiwany rezultat:** Tabela lub lista typów oraz krótki opis zbioru.

#### Zadanie 02. Audyt brakujących wartości (7 min, 3 pkt)
Policz NaN w każdej kolumnie (liczba i procent). Posortuj wyniki malejąco. Narysuj wykres słupkowy braków. Wskaż trzy najbardziej niekompletne cechy i wyjaśnij, dlaczego samo usunięcie wszystkich niepełnych wierszy może być niewłaściwe.

**Oczekiwany rezultat:** Tabela audytu, wykres i krótki komentarz.

#### Zadanie 03. Duplikaty oraz identyfikatory (5 min, 2 pkt)
Policz dokładne duplikaty oraz powtarzające się identyfikatory. Usuń dokładne duplikaty, zachowując po jednym rekordzie. Sprawdź ponownie ID. Jeśli pozostaną powtarzające się ID, nie dziel rekordów tego samego pacjenta pomiędzy train i test; zastosuj podział grupowy.

**Oczekiwany rezultat:** Liczebności przed i po oraz uzasadniona strategia.

#### Zadanie 04. Zmienna docelowa i dostępność cech (5 min, 3 pkt)
Sprawdź rozkład klas i brak etykiet. Ustal moment predykcji. Przeanalizuj każdą cechę pod kątem tego, czy będzie znana w momencie wypisu. Usuń z X identyfikatory oraz cechy niedostępne w chwili przewidywania. Zapisz uzasadnienie. Nie imputuj etykiety.

**Oczekiwany rezultat:** Lista cech X, zmienna y, lista wykluczeń z uzasadnieniem.

#### Zadanie 05. Podział na train i test (5 min, 3 pkt)
Podziel dane po deduplikacji na 80% train i 20% test, random_state=42, ze stratyfikacją względem y, o ile ID są unikalne. W przeciwnym razie użyj podziału grupowego zbliżonego do 80/20 i sprawdź proporcje klas. Potwierdź brak wspólnych ID. Zachowaj dokładnie ten sam podział dla wszystkich modeli.

**Oczekiwany rezultat:** Wymiary, rozkłady klas i kontrola rozłączności.

#### Zadanie 06. Rozpoznanie błędów i reguły jakości (10 min, 4 pkt)
Na danych treningowych policz zera, liczby ujemne, wartości odstające i niespójne kategorie. Wyznacz i uzasadnij reguły poprawności dla co najmniej sześciu pól, w tym dwóch kategorii. Rozróżnij prawidłowe zera od błędnych. Nie uznawaj wartości rzadkiej automatycznie za błąd. Udokumentuj operacje i ich kolejność. Nie korzystaj z rozkładów testowych przy wyborze progów.

**Oczekiwany rezultat:** Tabela: kolumna | problem | liczba przypadków na train | reguła | uzasadnienie.

#### Zadanie 07. Wariant A: imputacja podstawowa (8 min, 2 pkt)
Zbuduj preprocessing bez dodatkowych reguł naprawczych: mediana dla liczb, dominanta dla kategorii, OneHotEncoder(handle_unknown="ignore"). Użyj ColumnTransformer i Pipeline. Dopasuj transformacje tylko na train.

**Oczekiwany rezultat:** Działający preprocessor A; opis parametrów.

#### Zadanie 08. Wariant B: czyszczenie i imputacja (10 min, 3 pkt)
Wdroż reguły z zadania 06 w funkcji, która nie zmienia oryginalnego DataFrame. Normalizuj tekst, zamieniaj błędne wartości na NaN, zachowuj prawidłowe zera. Zastosuj te same reguły na train i test, bez dopasowania do testu. Następnie wykonaj imputację i kodowanie jak w A. Pokaż liczbę zmienionych wartości.

**Oczekiwany rezultat:** Działający preprocessor B oraz raport napraw na train.

#### Zadanie 09. Wariant C: zaawansowana imputacja (8 min, 2 pkt)
Rozszerz wariant B o flagi braków (np. SimpleImputer(add_indicator=True) dla cech liczbowych) albo IterativeImputer. Wyjaśnij, jak metoda działa i jakie ma ograniczenia. Zachowaj kodowanie kategorii.

**Oczekiwany rezultat:** Działający preprocessor C i uzasadnienie metody.

#### Zadanie 10. Trening i uczciwe porównanie (12 min, 3 pkt)
Użyj DummyClassifier(strategy="most_frequent") jako punktu odniesienia. Następnie trenuj dokładnie ten sam typ modelu z identycznymi hiperparametrami w wariantach A, B i C. Proponowane: DecisionTreeClassifier(max_depth=7, min_samples_leaf=30, random_state=42) lub RandomForestClassifier(n_estimators=60, max_depth=12, min_samples_leaf=15, random_state=42, n_jobs=2). Raportuj Accuracy, balanced accuracy, F1 dla klasy 1 i ROC-AUC (z prawdopodobieństw) na train i test. Nie dobieraj parametrów na teście.

**Oczekiwany rezultat:** Tabela: 4 modele × 2 zbiory × 4 metryki.

#### Zadanie 11. Wizualizacja wyników (8 min, 1 pkt)
Przedstaw wykres porównujący wybraną metrykę train i test dla A, B, C. Pokaż macierze pomyłek dla trzech modeli na teście. Wyjaśnij różnicę między FP i FN.

**Oczekiwany rezultat:** Wykres, trzy macierze pomyłek, komentarz.

#### Zadanie 12. Wnioski końcowe (7 min, 3 pkt)
Napisz 6–10 zdań: czy preprocessing pomógł, czy wynik zależy od metryki, czy widzisz przeuczenie, dlaczego zera wymagają interpretacji, jak uniknięto data leakage i jakie są ograniczenia syntetycznych danych. Nie ogłaszaj małych różnic jako dowodu przewagi. Zaproponuj, jak potwierdzić przewagę bez strojenia na teście.

**Oczekiwany rezultat:** Samodzielna interpretacja oparta na własnych wynikach.

### 4. Bonus (3 pkt)
Wybierz jedno: porównaj metody imputacji przy sztucznym maskowaniu znanych wartości wyłącznie w obrębie train; albo przeprowadź walidację krzyżową na train, dopasowując preprocessing wewnątrz każdego foldu; albo porównaj czas obliczeń wariantów. Wyjaśnij metodę i wynik. Nie używaj testu do wyboru najlepszego wariantu.

### 5. Co oddać
- Jeden wykonany notebook `Nazwisko_Imie_SWPS_Preprocessing.ipynb`, zawierający kod, wyniki, wykresy i własne komentarze.
- Tabelę metryk `wyniki.csv` (model, zbior, accuracy, balanced_accuracy, f1, roc_auc).
- W notebooku tabelę reguł jakości oraz końcową interpretację.

Praca jest indywidualna. Rozwiązanie musi być odtwarzalne po ponownym uruchomieniu wszystkich komórek od początku. Nie trzeba osiągnąć określonej accuracy; ocenie podlega poprawność eksperymentu, a nie najwyższy wynik.

### 6. Uruchomienie
Rozpakuj ZIP, przejdź do katalogu z plikami. Otwórz `ZADANIE_INDYWIDUALNE_START.ipynb` w Jupyter albo Colab (w Colab wgraj również CSV do katalogu roboczego). W środowisku lokalnym możesz zainstalować wymagane biblioteki: `pip install -r requirements.txt`. Zapisz kopię notebooka z własnym nazwiskiem. Uzupełniaj komórki po kolei.

**Kontrola przed oddaniem:** 12 zadań, trzy warianty preprocessingu, jeden wspólny test, brak wycieku danych, wyniki train/test, własne wnioski. Maksymalnie 30 pkt + 3 pkt bonusowe.
