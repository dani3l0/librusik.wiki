## Wymagania

:computer: **uruchamiający się komputer** - może być nawet najgorszy kartofel

:cd: **jakikolwiek system operacyjny**

:hammer: **oprogramowanie: `python3` i `pip`, `git`**


## Pobieranie i instalacja

1. Najpierw należy pobrać źródło Librusika:
```
git clone https://github.com/dani3l0/librusik && cd librusik
```

2. Teraz trzeba zainstalować wymagane moduły:
```
pip install -r requirements.txt
```


## Uruchomienie

Wystarczy uruchomić plik `librusik.py`:
```
python3 librusik.py
```

**Setup wizard może być pominięty poprzez parametr `--skip-wizard`** - wtedy użyta zostanie domyślna konfiguracja:

```
python3 librusik.py --skip-wizard
```

Jeśli wszystko się udało, możesz śmiało przejść do [Konfiguracji](Konfiguracja).


## Aktualizacja

:warning: To spowoduje cofnięcie Twoich wszystkich zmian w kodzie źródłowym. :warning: 
```
git reset --hard
```

**Polecenie na pobranie najnowszej wersji Librusika:**

```
git pull
```

Po aktualizacji, należy oczywiście zrestartować Librusika.
