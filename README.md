# Heizung Schema – Buderus WLW186i für Home Assistant

[![Open in HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=WLW186iMuro&repository=heizung-schema-card&category=plugin)

Anlagenschema im Stil des Bosch-HMI-800 für die Luft-Wasser-Wärmepumpe **Buderus Logatherm WLW186i** (Bosch-Schwestermodell: Compress 5800i/6800i AW), ausgelesen über [EMS-ESP](https://emsesp.org).

- links die Werte der Außeneinheit, rechts die der Inneneinheit, in der Mitte das Schema mit Primärkreis (Wärmeträger, PC0), Heizkreis, Warmwasserspeicher
- Verdichter dreht sich nach Drehzahl, Leitungen zeigen die Fließrichtung, Abtauen (4-Wege-Ventil) und geschätzte Vereisung werden angezeigt
- Spreizung und Durchfluss von Primär- und Heizkreis, im Warmwasserbetrieb passend ausgeblendet
- Primärkreis-Spreizung als **TC1 − TC0**: Darauf regelt die WP die Pumpe PC0, auch wenn die Einstellung in der Anlage „Temp.diff. TC3/TC0“ heißt. TC3 zeigt im Heizbetrieb 0,3–0,5 K weniger.
- Drehzahl der Wärmeträgerpumpe PC0, Pumpensolldruck PC1 und Beimischung im Puffer (Hydraulische Weiche/TP70)
- E-Heizer (Heizstab) in der Inneneinheit: glüht bei Betrieb und zeigt die Leistung in kW. Die Leitungen laufen auch dann, wenn nur der Heizstab heizt. In der Spalte Inneneinheit stehen Zweck, Leistung, Stufe und der Stromverbrauch.
- Farben folgen deinem Theme, ein Klick auf einen Wert öffnet die Entität

![Heizung Schema](docs/schema.png)

## Installation

1. Auf **Open in HACS** klicken. Alternativ: HACS → ⋮ → *Benutzerdefinierte Repositories* → diese Repository-URL, Kategorie **Dashboard**.
2. **Herunterladen**. HACS trägt die Ressource selbst ein und hält sie aktuell.
3. Browser-Cache leeren (Strg+F5), dann ist die Karte `Heizung Schema` in der Kartenauswahl.

Dashboards im YAML-Modus: Ressource `/hacsfiles/heizung-schema-card/heizung-schema-card.js` als *JavaScript-Modul* von Hand eintragen.

## Dashboard anlegen

Das Schema braucht Platz, deshalb als eigenes Dashboard mit Ansichtstyp **Panel**. Fertige Konfiguration zum Einfügen: [`examples/dashboard.yaml`](examples/dashboard.yaml).

```yaml
type: custom:heizung-schema-card
```

Mehr ist bei Standardnamen nicht nötig.

## Voraussetzungen

- Home Assistant mit EMS-ESP (MQTT-Discovery). Die Karte erwartet die Standardnamen `sensor.boiler_…`, `binary_sensor.boiler_…`, `sensor.thermostat_…`.
- Die Texte der Betriebsart (`Heizen`, `Warmwasser`, `Abtauen`) werden deutsch und englisch erkannt. Bei anderer Spracheinstellung von EMS-ESP kann die Anzeige der Betriebsart abweichen.

## Optionen

```yaml
type: custom:heizung-schema-card
side_width: 190              # Breite der Seitenspalten in Pixel
center_background: "#181818" # Hintergrund des Schemas (Standard: Theme)
entities:                    # abweichende Entitäten, nur die nötigen angeben
  outdoor: sensor.boiler_outdoortemp
  cop: sensor.meine_arbeitszahl
```

## Entitäten

Heißt eine Entität bei dir anders, steht an der Stelle „–“. Dann in *Entwicklerwerkzeuge → Zustände* nach `boiler_` filtern und den Schlüssel unter `entities:` überschreiben.

**Aus EMS-ESP (Standardnamen):** `outdoor`, `outdoor_damped` (`sensor.thermostat_dampedoutdoortemp`), `pressure`, `el_power`, `flow`, `ret`, `flow_rate`, `target_flow`, `dhw_actual`, `dhw_set`, `valve3`, `dhw_charging`, `heating_active`, `comp_on`, `comp_speed`, `activity`, `fan`, `tr1`, `ph1`, `tr3`, `tr6`, `hp4way`, `pc0flow`, `circ_spd` (`sensor.boiler_hpcircspd`), `pc1_press` (`number.boiler_hpsetdiffpress`), `tc3`, `tc1`, `tc0`, `tl2`, `ta4`, `pan_heater`, `aux_heater`, `aux_level`, `aux_step1`, `aux_step2`, `aux_step3`, `aux_energy`

Der E-Heizer ist auf einen Heizstab mit 9 kW in drei Stufen à 3 kW ausgelegt (WLW186i mit TP70). Die Leistung kommt aus `aux_level` (100 % = 9 kW), sonst aus den Stufenschaltern `aux_step1` bis `aux_step3`. Fehlen diese Entitäten, bleibt der E-Heizer auf „Aus“, solange `aux_heater` nicht „Heizen“ oder „Warmwasser“ meldet.

**Rechnet die Karte selbst, wenn die Entität fehlt** (nichts anzulegen):

| Schlüssel | Anzeige | Berechnung |
|---|---|---|
| `heat_power` | Heizleistung | Durchfluss Heizkreis × 1,163 × (Vorlauf − Rücklauf) |
| `cop` | Arbeitszahl gesamt | Wärmemenge ÷ Strom aus `boiler_nrgtotal` / `boiler_metertotal` |
| `pc0flow_calc` | Durchfluss Primärkreis (PC0), mit „≈“ | Kennlinie der Primärkreispumpe aus `boiler_hpcircspd` |

Die Kennlinie der Primärkreispumpe wurde an einer WLW186i-7 mit TP70 (Pumpe Grundfos UPM4 LIN 25-75) ermittelt. Im Heizbetrieb gilt seit v1.1.7 durchgehend 17,0 × % Drehzahl (Durchfluss proportional zur Drehzahl, Affinitätsgesetz): 25 % ≈ 425, 30 % ≈ 510, 35 % ≈ 595, 40 % ≈ 680, 50 % ≈ 850 l/h. Ermittelt aus dem Einsetzen der Beimischung im Puffer bei verschiedenen PC1-Durchflüssen und der Wärmebilanz, bezogen auf den PC1-Wert der Wärmepumpe. Der `pc0flow`-Messwert der Pumpe (nur ab ca. 900 l/h verfügbar) liegt etwa 7 % darüber; seit v1.1.8 zeigt die Karte ihn im Heizbetrieb durch 1,073 geteilt an, damit Messwert und Kennlinie denselben Maßstab haben (im Warmwasserbetrieb roh). Beide Werte sind Schätzungen der Pumpe (±0,1 m³/h laut Grundfos). Bei anderen Größen ist der „≈“-Wert nur eine Näherung.

## Eigene Fühler (optional)

Bei der WLW186i mit TP70 misst EMS-ESP den Rücklauf zur Wärmepumpe (praktisch TC0), nicht den Rücklauf der Fußbodenheizung. Wer eigene Anlegefühler hat, zum Beispiel DS18B20 (Dallas) am EMS-ESP-Gateway, trägt sie so ein:

```yaml
type: custom:heizung-schema-card
entities:
  hk_flow_ext: sensor.temperaturesensor_28_xxxx   # Vorlauf Heizkreis am Rohr
  hk_ret_ext: sensor.temperaturesensor_28_yyyy    # Rücklauf Heizkreis vor dem Puffer
  dhw_out: sensor.temperaturesensor_28_zzzz       # Warmwasser-Austritt am Speicher
```

- Ohne Eintrag zeigt die Karte wie bisher die EMS-Werte `flow` und `ret`.
- Hinter Vor- und Rücklauf steht, woher der Wert kommt: „Fühler“ oder „EMS“. Spreizung und berechnete Heizleistung nutzen dieselbe Quelle.

## Beimischung im Puffer

Der Puffer (TP70) trennt Primärkreis (PC0) und Heizkreis (PC1) hydraulisch. Fördert PC1 mehr als PC0, mischt sich Rücklauf in den Vorlauf der Fußbodenheizung. Die Karte zeigt dafür in der Spalte Inneneinheit:

```
Beimischung = (TC1 − Vorlauf Heizkreis) − (TC0 − Rücklauf Heizkreis)
```

- **ab +0,5 K „Beimischung“** (gelb, ab 1,5 K rot): PC1 > PC0
- **ab −0,5 K „Rückströmung“** (blau): PC0 > PC1, Vorlauf strömt direkt zurück zur Wärmepumpe
- dazwischen „ausgeglichen“ (grün); im Warmwasserbetrieb, beim Abtauen und bei Verdichter aus kein Wert

Die Karte rechnet das selbst, sobald `hk_flow_ext` und `hk_ret_ext` eingetragen sind. Eine eigene Entität (Standard `sensor.wp_beimischung_puffer`, in K) hat Vorrang, zum Beispiel ein Template-Sensor mit Fühler-Offsets. `mixing: ""` schaltet die eigene Entität ab.
- Sind beide Heizkreis-Fühler eingetragen und hat einer gerade keinen Wert, nehmen beide die EMS-Werte („EMS (Fühler ausgefallen)“). So wird die Spreizung nie aus zwei verschiedenen Messstellen gemischt.
- Die Zeile „Warmwasser Ausgang“ erscheint nur, wenn `dhw_out` eingetragen ist.

**Optional, ohne Ersatz:** `icing` und `icing_status` (geschätzte Vereisung des Verdampfers; ohne Entität zeigt die Karte „Aus“) und `pv_status` (Status einer PV-Überschuss-Steuerung; ohne Entität ist das Feld ausgeblendet).

## Datenschutz

Die Karte liest nur Zustände aus deinem Home Assistant im Browser. Sie sendet nichts ins Internet und speichert nichts.

## Hinweise

Privates Hobbyprojekt, keine Verbindung zu Bosch oder Buderus. Die Namen sind Marken der jeweiligen Inhaber. Nutzung auf eigene Verantwortung; die Karte verändert keine Einstellungen an der Heizung.

Lizenz: [MIT](LICENSE)
