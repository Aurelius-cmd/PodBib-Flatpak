# PodBib für Linux

Dieses Repository stellt signierte Flatpak-Pakete für Linux x86-64 bereit. [Installationsdatei herunterladen](https://github.com/Aurelius-cmd/PodBib-Flatpak/releases/download/install/PodBib.flatpakref)

```sh
flatpak install --user https://raw.githubusercontent.com/Aurelius-cmd/PodBib-Flatpak/main/PodBib.flatpakref
flatpak update de.podbibliothek.player
```

Für ein bereits installiertes Einzelpaket beende PodBib und wechsle einmalig die Paketquelle.

```sh
flatpak remote-add --user --if-not-exists podbib https://raw.githubusercontent.com/Aurelius-cmd/PodBib-Flatpak/main/PodBib.flatpakrepo
flatpak install --user --reinstall podbib de.podbibliothek.player
```

Für eine systemweite Installation verwende `--system` in beiden Befehlen. Einstellungen und Wiedergabeposition bleiben beim normalen Wechsel der Paketquelle erhalten.

GPG-Fingerabdruck `5EEF 9823 2AE3 F3C8 5C37 1138 BB58 FD46 EDAC F036`.
