## Panel

Panel to strona zarządzająca całym Librusikiem. Dzięki niemu można:

:man: **Zarządzać zarejstrowanymi użytkownikami** - reset hasła, usuwanie, uprawnienia.

:chart_with_upwards_trend: **Monitorować połączenia** - ile razy Librusik połączył się z serwerami Librusa.

:information_source: **Podejrzeć parę informacji** - tj. sprzęt i wykorzystanie dysku.

Aby wejść w Panel po prostu kliknij na nagłówek **Librusik** lub ręcznie przejdź do [localhost:7777/panel](http://localhost:7777/panel) oraz wpisz login i hasło. Domyślne to `admin` i `admin`. :warning::warning::warning: **Koniecznie je zmień!** :warning::warning::warning:

Interfejs jest na tyle prosty, że konfiguracja nie powinna sprawiać problemów.


## Ręcznie

Przy pierwszym uruchomieniu Librusik tworzy folder `data`. Tam znajduje się plik konfiguracyjny o nazwie `config.json`.
Otwórz go dowolnym edytorem tekstu i edytuj poniższe klucze wg swoich upodobań.

Później ten śmietnik ogarnę

**Config keys explained:**

`enable_registration` - enable registration of new users

`max_users` - how many users can be registered on your instance

`name` - an username required to log into Panel

`passwd` - SHA-256 hashed password for Panel

`port` - HTTP port Librusik is listening on

`subdirectory` - an absolute path for running under reverse proxy (like nginx), I guess it's still broken

`readable_db` - if set to `true`, database contents will be stored as multi-line, human-readable JSON (results will appear upon first database write)

`notice` - text, which is shown as admin notice on Home page, for all users. Set `null` or `false` to disable. Markdown-style links are supported. Be careful with HTML special chars like `<` and `>`

`ssl` - whether to enable HTTPS or not

`pubkey` - path to public key used for HTTPS

`privkey` - path to private key used for HTTPS

`contact_uri` - URI where user can contact you. By default, it is parsed as email, but if you provide some social with `://` it will be treated as a standard link.

`enable_tiers` - when `true`, Librusik will show a special UI for managing available features for each user.

`tiers_text` - a bottom text shown below tier list in _Settings -> Upgrade tier_. Be careful with HTML special chars like `<` and `>`

`tiers_requirements` - a list of requirements for each tier. Those will be shown under _Settings -> Upgrade tier_. Be careful with HTML special chars like `<` and `>`

`debug` - enables/disables some verbose information (like aiohttp exceptions) and stuff related to debugging.
