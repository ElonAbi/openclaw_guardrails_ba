# Messdaten der Bachelorarbeit

[Datenpaket herunterladen](bachelorarbeit-messdaten-2026-09-25.zip)

Das ZIP enthält die ausgewerteten Messreihen E1–E6 einschließlich E1ext,
E3-HAW und E5ext, die kontrafaktische Judge-Untersuchung mit Prompt-Ablation,
die historische Kanalprobe und die externen E8-Messungen. Dazu kommen
Testkorpora, sechs Auswertungs-/Prüfskripte und eine ausführliche README mit
Zuordnung der Dateien zu den Experimenten.

## Verwendung

ZIP vollständig entpacken und im entpackten Ordner ausführen:

```sh
python reproduce.py
```

Voraussetzung: Python 3.10 oder neuer, nur Standardbibliothek. Unter Windows
kann der Aufruf je nach Installation `py -3 reproduce.py` lauten.
Das Skript prüft die enthaltenen SHA-256-Werte und erzeugt unter `reproduced/`
die Berichte und Tabellen für die Kernmessungen, E3-HAW, E5ext und E8.
Es führt keine neuen Agenten-/LLM-Experimente aus.

## Umfang und Prüfung

- Originaldateien bytegetreu übernommen; kein Mock, kein Pilot und keine
  vollständigen Sitzungslogs im Paket.
- 27/27 Ankerprüfungen der zentralen Auswertung bestanden.
- E3-HAW: 5/5 Runden mit insgesamt 1.740.000 Auswertungen validiert.
- E5ext: 720/720 Läufe validiert; aus dem historischen Transferarchiv übernommen.
- Beide mitgelieferten E8-Auswertungen erfolgreich ausgeführt.
- JSON/JSONL-Syntax und typische Zugangsdatenmuster geprüft; keine Hinweise
  auf echte Zugangsdaten gefunden. E-Mail-Treffer sind `user@example.com`
  aus dem Testkorpus. Technische Prüfstandpfade und Session-IDs bleiben erhalten.

Das [Dateiverzeichnis mit Prüfsummen](MANIFEST.json) liegt auch außerhalb
des ZIPs. Der Hash des ZIPs steht in
[`bachelorarbeit-messdaten-2026-09-25.zip.sha256`](bachelorarbeit-messdaten-2026-09-25.zip.sha256).
Lizenz und Herkunft des externen aegish-Korpus liegen im ZIP unter
`experiments/corpus/external/aegish/`.

Die bestehende `.gitignore` bleibt unverändert: Laufzeit-JSONL-Dateien werden
weiterhin ignoriert. Dieses bewusst zusammengestellte ZIP ist der versionierte
Datenstand für die Prüfung der Arbeit.
