# Wohnungsmarkt-Analyse Wien

Analyse und Preis/Leistungs-Bewertung von Mietwohnungen in Wien unter Berücksichtigung der Öffi-Anbindung. Daten von Willhaben und ImmoScout24 werden gescrapt, über Kafka in MongoDB gespeichert, bereinigt, mit Spark analysiert und mit einem ML-Modell bewertet („guter Deal“ vs. „zu teuer“). Die Ergebnisse werden über ClickHouse in einem Grafana-Dashboard angezeigt.

```
Scraper (Node.js) → Kafka → MongoDB → Spark / ML → MongoDB → ClickHouse → Grafana
```

## Voraussetzungen
- Docker Desktop
- Python 3.12
- Node.js 18 oder neuer
- Java JDK 17 (für Spark)
- VS Code

## Einrichtung

**1. Virtuelle Python-Umgebung anlegen**
```
python -m venv .venv
.venv\Scripts\activate
```

**2. Python-Abhängigkeiten installieren**
```
python -m pip install -r requirements.txt
```
Sollte etwas nicht klappen, die exakten Versionen verwenden (Stand: Windows):
```
python -m pip install -r requirements-lock.txt
```

**3. Node-Abhängigkeiten installieren**
```
cd immo_webscraper
npm install
```

**4. Docker-Container starten** (MongoDB, Kafka, Zookeeper, Spark)
```
docker compose up -d
```
Kafka braucht danach einige Sekunden. Mit `docker compose ps` prüfen, ob alles läuft.

## Ausführen

**Notebooks** (Kernel: `.venv`), der Reihe nach:
1. `01_data_source_layer.ipynb` – Datenquellen und Scraping
2. `02_data_storage_layer.ipynb` – Rohzone, Bereinigung, `listings_clean` in MongoDB
3. `notebooks/03_ml.ipynb` | Spark-Analyse, ML-Modell, Bewertungen zurück nach MongoDB |
4.  `notebooks/04_data_output_layer.ipynb` | Ergebnisse von MongoDB nach ClickHouse |
5. Grafana öffnen: http://localhost:3000 | Dashboard |

**Scraper** (im Ordner `immo_webscraper`, wird im Notebook ausgeführt):
```
node app.js fast     # einmaliger schneller Lauf (nur die erste Seite der Immoseiten)
node app.js full     # einmaliger voller Lauf (Grunddatensatz)
node app.js          # Dauerbetrieb: alle 10 Minuten erste Seite, täglich 03:00-06:00 alle Seiten
```

## Dashboard (Grafana)

- Adresse: http://localhost:3000, Anmeldung `admin` / `admin` (Ansehen geht auch ohne Anmeldung).
- Das Dashboard und die Datenquelle werden beim Start automatisch aus dem Ordner `grafana/` eingerichtet. Es muss nichts von Hand angelegt werden.
- Nach einem neuen Lauf der Notebooks 02 bis 04 in Grafana mit F5 neu laden.
- Änderungen am Dashboard gehen beim Neustart verloren, wenn sie nur in der Oberfläche gemacht werden. Dauerhaft gelten sie in der Datei `grafana/dashboards/wohnungsmarkt.json`.

## Hinweise
- Der Willhaben-Scraper basiert auf dem Open-Source-Projekt `willhaben` von Christian Proschek (ISC-Lizenz), wurde aber für unsere Bedürfnisse umgebaut.
- **Windows:** Spark braucht dort `winutils.exe` und `hadoop.dll`. Sie liegen z. B. in `C:\hadoop\bin`, dazu die Umgebungsvariable `HADOOP_HOME=C:\hadoop` setzen und VS Code neu starten. Die Hadoop-Version muss zu PySpark passen (nachsehen in `.venv\Lib\site-packages\pyspark\jars\hadoop-client-api*`).