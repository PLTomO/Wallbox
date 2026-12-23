# GNLT EV Charger – modyfikacja lokalna 0.2.11.1

## Co dodano
- Diagnostyczny przycisk „Odczytaj konfigurację OCPP” (`GetConfiguration`).
- Diagnostyczny przycisk „Pobierz pomiary OCPP” (`TriggerMessage` / `MeterValues`).
- Przycisk „Włącz raportowanie Current.Offered”: dopisuje `Current.Offered` do istniejącego `MeterValuesSampledData`, zachowując pozostałe measurandy. Wymaga, aby firmware udostępniał ten parametr.
- Sensor „Maksymalny prąd oferowany” – pojawi się z wartością dopiero wtedy, gdy ładowarka rzeczywiście prześle `Current.Offered`.
- Sensor z liczbą parametrów i atrybutem `configuration` zawierającym odczytaną konfigurację OCPP.
- Tryb taryfy PGE G12w z automatycznym wyborem strefy według pory roku, dnia tygodnia i polskich świąt ustawowych.

## Instalacja
1. Zrób kopię obecnego katalogu `/config/custom_components/gnlt_charger`.
2. Rozpakuj ZIP.
3. Skopiuj katalog `custom_components/gnlt_charger` z archiwum do `/config/custom_components/`, zastępując poprzedni katalog.
4. Uruchom ponownie Home Assistant.
5. Otwórz urządzenie GNLT EV Charger i sprawdź nowe encje diagnostyczne.

Nie instaluj równolegle drugiej kopii integracji pod inną nazwą domeny. Nie usuwaj wpisu integracji ani urządzenia – zastąp pliki integracji.

## Użycie diagnostyki
1. Kliknij „Odczytaj konfigurację OCPP”.
2. Otwórz sensor „Liczba parametrów konfiguracji OCPP”; w atrybutach znajdziesz odczytaną konfigurację.
3. Jeśli `MeterValuesSampledData` jest dostępny, kliknij „Włącz raportowanie Current.Offered”.
4. Kliknij „Pobierz pomiary OCPP”.
5. Sprawdź sensor „Maksymalny prąd oferowany” oraz pobierz diagnostykę integracji.

`Accepted` dla `ChangeConfiguration` potwierdza akceptację zmiany parametru, ale dopiero odebrany `MeterValues` z `Current.Offered` potwierdzi, że firmware raportuje tę wartość.

## Konfiguracja cen G12w
W opcjach urządzenia wybierz „PGE G12w – automatyczne godziny”. Wpisz:
- cenę strefy dziennej / droższej w polu ceny podstawowej;
- cenę strefy tańszej w polu ceny nocnej.

Ceny nie są pobierane automatycznie z PGE. Wprowadź stawki zgodne ze swoją umową/rachunkiem. Możesz używać cen brutto obejmujących zmienne opłaty dystrybucyjne, jeśli tak chcesz liczyć koszt ładowania.

Godziny:
- dni robocze, 1 października–31 marca: 13:00–15:00 i 22:00–06:00 – strefa tańsza;
- dni robocze, 1 kwietnia–30 września: 15:00–17:00 i 22:00–06:00 – strefa tańsza;
- soboty, niedziele i polskie święta ustawowe: cała doba – strefa tańsza.

Zmiana sezonu następuje 1 kwietnia i 1 października według kalendarza taryfy, niezależnie od zmiany czasu letniego/zimowego. Daty i godziny są interpretowane w strefie czasowej Home Assistanta.

## Ważne ograniczenia
- To lokalna modyfikacja kodu przesłanego przez użytkownika, nieoficjalna wersja GNLT.
- Zmiana `MeterValuesSampledData` jest wykonywana dopiero po ręcznym naciśnięciu przycisku.
- Jeśli parametr nie jest dostępny albo ładowarka odrzuci zmianę, akcja zgłosi błąd; nie wymusza obejścia zabezpieczeń.
- Nie zmieniono logiki sterowania prądem ani zabezpieczeń nadprądowych.
- Testy składni Python i JSON oraz testy reguł taryfy i parsera `Current.Offered` przeszły. Pełnego zestawu testów Home Assistant nie można było uruchomić w tym środowisku, ponieważ nie ma zainstalowanego pakietu `homeassistant`.
