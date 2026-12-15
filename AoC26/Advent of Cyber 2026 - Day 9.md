# 🎄 Advent of Cyber 2026 – Day 9

## Kontrola dostępu i podatność IDOR (Web / AppSec)

* **Cel:** Sprawdzenie bezpieczeństwa portalu subskrybentów *The Wareville Gazette* poprzez przetestowanie kontroli dostępu (podatności IDOR) i odczytanie prywatnych notatek z konta szefa ochrony, zanim zrobią to **The GET Bandits**.
* **Użyte narzędzia:**
  * **Przeglądarka internetowa (pasek adresu URL)** – ręczna manipulacja parametrami zapytania HTTP (`GET`) w adresie strony.
  * *(Wspomniane w teorii)* `base64 -d` / **CyberChef** – dekodowanie identyfikatorów ukrytych za pomocą Base64 (np. `NTQ=` → `54`).
* **Kluczowe informacje:**
  * **IDOR** (*Insecure Direct Object Reference*) – podatność polegająca na tym, że aplikacja pobiera zasób na podstawie identyfikatora podanego przez użytkownika (np. w pasku adresu), nie sprawdzając, czy zalogowany użytkownik ma prawo do tego konkretnego obiektu.
  * **Parametr URL** – część adresu po znaku `?` w formacie `nazwa=wartość` (np. `account.php?user_id=54`), przekazująca instrukcje do serwera.
  * **Enumeracja (*Enumeration*)** – systematyczne odpytywanie o kolejne numery identyfikatorów (np. od `1` w górę), pozwalające na masowe pobranie danych wszystkich użytkowników.
  * **Uwierzytelnianie vs Autoryzacja:**
    * *Authentication* (uwierzytelnianie) – odpowiada na pytanie „kim jesteś?” (logowanie).
    * *Authorisation* (autoryzacja) – odpowiada na pytanie „czy masz uprawnienia do tego zasobu?” (brak tej weryfikacji powoduje IDOR).
  * **Dlaczego maskowanie nie naprawia IDOR:**
    * Kodowanie **Base64** (np. `user_id=NTQ=`) to tylko zapis, a nie szyfrowanie — można je natychmiast odwrócić.
    * Losowe, długie identyfikatory (np. UUID) utrudniają zgadywanie, ale nadal nie chronią zasobu, jeśli identyfikator wycieknie (np. z udostępnionego linku lub maila) — jedyną skuteczną naprawą jest **weryfikacja uprawnień po stronie serwera** przy każdym żądaniu.
* **Zanotowane tropy:**
  * Dane logowania subskrybenta McSkidy: `mcskidy` : `h0meAl0ne2026` (przypisane ID: `user_id=54`).
  * Podatny parametr w adresie URL: `user_id` (`http://MACHINE_IP/account.php?user_id=1`).
  * Konto szefa ochrony (*Head of Security*): `user_id=1`.
  * Zdobyta flaga: `THM{n3v3r_ch3ck3d_th3_t1ck3t}`.
