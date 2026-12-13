# LAN Monitor na Linux

Instalacja jako usługa w tle (systemd). Pakiet .deb jest utwardzony: ma wbudowany
interpreter, więc nie potrzebuje Pythona ani pakietów pip.

## Wymagania
- Debian/Ubuntu lub pochodne (Mint, Pop!_OS…), **64‑bit (amd64)**, z **systemd**.
- glibc **2.17** lub nowsza (praktycznie każda wspierana dystrybucja).
- **iproute2** (`ip`) i **iputils-ping** (`ping`); `apt` doinstaluje je sam.

## Instalacja z pakietu .deb (Debian/Ubuntu i pochodne)
1. Pobierz **[lanmonitor_1.27.0_amd64.deb](../../releases/latest/download/lanmonitor_1.27.0_amd64.deb)** (amd64).
2. Zainstaluj (sam pociągnie zależności):
   ```bash
   sudo apt install ./lanmonitor_1.27.0_amd64.deb
   ```
   (na starszych systemach: `sudo dpkg -i lanmonitor_1.27.0_amd64.deb && sudo apt -f install`)
3. Usługa startuje automatycznie. Otwórz pulpit: **http://127.0.0.1:8787**
   (ustawienia/kreator: http://127.0.0.1:8788/config).

> Pakiet jest **utwardzony**: zawiera zamrożony interpreter i skompilowane moduły —
> kod aplikacji nie jest jawny (tak jak instalator Windows). Nie wymaga Pythona w systemie.

Pełna wersja (FULL) działa 14 dni, potem wymaga licencji — patrz niżej.

## Obsługa usługi
```bash
systemctl status lanmonitor      # stan
systemctl restart lanmonitor     # restart
journalctl -u lanmonitor -f      # logi na żywo
```

## Dostęp do panelu z innego komputera
Domyślnie panel słucha tylko lokalnie (`127.0.0.1`) to bezpieczne. Aby wejść zdalnie:

- **Tunel SSH (zalecane):**
  ```bash
  ssh -L 8787:127.0.0.1:8787 user@serwer
  ```
  i otwórz `http://127.0.0.1:8787` u siebie; albo
- **nasłuch w LAN:** w `/var/lib/lanmonitor/config.json` ustaw `"host": "0.0.0.0"`,
  `sudo systemctl restart lanmonitor`, otwórz port w zaporze (`sudo ufw allow 8787/tcp`)
  i **ustaw hasło logowania** w `/config`.

## Aktywacja licencji
Tak samo jak na Windows, ten sam plik `.lic`:
- w panelu: `http://127.0.0.1:8787/license` → „Wczytaj plik .lic” / „Wczytaj inną licencję”,
- albo z konsoli:
  ```bash
  sudo lanmonitor --fingerprint          # odcisk serwera (podaj go przy zakupie)
  sudo lanmonitor --license plik.lic     # wgranie licencji
  sudo lanmonitor --set-password         # hasło logowania do panelu
  ```

## Deinstalacja
```bash
sudo apt remove lanmonitor            # usuwa program, ZOSTAWIA dane
sudo apt purge  lanmonitor            # usuwa też dane /var/lib/lanmonitor
```

## Uwagi
- Od 1.27 usługa działa jako osobny użytkownik systemowy **lanmonitor**. Dostaje tylko
  uprawnienie do surowych gniazd sieciowych (`CAP_NET_RAW`), potrzebne do skanu ARP i ping,
  a nie pełnego roota.
- Dane w `/var/lib/lanmonitor` należą do użytkownika `lanmonitor` (`chmod 750`). Przy aktualizacji
  z 1.26 pakiet sam przenosi własność plików, a ustawienia, historia i licencja zostają.
- Wykrywanie obejmuje automatycznie **wszystkie aktywne podsieci** serwera.

---
Twórca: **Piotr Pęsiek** · © 2026 Piotr Pęsiek. Wszelkie prawa zastrzeżone.
