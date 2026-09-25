# Messdaten der Bachelorarbeit

Datengrundlage und Auswertungsskripte zu Kapitel 6 „Ergebnisse und Evaluation“ der Bachelorarbeit.

[Datenpaket herunterladen](bachelorarbeit-messdaten-2026-09-25.zip)

Enthält Messreihen, Testkorpora und Auswertungsskripte einschließlich E3-HAW,
E5ext und E8. Mock-Daten, Piloten und vollständige Sitzungslogs sind ausgeschlossen.

ZIP entpacken und mit Python 3.10+ ausführen (keine Zusatzpakete nötig):

```sh
python reproduce.py
```

Die Auswertungen stehen anschließend unter `reproduced/`. Ein LLM-Zugang ist
nicht erforderlich. Die 27 Ankerprüfungen sowie die E3-, E5ext- und
E8-Auswertungen wurden erfolgreich ausgeführt.

Dateien und Prüfsummen: [MANIFEST.json](MANIFEST.json).
Weitere Hinweise und die aegish-Lizenz liegen im ZIP.
