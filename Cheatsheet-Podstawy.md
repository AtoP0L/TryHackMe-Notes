# 🛠️ CTF & Pentesting Cheatsheet (Podstawy)

Szybka ściągawka z najczęstszych komend podczas robienia pokoi na TryHackMe.

---

## 🔍 1. Nmap (Skanowanie sieci i portów)

### Najczęstsze komendy
```bash
# Szybki skan wszystkich portów (na start)
nmap -p- --min-rate 5000 <IP>

# Dokładny skan wykrytych portów (skrypty + wersje usług)
nmap -sC -sV -p 21,22,80 <IP>

# Skan pełny z zapisem do pliku
nmap -sC -sV -p- -oN nmap_scan.txt <IP>
```

### Najważniejsze flagi Nmap

| Flaga | Co robi? | Kiedy używać? |
| :--- | :--- | :--- |
| **`-sC`** | Uruchamia domyślne skrypty NSE | Zawsze przy dokładnym skanowaniu (szuka podstawowych podatności, anonimowego FTP itp.) |
| **`-sV`** | Wykrywa dokładne wersje usług | Zawsze, aby znaleźć konkretny exploit na daną wersję oprogramowania |
| **`-p-`** | Skanuje wszystkie **65 535** portów | Gdy domyślne 1000 portów nie daje punktu zaczepienia |
| **`-p 80,443`** | Skanuje tylko wskazane porty | Gdy znasz już otwarte porty i chcesz je szybko przeskanować z `-sC -sV` |
| **`-Pn`** | Pomija sprawdzanie czy host żyje (ping) | Gdy maszyna blokuje pingi (ICMP) i Nmap pokazuje *Host seems down* |
| **`-sU`** | Skanuje porty **UDP** (np. DNS 53, SNMP 161) | Gdy porty TCP nic nie dają (wolne skanowanie, warto dodać `--top-ports 20`) |
| **`-O`** | Próbuje wykryć system operacyjny (OS) | Do określenia czy cel to Linux czy Windows |
| **`--min-rate 5000`** | Wysyła min. 5000 pakietów na sekundę | Znacznie przyspiesza skanowanie `-p-` w sieci VPN TryHackMe |

---

## 📂 2. Gobuster (Szukanie ukrytych katalogów i plików)

### Podstawowe komendy
```bash
# Szukanie katalogów na stronie WWW
gobuster dir -u http://<IP> -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt

# Szukanie konkretnych rozszerzeń plików (np. .php, .txt, .bak)
gobuster dir -u http://<IP> -w /usr/share/wordlists/dirb/common.txt -x php,txt,html,bak

# Szybkie skanowanie z większą liczbą wątków (50)
gobuster dir -u http://<IP> -w /usr/share/wordlists/dirb/common.txt -t 50
```

### Przydatne flagi Gobuster
* **`dir`** – tryb wyszukiwania katalogów i plików.
* **`-u`** – pełny adres URL celu (z `http://` lub `https://`).
* **`-w`** – ścieżka do słownika (wordlist).
* **`-x`** – rozszerzenia plików do sprawdzenia po przecinku (np. `-x php,txt`).
* **`-t`** – liczba wątków (domyślnie 10; ustawienie `50` mocno przyspiesza skan).
* **`-k`** – ignoruje błędy certyfikatu SSL (przydatne przy `https://`).

---

## 🚪 3. Jak dobrać się do popularnych portów?

### Port 21 – FTP (File Transfer Protocol)
1. **Sprawdź logowanie anonimowe** (często działa w CTF):
   ```bash
   ftp <IP>
   # Login: anonymous
   # Hasło: (wciśnij Enter lub wpisz cokolwiek)
   ```
2. **Podstawowe komendy w FTP:**
   * `ls -la` – pokazuje wszystkie pliki (również ukryte).
   * `binary` – **WAŻNE!** Wpisz przed pobraniem plików binarnych/archiwów, żeby ich nie uszkodzić.
   * `get nazwa_pliku` – pobiera plik na Twój komputer.
   * `put nazwa_pliku` – wysyła plik na serwer (jeśli masz uprawnienia zapisu, możesz wrzucić reverse shella).
3. **Brute-force hasła (jeśli znasz login):**
   ```bash
   hydra -l <LOGIN> -P /usr/share/wordlists/rockyou.txt ftp://<IP>
   ```

---

### Port 22 – SSH (Secure Shell)
1. **Logowanie hasłem:**
   ```bash
   ssh uzytkownik@<IP>
   ```
2. **Logowanie kluczem prywatnym (`id_rsa`):**
   *(Jeśli znalazłeś klucz prywatny np. przez FTP lub na stronie WWW)*
   ```bash
   chmod 600 id_rsa
   ssh -i id_rsa uzytkownik@<IP>
   ```
3. **Łamanie hasła do klucza `id_rsa` (gdy prosi o passphrase):**
   ```bash
   ssh2john id_rsa > hash.txt
   john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt
   ```
4. **Brute-force SSH (Hydra):**
   ```bash
   hydra -l <LOGIN> -P /usr/share/wordlists/rockyou.txt ssh://<IP>
   ```

---

### Port 80 / 443 – HTTP / HTTPS (Strony WWW)
1. **Ręczne sprawdzenie w przeglądarce:**
   * Zobacz **źródło strony** (`Ctrl + U`) – szukaj komentarzy HTML (`<!-- ... -->`) z hasłami lub ścieżkami.
   * Sprawdź `http://<IP>/robots.txt` oraz `http://<IP>/sitemap.xml`.
   * Sprawdź stopkę strony (często zdradza nazwę i wersję CMS, np. WordPress, Joomla).
2. **Skanowanie katalogów:**
   * Użyj **Gobustera** (komendy wyżej), aby znaleźć panele logowania (`/admin`, `/login`, `/wp-login.php`), pliki kopii zapasowych (`.bak`, `.zip`) lub katalogi `/uploads`.
3. **Skanowanie konkretnego CMS-a (np. WordPress):**
   ```bash
   wpscan --url http://<IP> -e u
   ```
4. **Szukanie exploitów na znalezioną wersję usługi:**
   ```bash
   searchsploit <nazwa_uslugi> <wersja>
   ```

---

## ⚡ 4. Szybki Reverse Shell (Po uzyskaniu wykonania kodu)

1. **Nasłuch u Ciebie (Kali):**
   ```bash
   nc -lvnp 4444
   ```
2. **Stabilizacja powłoki po złapaniu połączenia:**
   ```bash
   python3 -c 'import pty; pty.spawn("/bin/bash")'
   export TERM=xterm
   ```
3. **Szybkie szukanie eskalacji uprawnień (Root):**
   ```bash
   sudo -l                                # Co możesz uruchomić jako sudo bez hasła
   find / -perm -u=s -type f 2>/dev/null  # Pliki z bitem SUID
   ```
