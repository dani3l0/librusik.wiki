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

**Librusik powinien słuchać na [localhost:7777](http://localhost).**

Jeśli się udało, możesz śmiało przejść do [Konfiguracji](Konfiguracja).

**Jeśli używasz Linuxa**, sprawdź plik `librusik.service`. To config usługi do `systemd`, który pozwoli uruchomić Librusika w tle.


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
