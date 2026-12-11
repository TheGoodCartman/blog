---
title: "Er sendet wieder!"
date: "2026-12-11T20:24:00"
categories: [gebraut,gefunden]
---

Wer? [Voyager](https://science.nasa.gov/blogs/voyager/2026/12/10/nasas-voyager-1-sending-data-to-earth-again/)? Ja, die Sonde auch, aber ich meine meinen [Plaato Airlock](/2025/12/15/bye-bye-plaato-airlock/). Vor einem Jahr hat dessen Hersteller die betriebsnotwendige Cloud abgeschaltet und damit die tolle Hardware gebrickt. Und fortan musste ich vier Biere ohne automatische Kontrolle vergären lassen.

Doch letzte Woche bin ich im Hobbybrauer-Forum zufällig auf [AirlockRevival](https://airlock.craftlab.no/) gestoßen. Diese norwegische Seite bietet eine Ersatzcloud für die Plaato-Produkte an, aber die Kudos gehen an [OpenPlaatoKeg](https://github.com/DarkJaeger/open-plaato-keg). Dieses Projekt hat mit KI-Unterstützung das Protokoll des Airlock reverse engineered, mit dem die Hardware sich in der Cloud anmeldet - und auf dieser Basis einen eigenen kleinen Server entwickelt.

Dieser läuft nun als Docker-Container auf meinem NAS und empfängt nach Reset und Rekonfiguration des Airlocks dessen Daten. Jetzt muss ich die Daten nur noch für eine halbwegs ansehnliche Darstellung nach Grafana bekommen...