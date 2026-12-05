# 🚌 Sledování odjezdů autobusů z IDOSu v Home Assistantu

Kompletní, podrobný návod krok za krokem, jak dostat aktuální odjezdy autobusů nebo vlaků včetně reálného zpoždění přímo z portálu **IDOS.cz** do **Home Assistantu** bez nutnosti instalovat nestabilní externí frontend doplňky z HACS.

Řešení využívá doplněk **AppDaemon** pro stahování a zpracování dat na pozadí a vestavěnou **Markdown kartu** s čistým HTML kódem, která zaručuje stabilní vzhled, dynamický odpočet minut a přehlednou tabulku dalších spojů.

## 📋 Co toto řešení umí?

* **Aktuální data z IDOSu:** Stahuje nejbližší odjezd a navazující spoje v náhodných intervalech (3–7 minut), aby nedocházelo k zbytečnému zatěžování serveru.
* **Dynamický odpočet minut:** Přímo v hlavním banneru ukazuje, za kolik minut spoj reálně odjíždí (např. *za 14 min* nebo *nyní*).
* **Barevné rozlišení stavu:** Hlavní banner svítí **zeleně**, pokud jede spoj včas, a **červeně**, pokud nabere zpoždění.
* **Chytré čištění dat:** Automaticky odstraňuje dlouhé názvy dopravců, odmazává parazitní koncové písmeno `"H"` u čísel linek (které IDOS vkládá do HTML kódu) a vynechává duplicitní hlavní spoj ze spodní tabulky.
* **Noční úsporný režim:** Mezi `00:00` a `04:30` skript automaticky spí, aby neodesílal požadavky v době, kdy většina spojů nejezdí.
* **100% stabilní formátování:** Využívá nativní prvek `<ha-alert>` a standardní HTML `<table>` uvnitř Markdown karty, takže se karta nikdy nerozsype.

## 🛠️ Krok 1: Instalace a nastavení AppDaemonu

Aby mohl Python skript běžet na pozadí a stahovat data z webu, potřebuješ v Home Assistantu doplněk **AppDaemon**.

1. V Home Assistantu přejdi do **Nastavení** → **Doplňky** → **Obchod s doplňky** (vpravo dole).
2. Vyhledej **AppDaemon** a klikni na **Nainstalovat**.
3. **DŮLEŽITÉ – Přidání knihoven (Dependencies):**
   Než doplněk spustíš, přepni nahoře na záložku **Konfigurace** (Configuration). Do pole `python_packages` je nutné přidat knihovny `beautifulsoup4` (pro čtení HTML kódu stránky) a `curl_cffi` (pro stažení stránky z IDOSu tak, aby požadavek vypadal jako běžný prohlížeč Chrome).

   Konfigurace doplňku musí vypadat takto:

   ```yaml
   init_commands: []
   python_packages:
     - beautifulsoup4
     - curl_cffi
   system_packages: []
   ```

4. Klikni na **Uložit** a poté na záložce **Informace** doplněk **Spusť** (doporučuji zapnout i *Spustit při startu* a *Hlídací pes / Watchdog*).
5. *Tip:* První spuštění bude trvat o něco déle (1–3 minuty), protože AppDaemon na pozadí stahuje a instaluje zadané Python balíčky. Průběh můžeš sledovat na záložce **Protokol** (Log).

## 🔍 Krok 2: Získání URL adresy pro vlastní zastávky

Než vložíš skript, potřebuješ získat přímý odkaz na vyhledávání konkrétní trasy z IDOSu:

1. Otevři v běžném prohlížeči na počítači portál **[idos.cz](https://idos.cz)**.
2. Vyber požadovaný jízdní řád (např. *Vlaky + Autobusy + MHD* nebo konkrétní regionální dopravu).
3. Do pole **Odkud** zadej svou výchozí zastávku a do pole **Kam** svou cílovou zastávku (datum a čas nevyplňuj, aby se vždy hledaly nejbližší spoje od aktuálního času).
4. Klikni na tlačítko **Hledat**.
5. Jakmile se zobrazí výsledky spojení, **zkopíruj celou URL adresu z adresního řádku prohlížeče**. Bude vypadat přibližně takto:
   `https://idos.cz/vlakyautobusymhdvse/spojeni/vysledky/?f=Zastavka%20A&fc=200003&t=Zastavka%20B&tc=200003`
6. Tento odkaz si ulož, vložíš ho v dalším kroku do Python skriptu.

## 🐍 Krok 3: Vytvoření Python skriptu

Pro úpravu souborů AppDaemonu použij doplněk **File Editor** nebo **Studio Code Server** (případně sdílenou složku přes Sambu).

1. Otevři složku `/addon_configs/a0d7b954_appdaemon/apps/` (ve starších instalacích může být cesta `/config/appdaemon/apps/`).
2. Vytvoř zde nový soubor s názvem **`idos_odjezdy.py`**.
3. Vlož do něj následující kód a **nezapomeň nahradit zástupnou URL adresu** svým vlastním odkazem z Kroku 2:

```python
from datetime import datetime, timedelta
import random
import appdaemon.plugins.hass.hassapi as hass
from bs4 import BeautifulSoup
from curl_cffi import requests


class IdosOdjezdy(hass.Hass):

  def initialize(self):
    self.fetch_departures({})

  def fetch_departures(self, kwargs):
    now = datetime.now()

    # Noční spánek od 00:00 do 04:30
    if now.hour < 4 or (now.hour == 4 and now.minute < 30):
      wake_up = now.replace(hour=4, minute=30, second=0, microsecond=0)
      sleep_seconds = int((wake_up - now).total_seconds()) + random.randint(
          5, 60
      )
      self.log(
          f"Noční klid (0:00–4:30). Skript spí do 4:30 ({sleep_seconds // 60}"
          " min)."
      )
      self.run_in(self.fetch_departures, sleep_seconds)
      return

    # SEM VLOŽ SVOU ZKOPÍROVANOU URL ADRESU Z IDOS.CZ
    url = "https://idos.cz/vlakyautobusymhdvse/spojeni/vysledky/?f=VYCHOZI_ZASTAVKA&fc=200003&t=CILOVA_ZASTAVKA&tc=200003"

    try:
      response = requests.get(url, impersonate="chrome120", timeout=15)

      if response.status_code == 200:
        soup = BeautifulSoup(response.text, "html.parser")
        connections = soup.find_all("div", class_="connection")

        if connections:
          parsed_list = []

          # IDOS v základním HTML vrací 3 nejbližší spoje
          for conn in connections[:6]:
            time_el = conn.find("p", class_="time")
            departure_time = (
                time_el.get_text(strip=True) if time_el else "Neznámý"
            )

            line_el = conn.find(class_="line-title")
            line_name = (
                line_el.get_text(strip=True).lstrip("÷").strip()
                if line_el
                else "Spoj"
            )

            # Robustnější hledání zpoždění
            delay_el = conn.find(class_=lambda x: x and 'delay' in x)
            if not delay_el:
               # Případně zkusíme najít element, kde je text o zpoždění
               delay_el = conn.find(string=lambda t: t and 'zpoždění' in t.lower())

            if delay_el:
               delay_text = delay_el.get_text(strip=True) if hasattr(delay_el, 'get_text') else str(delay_el).strip()
               has_delay = True
            else:
               delay_text = "Bez zpoždění"
               has_delay = False


            parsed_list.append({
                "odjezd": departure_time,
                "linka": line_name,
                "zpozdeni": delay_text,
                "ma_zpozdeni": has_delay,
            })

          next_bus = parsed_list[0]

          # Vytvoření / aktualizace senzoru přímo v Home Assistantu
          self.set_state(
              "sensor.idos_odjezdy",
              state=next_bus["odjezd"],
              attributes={
                  "friendly_name": "IDOS Odjezdy",
                  "icon": "mdi:bus-clock",
                  "linka": next_bus["linka"],
                  "zpozdeni": next_bus["zpozdeni"],
                  "ma_zpozdeni": next_bus["ma_zpozdeni"],
                  "aktualizovano": now.strftime("%H:%M"),
                  "dalsi_spoje": parsed_list,
              },
          )
          self.log(
              f"Aktualizováno: {next_bus['odjezd']} ({next_bus['zpozdeni']})"
          )

    except Exception as e:
      self.log(f"Chyba při stahování: {str(e)}")

    # Náhodný interval aktualizace 3 až 7 minut (180 až 420 sekund)
    next_run_delay = random.randint(180, 420)
    self.run_in(self.fetch_departures, next_run_delay)
```

## ⚙️ Krok 4: Registrace aplikace v `apps.yaml`

Aby AppDaemon věděl, že má tvůj nový skript spustit, musíš ho zapsat do konfiguračního souboru.

1. Ve stejné složce (`apps/`) otevři soubor **`apps.yaml`**.
2. Přidej na konec souboru následující řádky (případné ukázkové `hello_world` můžeš smazat):

```yaml
idos_odjezdy_app:
  module: idos_odjezdy
  class: IdosOdjezdy
```

* `module` odpovídá názvu souboru bez přípony `.py` (`idos_odjezdy`).
* `class` odpovídá názvu třídy uvnitř skriptu (`IdosOdjezdy`).

3. Po uložení se skript automaticky spustí. Můžeš si to ověřit v Home Assistantu v **Nástroje pro vývojáře** → **Stavy**, kde vyhledáš entitu **`sensor.idos_odjezdy`**.

### 🎨 Krok 5: Vytvoření karty na dashboardu
Pro zobrazení nepoužíváme žádné externí karty z HACS (které často hlásí chybu *Custom element not found*), ale vestavěnou Markdown kartu v kombinaci s nativním prvkem `<ha-alert>` a HTML tabulkou.

1. Na svém dashboardu klikni vpravo nahoře na ikonu tužky (**Upravit dashboard**) → **+ Přidat kartu**.
2. Vyber kartu **Markdown**.
3. Klikni dole na **Zobrazit editor kódu** a vlož následující vylepšený YAML kód (uprav si název trasy `Zastávka A → Zastávka B` a případně název svého dopravce v filtru `replace` pro kratší výpis):

```yaml
type: markdown
content: |
  {% set zpozdeni = state_attr('sensor.idos_odjezdy', 'zpozdeni') %}
  {% set je_vczas = ('včas' in zpozdeni.lower() or 'bez zpoždění' in zpozdeni.lower()) %}

  {% set z_list = zpozdeni | regex_findall('(\\d+)') %}
  {% set zpozdeni_min = z_list[0] | int(0) if z_list is defined and z_list | length > 0 else 0 %}

  {% set hlavni_linka = state_attr('sensor.idos_odjezdy', 'linka') | replace('Název Dopravce a.s.', '') | replace('Bus ', 'Linka ') | regex_replace('H$', '') %}
  {% set odjezd_str = states('sensor.idos_odjezdy') %}

  {% if zpozdeni_min > 0 %}
    {% set ocekavany_ts = today_at(odjezd_str) | as_timestamp + (zpozdeni_min * 60) %}
    {% set ocekavany_str = ocekavany_ts | timestamp_custom('%H:%M', true) %}
    {% set odjezd_ts = ocekavany_ts %}
  {% else %}
    {% set ocekavany_str = odjezd_str %}
    {% set odjezd_ts = today_at(odjezd_str) | as_timestamp %}
  {% endif %}

  {% set minuty = ((odjezd_ts - now() | as_timestamp) / 60) | round(0, 'ceil') | int %}
  {% set spoje = state_attr('sensor.idos_odjezdy', 'dalsi_spoje') %}

  <ha-alert alert-type="{{ 'success' if je_vczas else 'error' }}">
    <strong>🚌 Zastávka A → Zastávka B</strong><br>
    Odjezd: <strong><font size="5">{{ odjezd_str }}</font></strong> {% if zpozdeni_min > 0 %}→ Očekáváno: <strong>{{ ocekavany_str }}</strong>{% endif %}
    {% if minuty >= 0 %} <strong>({{ 'nyní' if minuty == 0 else 'za ' ~ minuty ~ ' min' }})</strong>{% endif %} • {{ hlavni_linka }}<br>
    Stav: <strong>{{ zpozdeni }}</strong> <em>(aktualizováno {{ state_attr('sensor.idos_odjezdy', 'aktualizovano') }})</em>
  </ha-alert>

  <strong>Následující spoje:</strong>

  <table width="100%" style="border-collapse: collapse;">
    <tr style="border-bottom: 1px solid var(--divider-color);">
      <th style="text-align: left; padding: 4px;">Odjezd</th>
      <th style="text-align: left; padding: 4px;">Očekáváno</th>
      <th style="text-align: left; padding: 4px;">Linka</th>
      <th style="text-align: right; padding: 4px;">Stav</th>
    </tr>
    {%- if spoje is defined and spoje -%}
      {%- for spoj in spoje if spoj.odjezd != odjezd_str -%}
        {% set s_list = spoj.zpozdeni | regex_findall('(\\d+)') %}
        {% set s_min = s_list[0] | int(0) if s_list is defined and s_list | length > 0 else 0 %}
        {% set s_ocekavany_str = (today_at(spoj.odjezd) | as_timestamp + (s_min * 60)) | timestamp_custom('%H:%M', true) if s_min > 0 else spoj.odjezd %}
        {% set s_stav_text = ('🟢 ' ~ spoj.zpozdeni) if ('včas' in spoj.zpozdeni.lower() or 'bez zpoždění' in spoj.zpozdeni.lower()) else ('🔴 ' + spoj.zpozdeni) %}
        {% set s_linka_clean = spoj.linka | replace('Název Dopravce a.s.', '') | replace('Bus ', '') | regex_replace('H$', '') %}
    <tr style="border-bottom: 1px solid var(--divider-color);">
      <td style="padding: 4px;">{{ spoj.odjezd }}</td>
      <td style="padding: 4px;"><strong>{{ s_ocekavany_str }}</strong></td>
      <td style="padding: 4px;">{{ s_linka_clean }}</td>
      <td style="text-align: right; padding: 4px;">{{ s_stav_text }}</td>
    </tr>
      {%- endfor -%}
    {%- endif -%}
  </table>
```

4. Klikni na **Uložit**.

## ❓ Časté dotazy a řešení problémů (FAQ)

* **Jak odstranit dlouhý název mého regionálního dopravce z karty?**
  Podívej se v *Nástrojích pro vývojáře* na atribut `linka` u entity `sensor.idos_odjezdy` (např. `Bus 102 Dopravní podnik s.r.o.`). Přesný název dopravce pak vlož do filtru `| replace('Dopravní podnik s.r.o.', '')` v kódu Markdown karty.
* **Proč karta ukazuje v tabulce jen 2 další spoje (celkem 3), i když je v Pythonu limit `[:6]`?**
  Portál IDOS.cz v základním výpisu HTML stránky posílá pouze 3 nejbližší spoje. Další spoje na webu donačítá až po kliknutí na tlačítko přes JavaScript (AJAX). Karta tedy zobrazí všechny 3 stažené spoje – první nahoře v barevném boxu a zbývající dva v tabulce pod ním.
* **Proč je v kódu karty `regex_replace('H$', '')`?**
  IDOS má v HTML kódu u čísel linek schovaný pomocný popisek pro detail spoje (písmeno `H`), který při běžném prohlížení skryje pomocí CSS. Při stahování textu přes Python se toto písmeno nalepí za číslo linky (např. `Bus 102H`). Tento filtr ho automaticky odstřihne.
* **Karta po restartu Home Assistantu hlásí chybu šablony (`ValueError` nebo `NoneType`)**
  Senzor `sensor.idos_odjezdy` vytváří AppDaemon dynamicky až po svém naběhnutí. Po úplném restartu Home Assistantu trvá několik desítek sekund, než AppDaemon nastartuje a poprvé stáhne data z IDOSu. Poté karta sama naskočí.
* **Jak přidat další směr (např. cestu zpět)?**
  Stačí v souboru `idos_odjezdy.py` zkopírovat blok stahování (nebo vytvořit druhou třídu/soubor), změnit `url` na opačný směr a uložit výsledek pod novým názvem entity, například `sensor.idos_odjezdy_zpet`. Poté vytvoříš druhou Markdown kartu se stejným kódem, kde jen přepíšeš název entity.

## ⚖️ Právní upozornění (Disclaimer)

* Tento projekt a přiložený kód slouží výhradně pro **osobní, nekomerční a vzdělávací účely** (zobrazení informací na vlastním domácím dashboardu).
* Skript přistupuje k veřejně dostupným webovým stránkám portálu IDOS.cz v šetrných, náhodně rozložených intervalech s nočním klidem tak, aby nedocházelo k nadměrnému zatěžování cílových serverů. Autor nenese žádnou odpovědnost za případné zablokování IP adresy při nevhodné úpravě intervalů dotazování.
* Zdrojový kód není nijak oficiálně spojen s provozovatelem portálu IDOS.cz (společností CHAPS spol. s r.o.) ani se žádným dopravcem. Vzhledem k tomu, že skript parsuje veřejné HTML, může jakákoliv budoucí změna struktury webu IDOS.cz vyžadovat úpravu selektorů v Python skriptu.
