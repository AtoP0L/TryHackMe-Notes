# 🎄 Advent of Cyber 2026 – Day 2

## Bezpieczeństwo haseł i uwierzytelnianie (Blue Team / Security Awareness)

* **Cel:** Analiza słabości haseł po włamaniu do systemu SleighTrack, poznanie metod ataków oraz zasad tworzenia silnych haseł i ochrony kont.
* **Użyte narzędzia:**
  * **PassSec** – gra edukacyjna (stworzona przez Elfa Robina) ucząca wykrywania słabych haseł i obrony przed atakami.
  * **Password Managers** – bezpieczne sejfy na hasła: online w chmurze (np. **1Password**) oraz offline w pliku lokalnym (np. **KeePass**).

### Kluczowe informacje i pojęcia
* **Najczęstsze błędy w hasłach:**
  * Wzory klawiaturowe (*keyboard walk patterns*, np. `qwerty`, `tyuiop`).
  * Dane osobiste (np. imię, rok urodzenia, imię zwierzaka – `sarah1990`, `Fluffy99`).
  * Słowa słownikowe i popularne frazy (np. `password`, `iloveyou`, `123456`).
  * Powtarzanie tego samego hasła w wielu serwisach (*password reuse*).
* **Metody łamania haseł:**
  * **Brute Force** – systematyczne sprawdzanie każdej możliwej kombinacji znaków (działa na krótkie hasła).
  * **Dictionary Attack** – testowanie list popularnych słów, fraz i wycieków (wykorzystuje przewidywalne wzorce).
  * **Credential Stuffing** – używanie wykradzionych par login/hasło w innych serwisach (wykorzystuje powtarzanie haseł).
* **3 filary silnego hasła (krok po kroku):**
  1. **Długość (Length)** – najważniejszy czynnik (np. `dragoncastlefirekingdom`).
  2. **Nieprzewidywalność** – losowe, niepowiązane ze sobą słowa (np. `marbletrumpetcactusrailway`).
  3. **Złożoność** – dodanie cyfr, wielkich liter i znaków specjalnych jako wykończenie (np. `m4rbl3-Trump3t-c4ctu5-r4i1W4y@#!`).
* **Menedżery haseł i MFA:**
  * **Master password** – jedyne główne hasło, które musisz zapamiętać, korzystając z menedżera haseł.
  * **MFA (Multi-Factor Authentication)** – ochrona przed phishingiem i kradzieżą hasła; wymaga min. 2 czynników z różnych kategorii: *coś, co wiesz* (hasło/PIN), *coś, co masz* (telefon, klucz sprzętowy), *coś, czym jesteś* (odcisk palca, twarz).

### Zanotowane tropy i odpowiedzi z pokoju
* **Złamane hasła elfów:** `snowflake123` (Elf Frosty), `santa` (Elf Jingle), `wareville1` (Elf Tinsel).
* **Odpowiedzi do zadań (Q&A):**
  * Technika ponownego użycia wykradzionego hasła w innych serwisach: `Credential Stuffing`
  * Błąd polegający na tworzeniu haseł typu `qwerty`, `tyuiop`: `Keyboard walk pattern`
  * Najważniejsza cecha dobrego hasła: `Length`
  * Hasło, którego nie wolno zapomnieć w menedżerze haseł: `master password`
* **Zdobyte flagi (PassSec):**
  * *The Break-In*: `THM{Ch3ckl1st_B34ts_H4ck3rs}`
  * *The Stalker's Notebook*: `THM{Y0ur_P0st5_4r3_Clu35}`
  * *The Spare Key*: *THM{MFA_St0ps_Br34ch3s}*
