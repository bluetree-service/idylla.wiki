## Czym tak naprawdę jest Idylla
Idylla to tak naprawdę dwie niezależne od siebie części, czyli _frontend_ (wszystko to co widzi użytkownik i elementy aplikacji działające po stronie użytkownika) oraz _backend_ (wszystko co dzieje się po stronie serwera) połączone ze sobą poprzez **API** (Application Programming Interface), gdzie wymiana danych odbywa się poprzez protokół **JWT** (JSON Web Token).  
Umożliwia to rozdzielenie obu warstw aplikacji internetowej i umożliwienie im niezależnego działania i budowy aplikacji opartej o jedną stronę, gdzie zmiany zachodzące po stronie serwera wyświetlają się użytkownikowi bez konieczności przeładowania strony.

### Jak to działa
Po stronie użytkownika przeglądarka odpala bibliotekę Angular JS wraz z kilkoma dodatkowymi bibliotekami opisanymi w innej części Wiki. Bibliteki te odpowiedzialne są za działanie całej aplikacji od strony użytkownika, czyli wyświetlanie odpowiednich danych przy użyciu zdefiniowanych szablonów, zmiana wyświetlanych informacji a przede wszystkim wymianę informacji między użytkownikiem a serwerem.  
Frontend co ustalony okres czasu wysyła zapytanie do serwera (za pomocą _JWT_) o konkretne informacje, jeśli informacje się zmieniły, serwer odsyła zmienione informacje (i tylko te zmienione) przy użyciu _JWT_. Podobnie kiedy użytkownik zmieni jakieś informacje na stronie za pomocą np formularza. Wtedy frontend Idylli wysyła zmiany do serwera w celu przetworzenia oraz np. zapisania danych do bazy. Prócz tego użytkownik wykonując pewne akcje może np zmienić stronę (oferującą inne funkcje lub zestawy danych) co nie będzie wymagało przeładowania całej strony, a jedynie pobranie samych informacji do wyświetlenia użytkownikowi.  
Dzięki temu Idylla umożliwia dużo szybsze oraz sprawniejsze działanie użytkownika dzięki temu że spora część aplikacji działa po stronie użytkownika (przeglądarki), bez konieczności przeładowania strony, oraz wyświetlanie aktualnych danych niemal na żywo.

### Idylla może być wszystkim
Idylla sama z siebie stanowi tak naprawdę udostępnia zestaw funkcjonalności oraz pewnych podstawowych bibliotek umożliwiających komunikację frontendu z backendem za pomocą protokołu _JWT_, oraz zestaw pewnych przydatnych narzędzi. Zatem Idylla to kontener dla różnych modułów, które działają po stronie frontendu oraz backendu, umożliwiający uruchamianie, instalację, de-instalację oraz współdziałąnie tychże modułów.  
Cechy te czynią Idyllę bardzo elastyczną platformą, gdzie dostępne funkcjonalności zależą wyłącznie od dostępnych i zainstalowanych modułów. Idylla może stać się blogiem, sklepem, CMS-em lub czymkolwiek innym, a nawet _WebServicem_, lub całym systememe _SOA_ (Service Oriented Architecture) dzięki temu że cały backend to tak naprawdę API, więc inne aplikacje, bądź całe systemy frontend mogą działać w oparciu o jedną instancję Idylli i jej moduły.

### Garść informacji
* [WebService](http://pl.wikipedia.org/wiki/Us%C5%82uga_internetowa)
* [SOA](http://pl.wikipedia.org/wiki/Architektura_zorientowana_na_us%C5%82ugi)
* [API](http://pl.wikipedia.org/wiki/Application_Programming_Interface)
* [JWT](http://self-issued.info/docs/draft-ietf-oauth-json-web-token.html)