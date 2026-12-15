# 🎄 Advent of Cyber 2026 – Day 7

## Analiza stron WWW, protokołu HTTP i podejrzanego linku phishingowego (Web / OSINT)

* **Cel:** Rozłożenie na czynniki pierwsze podejrzanego adresu URL z wiadomości phishingowej, analiza kodu źródłowego strony oraz komunikacji HTTP, aby namierzyć sprawców ataku na Wareville.
* **Użyte narzędzia:**
  * **View Site (Symulator strony / kodu / ruchu HTTP)** – podgląd renderowanej strony phishingowej (*TBFC Holiday Gift Portal*), jej kodu źródłowego (HTML/CSS) oraz zakładki z żądaniami i odpowiedziami HTTP (*The Request*).
* **Kluczowe informacje:**
  * **HTML** (*HyperText Markup Language*) – definiuje strukturę strony za pomocą znaczników (np. `<head>`, `<body>`, `<h1>`, `<p>`, `<img>`).
  * **CSS** (*Cascading Style Sheets*) – odpowiada za styl i wygląd elementów (kolory, czcionki, tła, układ).
  * **JavaScript** – dodaje na stronie interaktywność, animacje i dynamiczne zachowania.
  * **DNS** (*Domain Name System*) – tłumaczy czytelną nazwę domeny (np. `tbfc-holiday-2026.thm`) na adres IP serwera (`10.10.87.42`).
  * **HTTP / HTTPS** – protokół komunikacji klient–serwer (HTTPS szyfruje przesyłane dane):
    * Metoda **`GET`** – pobranie i otwarcie strony internetowej.
    * Metoda **`POST`** – wysłanie danych z formularza (np. po kliknięciu *Confirm* / *Claim My Gift*).
    * Metoda **`DELETE`** – usunięcie zasobu lub użytkownika.
    * Nagłówek **`User-Agent`** – identyfikuje przeglądarkę i system operacyjny klienta.
    * Kody odpowiedzi HTTP: **`200 OK`** (sukces), **`404 Not Found`** (nie znaleziono strony).
* **Zanotowane tropy:**
  * Phishingowy URL z maila: `https://tbfc-holiday-2026.thm`.
  * Adres IP złośliwej domeny: `10.10.87.42`.
  * Kolor tła strony phishingowej z kodu CSS: `#fdf6e3`.
  * Nagłówek przeglądarki z żądania: `User-Agent: Mozilla/5.0` (kod odpowiedzi serwera: `200`).
  * Podejrzani sprawcy operacji: duet hakerów **The GET Bandits** (**Echo** i **Techo**).
