
## Panel

Panel to strona zarządzająca całym Librusikiem. Dzięki niemu można:

:man: **Zarządzać zarejstrowanymi użytkownikami** - reset hasła, usuwanie, uprawnienia.

:chart_with_upwards_trend: **Monitorować połączenia** - ile razy Librusik połączył się z serwerami Librusa.

:information_source: **Podejrzeć parę informacji** - tj. sprzęt i wykorzystanie dysku.

:wrench: **Konfigurować całą aplikację**

Aby wejść w Panel kliknij w ukryty guzik z napisem znajdujący się w prawym górnym rogu (lub ręcznie przejdź do [localhost:7777/panel](http://localhost:7777/panel)). Domyślne login i hasło to `admin` i `admin`. :warning::warning::warning: **Koniecznie je zmień!** :warning::warning::warning:

:ok_hand: Interfejs jest na tyle prosty, że konfiguracja nie powinna sprawiać problemów.


## Ręcznie

Przy pierwszym uruchomieniu Librusik tworzy folder `data`. Tam znajduje się plik konfiguracyjny o nazwie `config.json`.
Otwórz go dowolnym edytorem tekstu i edytuj poniższe klucze wg swoich upodobań.

:information_source: Zwykle ręczne edytowanie nie jest konieczne gdy dane funkcje są dostępne w Panelu.

:triangular_flag_on_post: **Każda wprowadzona ręcznie zmiana wymaga restartu Librusika**

| Klucz               | Typ wartości      | Opis      | w Panelu
|---------------------|-------------------|----------------------|----------------|
| `enable_registration` | `boolean` | Określa czy możliwość rejestracji nowych użytkowników jest włączona | :heavy_check_mark: 
| `max_users` | `integer` | Określa maksymalną liczbę zarejestrowanych osób | :heavy_check_mark: 
| `name` | `string` | Nazwa użytkownika w Panelu. | :heavy_check_mark: 
| `passwd` | `string`| Hasło do Panela, zashashowane przy użyciu `SHA-256` | :heavy_check_mark: 
| `listen_address` | `string` | Adres IP na którym ma słuchać Librusik; `0.0.0.0` słucha na wszystkich interfejsach; `127.0.0.1` słucha na localhost i apka nie będzie dostępna po LANie | :heavy_multiplication_x: 
| `port` | `integer` | Port HTTP(s) na którym ma być uruchomiony Librusik | :heavy_multiplication_x: 
| `subdirectory` | `string` | Absolutna ścieżka pozwalająca na ustawienie reverse proxy (jak nginx), nie rusz. Funkcja nie jest stabilna. Ustaw tylko jeśli musisz. | :heavy_multiplication_x: 
| `readable_db` | `bool` | Jeśli true, plik `database.json` (ten z użytkownikami) zostanie zapisany w czytelny sposób w wielu linijkach zamiast w jednej. **Zapisz coś do bazy, aby zobaczyć zmiany** - może to być zmiana jakiegoś ustawienia | :heavy_multiplication_x: 
| `notice` | `false` lub `string` | Tekst, który jest widoczny w `Home` dla wszystkich użytkowników. Ustaw `false` lub `null` aby wyłączyć komunikat. Linki w markdown są obsługiwane. **Uważaj na znaki `> < &`**, ponieważ mogą zepsuć strukturę strony. | :heavy_check_mark: 
| `check_browser` | `bool` | Sprawdza czy klient jest przeglądarką. Raczej nie ma powodu, aby to było wyłączone. | :heavy_multiplication_x: 
| `ssl` | `bool` | Określa czy HTTPS ma być włączony; Aby HTTPS działał poprawnie potrzebne są certyfikaty. | :heavy_multiplication_x: 
| `pubkey` | `string` | Ścieżka do certyfikatu używanego do HTTPS. Ignorowane jeśli `ssl` = `false`. | :heavy_multiplication_x: 
| `privkey` | `string` | Ścieżka do klucza prywatnego certyfikatu do HTTPS. Ignorowane jeśli `ssl` = `false`. | :heavy_multiplication_x: 
| `contact_uri` | `string` | Adres kontaktowy do administratora Librusika (czyli najpewniej Ciebie). Domyślnie to pole jest traktowane jako email, ale wartość zawierająca `://` będzie traktowana jako link, np. do Twojego profilu na social media. | :heavy_check_mark: 
| `enable_tiers` | `bool` | Włącza fukncję zarządzającą dostępem do określonych funkcji dla każdego użytkownika. Przydatne w filtrowaniu osób których nie znasz i które Cię olewają. | :heavy_check_mark: 
| `tiers_text` | `string` | Tekst pokazywany na samym dole w ustawieniach po kliknięciu `Upgrade tier`. Dobre miejsce na powód dlaczego Tiers są włączone. Linki w markdown są obsługiwane. **Uważaj na znaki `> < &`**, ponieważ mogą zepsuć strukturę strony. | :heavy_check_mark: 
| `tiers_requirements` | `object` z kluczami typu `string`| Lista wymagań na każdy tier. **Nie wpisuj tu wymagań pieniężnych, bo nie do tego to służy.** Wymagania mają być prostymi czynnościami do wykonania tj. rozwiązanie łamigłówki na wyższy tier. Linki w markdown są obsługiwane. **Uważaj na znaki `> < &`**, ponieważ mogą zepsuć strukturę strony. | :heavy_check_mark: 
| `debug` | `bool` | Określa czy debugowanie jest włączone. Produkcja: `false`. Modyfikacje kodu: `true`. | :heavy_multiplication_x: 