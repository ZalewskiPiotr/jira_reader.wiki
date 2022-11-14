# Zmiany w wersji

## Poprawione błędy
### Przechwytywanie błędów w czasie odczytywania informacji z epików
> Poprawiono zachowanie, które powodowało, że w przypadku pojawienia się błędu program kończył działanie. Obecnie program pominie epik na którym pojawił się błąd, poinformuje jaki to był błąd i na jakim epiku, a następnie przejdzie do odczytania kolejnego epika
### Błąd odczytu liczby zmiennoprzecinkowej z budżetu epika
> Budżet epika może być zapisywany w postaci liczby z przecinkiem. Program przewidywał tylko możliwość odczytu liczby całkowitej. Poprawiono ten problem.


## Zmiany funkcjonalne
> W tej wersji nie wprowadzono zmian funkcjonalnych