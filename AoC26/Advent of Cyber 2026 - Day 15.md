# 🎄 Advent of Cyber 2026 – Day 15

## Analiza ruchu sieciowego (PCAP) i odtworzenie ataku w Wireshark (Network Security / Blue Team)

* **Cel:** Przeanalizowanie pliku zrzutu ruchu sieciowego (`blackout.pcapng`) zarejestrowanego przez SOC tuż przed awarią zasilania w Wareville, wyizolowanie złośliwych żądań HTTP wysłanych przez **The GET Bandits**, odczytanie użytych poświadczeń oraz ustalenie sposobu wyłączenia sieci energetycznej.
* **Użyte narzędzia:**
  * **Wireshark** – graficzny analizator pakietów sieciowych służący do filtrowania ruchu, podglądu szczegółów warstw protokołów oraz odtwarzania pełnych konwersacji (*Follow HTTP Stream*).
  * **Pliki dowodowe (`artefacts`)** – `training.pcapng` (plik treningowy) oraz `blackout.pcapng` (właściwy zapis ruchu z incydentu).
* **Kluczowe informacje:**
  * **Pakiety i zapis ruchu (PCAP):**
    * Dane przesyłane w sieci dzielone są na pojedyncze **pakiety** zawierające adres źródłowy (`Source` IP), docelowy (`Destination` IP) oraz nagłówki protokołów (np. `TCP`, `HTTP`, `DNS`). Plik **PCAP** jest surowym zapisem wszystkich pakietów przechodzących przez sieć w danym czasie.
  * **Filtrowanie ruchu (*Display Filters*):**
    * `http` – zawęża widok listy pakietów wyłącznie do żądań i odpowiedzi stron oraz paneli webowych.
    * `http.request.uri == "/login"` – filtruje żądania skierowane bezpośrednio pod konkretny punkt końcowy logowania.
  * **Analiza konwersacji i nagłówków HTTP:**
    * **Follow > HTTP Stream** – składa rozproszone pakiety żądania i odpowiedzi w jedną czytelną konwersację tekstową.
    * **Nagłówek `User-Agent`** – identyfikuje klienta wysyłającego żądanie; atakujący pozostawili niestandardową sygnaturę `GET-Bandits/1.0` zamiast ciągu typowego dla zwykłej przeglądarki.
    * **Nagłówek `Authorization` (Basic Auth / Base64)** – przesyła dane logowania zakodowane w Base64 (kodowanie, nie szyfrowanie), które Wireshark automatycznie dekoduje w polu *Credentials* po rozwinięciu sekcji *Hypertext Transfer Protocol*.
* **Zanotowane tropy:**
  * Sygnatura atakującego (*User-Agent*): `GET-Bandits/1.0`.
  * Przejęte poświadczenia użyte do logowania w panelu sieci energetycznej: `gridops:black0ut` (oraz treningowe `townhall:gingerbread`).
  * Wywołany punkt końcowy odpowiedzialny za odcięcie zasilania: `/admin/blackout`.
  * Zdobyta flaga: `THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}`.
