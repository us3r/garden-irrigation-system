# Zabezpieczenia

Cala logika bezpieczenstwa dziala na poziomie firmware ESP32 — niezaleznie od Home Assistant, WiFi czy jakiegokolwiek zewnetrznego systemu.

## Interlock stref

**Problem:** Jednoczesne wlaczenie kilku zaworow przeciaza transformator 24V AC (625mA, jeden zawor ~200-300mA).

**Rozwiazanie:** ESPHome `interlock`: tylko jedna strefa moze byc aktywna w danym momencie. Wlaczenie strefy 2 automatycznie wylacza strefe 1. To interlock programowy (firmware), nie sprzetowy: przekazniki sa niezalezne.

**Dodatkowa ochrona:** `interlock_wait_time: 2s` — 2 sekundy przerwy miedzy wylaczeniem jednej i wlaczeniem drugiej strefy. Daje zaworowi czas na fizyczne zamkniecie zanim otworzy sie nastepny.

```yaml
interlock: &interlock_group [zone_1, zone_2, zone_3, zone_4]
interlock_wait_time: 2s
```

## Auto-off (max runtime)

**Problem:** Jesli HA straci polaczenie, ktos zapomni wylaczyc strefe, lub automatyzacja sie zawiesi — zawor moze dzialac w nieskonczonosc, zalewajac ogrod.

**Rozwiazanie:** Kazda strefa ma timer auto-off. Domyslnie 30 minut, konfigurowalne z HA (slider 5-60 min). Wartosc przezywa restart ESP32 (`restore_value: true`).

**Naprawa double-timer:** Timer jest zaimplementowany jako `script` z `mode: restart`. Jesli strefa zostanie wylaczona i wlaczona ponownie przed uplywem czasu — timer resetuje sie czysto, zamiast tworzyc dwa rownolegle odliczania. Przy recznym wylaczeniu strefy `script.stop` anuluje timer.

```yaml
script:
  - id: zone_auto_off_1
    mode: restart
    then:
      - delay: !lambda "return id(max_runtime).state * 60 * 1000;"
      - switch.turn_off: zone_1
```

## Czujnik deszczu

**Problem:** Nawadnianie podczas deszczu to marnowanie wody i potencjalne przelanie ogrodu.

**Rozwiazanie:** Czujnik deszczu podlaczony bezposrednio do GPIO4 ESP32. Reakcja na firmware:

1. Natychmiastowe wylaczenie wszystkich 4 stref
2. LED zmienia kolor na niebieski (sygnalizacja deszczu)
3. Sygnal dzwiekowy z buzzera

**Blokada startu:** `on_press` reaguje tylko na moment, w ktorym zaczyna padac. Dlatego kazda strefa sprawdza czujnik w `on_turn_on`: jesli czujnik jest aktywny, strefa od razu sie wylacza (przekaznik zalacza sie na kilka milisekund, zawor nie zdazy sie otworzyc). Dotyczy to wlaczenia z HA, z web UI i z harmonogramu.

```yaml
on_turn_on:
  - if:
      condition:
        binary_sensor.is_on: rain_sensor
      then:
        - switch.turn_off: zone_1
      else:
        - script.execute: zone_started
        - script.execute: zone_auto_off_1
```

**Debounce:** Asymetryczny filtr: szybkie wykrycie deszczu (500ms), wolne odwolanie (5000ms). "Wykryj szybko, ale nie odwoluj alarmu, dopoki styk nie bedzie otwarty przez 5 s." To debounce, nie pomiar wilgotnosci: o tym, kiedy jest sucho, decyduje sam czujnik.

**Uszkodzony przewod:** czujnik to styk NO na wejsciu z pull-upem. Przerwany przewod wyglada jak "sucho", wiec system wtedy podlewa (fail-open). To swiadomy wybor: awaria czujnika nie blokuje podlewania na stale. Warto okresowo sprawdzic czujnik (zwarcie styku = niebieska dioda).

```yaml
filters:
  - delayed_on: 500ms
  - delayed_off: 5000ms
```

**Dodatkowa warstwa:** Automatyzacja w HA (`irrigation_rain_guard.yaml`) wysyla powiadomienie push. Harmonogram sprawdza czujnik przed kazda strefa, wiec deszcz w trakcie przerywa caly cykl.

## Restore mode

**Problem:** Po utracie zasilania lub reboocie ESP32 — w jakim stanie startuja przekazniki?

**Rozwiazanie:** `restore_mode: ALWAYS_OFF` na wszystkich strefach i LED. Niezaleznie od poprzedniego stanu — po reboocie wszystko jest wylaczone. Zadnego niekontrolowanego nawadniania.

```yaml
restore_mode: ALWAYS_OFF
```

## Niezaleznosc od WiFi i Home Assistant

**Problem:** Domyslnie ESPHome restartuje urzadzenie po 15 min bez WiFi i, niezaleznie od tego, po 15 min bez podlaczonego klienta API (Home Assistant). Restart przerywa aktywna strefe (ALWAYS_OFF) i caly cykl nawadniania.

**Rozwiazanie:** `reboot_timeout: 0s` w obu sekcjach. ESP32 nie restartuje sie przy utracie WiFi ani HA, konczy biezacy cykl. Auto-off timer i interlock dzialaja niezaleznie od sieci.

```yaml
wifi:
  reboot_timeout: 0s
api:
  reboot_timeout: 0s
```

## Fallback AP

**Problem:** Jesli dane WiFi sa bledne lub siec niedostepna — ESP32 jest nieosiagalny.

**Rozwiazanie:** Automatyczny hotspot `garden-irrigation-fallback` z captive portal. Mozna sie polaczyc i skonfigurowac nowe dane WiFi.

## Web server

**Problem:** HA jest offline — jak sterowac nawadnianiem?

**Rozwiazanie:** Lokalny web server na porcie 80 (`http://<ip>`). Pelny panel sterowania: wlaczanie/wylaczanie stref, podglad sensorow, zmiana max runtime.

**Basic auth:** panel moze otwierac zawory, wiec nie moze byc dostepny dla kazdego w sieci. Login i haslo sa w `secrets.yaml` (`web_server_username`, `web_server_password`). Najlepiej trzymac urzadzenie w osobnym VLAN-ie IoT.

## Improv Serial

**Problem:** Secrets.yaml ma literowke w hasle WiFi — urzadzenie nie laczy sie z siecia, fallback AP nie pomaga bo trzeba reflashowac.

**Rozwiazanie:** `improv_serial` pozwala zmienic dane WiFi przez port USB bez reflashowania firmware.

## Runtime counters (diagnostyka)

**Problem:** Jak wykryc ze jedna strefa dziala znaczaco dluzej niz inne? (np. zatkana dysza, uszkodzony zawor)

**Rozwiazanie:** `duty_time` per strefa z `restore: true`. Calkowity czas pracy kazdej strefy, widoczny w HA. Jesli strefa 3 ma 2x wiecej godzin niz reszta — cos jest nie tak.

## Sygnalizacja LED

**Problem:** Bez wizualnego feedbacku nie wiadomo czy system dziala, ma awarie, lub blokuje nawadnianie przez deszcz.

**Rozwiazanie:** Centralny skrypt `led_update` z hierarchia priorytetow — zawsze wyswietla najwazniejszy aktualny stan:

| Priorytet | Stan | Kolor | Efekt |
|-----------|------|-------|-------|
| 1 (najwyzszy) | Night mode | Wylaczony | — |
| 2 | Brak WiFi (awaria) | Czerwony | Szybkie miganie (200ms) |
| 3 | Deszcz aktywny | Niebieski | Powolne pulsowanie (2s) |
| 4 | Strefa aktywna | Zielony | Staly (80%) |
| 5 (najnizszy) | Standby | Bialy | Breathing (5-40%) |
| — | OTA update | Fioletowy | Staly |

**Wazne:** LED wraca do wlasciwego stanu po ustaniu zdarzenia — np. po ustaniu deszczu przechodzi na standby lub aktywna strefe (wczesniej zostawal niebieski na zawsze).

**Night mode:** Switch sterowalny z HA — mozna podpiac pod automatyzacje (np. wylacz LED 22:00-06:00). Nie wplywa na dzialanie systemu, tylko na diode.

## Podsumowanie

| Zabezpieczenie | Gdzie dziala | Wymaga HA? | Wymaga WiFi? |
|----------------|-------------|------------|--------------|
| Interlock stref | Firmware | Nie | Nie |
| Auto-off timer | Firmware | Nie | Nie |
| Czujnik deszczu (wylaczenie + blokada startu) | Firmware | Nie | Nie |
| Restore mode | Firmware | Nie | Nie |
| Niezaleznosc od WiFi i HA | Firmware | Nie | Nie |
| Fallback AP | Firmware | Nie | Nie |
| Web server (basic auth) | Firmware | Nie | Tak (LAN) |
| Improv Serial | Firmware | Nie | Nie (USB) |
| Sygnalizacja LED | Firmware | Nie | Nie |
| Night mode | Firmware + HA | Do sterowania tak | Nie |
| Runtime counters | Firmware + HA | Do podgladu tak | Tak |
| Powiadomienie o deszczu | HA | Tak | Tak |
| Harmonogram | HA | Tak | Tak |
