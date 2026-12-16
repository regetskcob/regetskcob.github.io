---
title: "⚡️ | Busclear: Busmonitor und Diagnose für KNX"
date: "2026-12-16T09:00:00+01:00"
summary: "Aus einem kleinen Gruppenmonitor für das iPad ist in zwei Monaten Busclear geworden: ein Diagnosewerkzeug für den KNX-Bus mit ETS-Projekt, KNX Secure und Gesundheitscheck, als Add-on für Home Assistant, als Selbstbau-Box mit Raspberry Pi und als App für iPhone, iPad, Mac, Android und Linux, komplett lokal."
description: "Busclear ist ein Busmonitor und Diagnosewerkzeug für KNX: als kostenloses Home-Assistant-Add-on, als Raspberry-Pi-Box zum Selbstbauen und als App für iPhone, iPad, Mac, Android und Linux. Es zeigt jedes Telegramm live, liest ETS-Projekte samt KNX Secure ein und prüft die Anlage. Entstanden mit Flutter und Claude Code."
# Entwurf: wird nirgends gebaut oder angezeigt (lokal mit hugo server -D schon).
# Vor dem Veröffentlichen: Sind die Apps im App Store und bei Google Play, die
# Store-Links im Abschnitt "Wo es Busclear gibt" eintragen und die Beta-Sätze
# anpassen, dann "draft" entfernen und das Datum setzen.
draft: true
cover: ./cover.jpg
coverAI: true
coverAlt: "KI-generierte Grafik: Eine Busleitung mit drei angeschlossenen Geräten, darunter ein rostrotes Rechtecksignal als Telegramm, rechts ein Smartphone mit einem Verlaufsdiagramm und kleinen Wertekarten, verbunden über eine gepunktete Linie"
tags: ["Smarthome", "Softwareentwicklung"]
---

Seit wir in unser Haus mit KNX eingezogen sind, will ich immer wieder kurz wissen, was gerade auf dem Bus passiert. Welcher Taster hat gesendet, antwortet der Heizungsaktor noch, warum fährt der Rollladen nicht? Die ETS kann das, aber dafür muss der Windows-Rechner hochfahren. Also habe ich mir im Oktober eine App gebaut, die genau das auf dem iPad zeigt. Zwei Monate später heißt sie [Busclear][1] und ist ziemlich erwachsen geworden.

## Klein angefangen

Der erste Wunsch war bescheiden: ein minimalistischer KNX-Client mit Flutter, die IP-Adresse des Gateways eingeben und dann den Gruppenmonitor sehen. Gebaut habe ich die App zusammen mit Claude Code, so wie zuvor schon die Wartung dieses Blogs, über die ich [hier](/blog/wie-claude-die-wartung-meines-blogs-vereinfacht/) geschrieben habe.

Nach vier Tagen stand eine App mit eigener KNXnet/IP-Implementierung, ohne zusätzliche KNX-Bibliothek. Danach hat sich das Tempo kaum verlangsamt: Version 1.0 erschien am 14. Oktober, Anfang Dezember war es die 1.15, dazwischen liegen über 50 Versionen. Jede davon war eine kurze Iteration: ausprobieren, sagen, was stört, und kurz darauf die nächste Version testen. Seit November ist daraus ein richtiges Produkt geworden, mit eigener [Website][1], Beta-Programm und einem Fahrplan, über den ihr abstimmen könnt.

## Warum Busclear?

Angefangen hat alles unter dem Namen „KNX Monitor“. Der war allerdings mehrfach vergeben, und „KNX“ vorne im Namen ist markenrechtlich keine gute Idee. Seit dem 8. November heißt das Produkt deshalb Busclear, mit dem Untertitel „Busmonitor für KNX“. Technisch hat sich dadurch nichts geändert, wer schon installiert hatte, bekam einfach ein Update.

## Die Übersicht

Nach dem Verbinden zeigt Busclear für jede Gruppenadresse den letzten Wert als Karte mit Mini-Verlauf. Die Karten sind nach Räumen und Funktionen aus dem ETS-Projekt sortiert, also Helligkeit, Wetter, Energie oder Ventile. Was man oft braucht, lässt sich oben anheften, Diagramme mit bis zu acht Adressen speichert man je Anlage.

{{< hz-device src="uebersicht-ipad.jpg" device="ipad" width="640" alt="Die Übersicht auf dem iPad mit Busaktivität der letzten 60 Sekunden, einem Hinweis auf eine Auffälligkeit der Woche und Karten für Alarme, Helligkeit und Wetter, links die Werkzeuge im Expertenmodus" caption="Die Übersicht auf dem iPad, hier mit dem Demo-Haus" >}}

Damit die Namen stimmen, liest die App das ETS-Projekt ein, als `.knxproj` bis ETS6, auch mit Passwort, oder als CSV-Export der Gruppenadressen. Übernommen werden Namen, Datenpunkttypen mit Einheiten, Geräte mit Raum und die Verknüpfungen der Kommunikationsobjekte. Aus 1/2/3 wird so „Wohnzimmer Decke Licht – Ein“. Das Passwort des Projekts speichert die App nicht.

Wer kein ETS-Projekt hat, etwa weil der Elektriker es nicht herausgibt, kann die Anlage auch anlernen: Taster drücken, benennen, fertig. Ohne Expertenmodus zeigt die Live-Liste jedes Telegramm dann als Satz statt als Hex-Kolonne.

## Live, Objekte und Details

Neben der Übersicht gibt es zwei weitere Blickwinkel auf denselben Bus:

- **Live** listet jedes Telegramm mit Absender, Ziel, Wert und Zeitstempel und markiert Auffälligkeiten, etwa Wiederholungen oder eine Datenlänge, die nicht zum Datenpunkttyp passt
- **Objekte** fasst Befehle und Rückmeldungen zu Räumen und Objekten zusammen, Aktoren erscheinen als Hutschienengeräte mit Kanal-LEDs
- **Details** zeigen den Verlauf einer Adresse, erlauben das Lesen und Schreiben eines Werts und verraten, wer gesendet hat

{{< hz-device src="live-ipad.jpg" device="ipad" width="640" alt="Live-Telegramme auf dem iPad mit Absender, Ziel, Name und Wert" caption="Live: jedes Telegramm mit Absender, Ziel und Wert" >}}

{{< devices >}}
{{< hz-device src="objekte-ipad.jpg" device="ipad" width="340" alt="Die Objektansicht auf dem iPad: Gruppenadressen nach Räumen, Befehle und Rückmeldungen zusammen" caption="Objekte nach Räumen" >}}
{{< hz-device src="details-ipad.jpg" device="ipad" width="340" alt="Die Detailspalte auf dem iPad mit Verlauf einer Gruppenadresse und Schaltflächen zum Schreiben eines Werts" caption="Details mit Verlauf" >}}
{{< /devices >}}

Spannend für die Fehlersuche ist die **Ursachenkette**: Zu jedem Telegramm zeigt sie Auslöser und Reaktionen, und „Wer hat geschaltet?“ listet jedes Schalten einer Adresse nach Auslöser, auf Wunsch nur nachts. Die Frage, warum um drei Uhr morgens das Licht im Flur anging, lässt sich damit endlich beantworten.

## Gesundheit und Inbetriebnahme

Zwei Werkzeuge gehen über einen reinen Monitor hinaus. Die **Gesundheit** liest bekannte Status-Adressen und meldet, wer neu schweigt. Dazu prüft sie, ob zyklische Sender noch regelmäßig senden, ob Messwerte plausibel sind und ob Länge und Wert zum Datenpunkttyp passen. Eine Ampel mit Wochenbericht fasst das für alle zusammen, die nicht jeden Tag hineinschauen wollen. Das Ergebnis gibt es auch als PDF.

Die **Inbetriebnahme** ist eine Checkliste aller Status- und Rückmeldeadressen. Die App liest sie nacheinander, Antworten werden automatisch abgehakt. Was keine Antwort liefert oder vor Ort geprüft werden muss, bewertet man von Hand, mit Notiz. Am Ende steht ein PDF-Protokoll mit Unterschriftsfeld. Für die Abnahme gibt es außerdem das Durchklingeln mit Klangquittung: Jeder Tastendruck im Haus macht auf dem Handy einen Ton, man muss also nicht auf den Bildschirm sehen, während man durch die Räume geht.

{{< devices >}}
{{< hz-device src="gesundheit-android.jpg" device="android" width="260" alt="Die Gesundheit auf Android: stumme Adressen, falsche Datentypen und Wiederholungen auf einen Blick" caption="Gesundheit auf Android" >}}
{{< hz-device src="inbetriebnahme-android.jpg" device="android" width="260" alt="Die Inbetriebnahme-Checkliste auf Android mit automatisch abgehakten Status-Adressen" caption="Inbetriebnahme-Checkliste" >}}
{{< /devices >}}

## Werkzeuge für Profis

Ohne Expertenmodus bleibt die App schlank: die Werte, die Telegramme und eine Prüfung der Anlage. Ein Schalter, und die ganze Werkstatt ist da:

- Busmonitor mit Rohframes, Quittungen und Buslast
- Senden wie im ETS-Gruppenmonitor, verzögert und zyklisch
- Geräte im Programmiermodus finden, physikalische Adressen prüfen, Linien scannen
- Topologie mit Linien, Kopplern, Tunneln und Hop-Count
- Eine Kommunikationskarte, die zeigt, wer mit wem spricht
- Abgleich von Busverkehr und ETS-Projekt, dazu ein Vergleich von altem und neuem ETS-Stand
- Trigger-Aufnahmen für sporadische Fehler, die bei einem Wert oder einer Störung starten
- Ein Szenen-Inspektor, der zeigt, was jede Szene wirklich auslöst und wie schnell

Die Topologie verbindet das ETS-Projekt mit dem beobachteten Verkehr. Das Gateway sieht seine eigene Linie und nur das, was Koppler aus anderen Linien weiterleiten. Am Hop-Count lässt sich ablesen, über wie viele Koppler ein Telegramm kam, und für Adressen mit Geräten in mehreren Linien zeigt die App, welche Linien senden und welche zuhören.

{{< devices >}}
{{< hz-device src="topologie-ipad.jpg" device="ipad" width="440" alt="Die Topologie auf dem iPad mit Linien, Kopplern, Tunneln und linienübergreifenden Adressen" caption="Topologie auf dem iPad" >}}
{{< hz-device src="kommunikationskarte-iphone.jpg" device="iphone" width="200" alt="Die Kommunikationskarte auf dem iPhone: wer an eine Gruppenadresse sendet und wer zuhört" caption="Kommunikationskarte" >}}
{{< /devices >}}

## KNX Secure und Routing

Im Oktober stand an dieser Stelle noch, was fehlt. Beides ist inzwischen da: Busclear verbindet sich per Tunnel über UDP oder TCP, per Routing über Multicast ohne belegten Tunnelplatz und mit KNX IP Secure. Mit dem Keyring aus der ETS liest die App auch Data-Secure-Telegramme im Klartext.

## Auch in Home Assistant

Bei uns zu Hause läuft Busclear vor allem als Add-on in Home Assistant und erscheint dort in der Seitenleiste. Es nutzt auf Wunsch die Verbindung der KNX-Integration mit, statt einen eigenen Tunnel am Gateway zu belegen, und zeichnet rund um die Uhr auf, auch ohne offenen Browser. Über eine eigene Integration in HACS oder per MQTT erscheint Busclear als Gerät mit Entitäten: Busverbindung, Telegramme pro Minute, Buslast, offene Alarme und Verfügbarkeit.

Für Automationen liefert das Add-on Ereignisse, wenn ein Wächter anschlägt, ein Rauchmelder auslöst oder die Busverbindung weg ist. Verstummt eine Gruppenadresse, die sonst regelmäßig sendet, meldet die Integration das unter Reparaturen. Dazu kommen fertige Blueprints und eine eigene Dashboard-Karte für Diagramme. Das Add-on ist kostenlos, mit allen Werkzeugen, und bleibt es auch.

## Die Busclear Box

Nicht jede Anlage hat ein Home Assistant, und auf der Baustelle schon gar nicht. Dafür gibt es die **Busclear Box**, eine Lösung zum Selbstbauen: Ein Image macht einen Raspberry Pi 4 oder 5 zu einem Telegramm-Schreiber, der rund um die Uhr jedes Telegramm mitschreibt und ein eigenes WLAN aufspannt. Eingerichtet wird sie mit der App, per QR-Code vom Aufkleber auf dem Gehäuse. Ohne Home Assistant und ohne Internet, die Uhr stellt sie nach dem Handy oder dem KNX-Zeitgeber.

Statt über ein IP-Gateway kann die Box mit dem Aufsteckmodul kBerry auch direkt an der Buslinie mithören. Zum Testen lief eine davon bei uns in der Garage direkt an der zweiten Linie, zusammen mit einem zweiten Messpunkt am X1. Das passende Gehäuse habe ich selbst konstruiert und gedruckt, die Dateien liegen zum Nachdrucken bereit.

## Lokal und offen

Busclear braucht kein Konto, keine Cloud und kein Tracking. Die App spricht nur mit dem Gateway und der Box im eigenen Netzwerk, Projekt, Telegramme und Schlüssel bleiben auf dem Gerät, im Home Assistant oder auf der Box. Die Apps verschlüsseln ihre Dateien, auf Wunsch gibt es eine App-Sperre mit Face ID oder Fingerabdruck.

Anfangs war der Code geschlossen. Nach Rückmeldungen aus dem KNX-User-Forum liegt er seit November [offen auf GitHub][2], unter GPLv3. Offen ist alles, was Einsteiger und Fortgeschrittene brauchen. Die KNX-Implementierung selbst gibt es als eigenes Paket `knx` auf [pub.dev][3], für alle, die in Dart oder Flutter selbst etwas mit KNX bauen wollen.

Wer keine Anlage zur Hand hat, kann alles im Demo-Modus mit einem erfundenen Musterhaus ausprobieren. Aus diesem Modus stammen auch alle Bilder in diesem Beitrag.

{{< hz-device src="uebersicht-mac.jpg" device="laptop" width="680" alt="Die Übersicht der Mac-App mit Karten für Alarme, Helligkeit und Wetter aus dem Demo-Haus" caption="Busclear auf dem Mac" >}}

## Wo es Busclear gibt

- **Home Assistant:** als Add-on, kostenlos, installiert in zwei Minuten über ein eigenes [Add-on-Repository][4]
- **Linux:** als Download, ebenfalls kostenlos
- **Busclear Box:** Image und Anleitung für den eigenen Raspberry Pi auf der [Website][5]
- **iPhone, iPad und Mac:** als offene Beta über [TestFlight][8]
- **Android:** als offene Beta über Google Play, erst der [Google-Gruppe][9] beitreten, dann [am Test teilnehmen][10]
- **Windows:** kommt als Download

Die Apps für iPhone, iPad, Mac und Android laufen gerade als [offene Beta][6] mit allen Funktionen. Danach folgen sie in den Stores. Für die Apps wird es dann drei Stufen geben: Free für den Blick auf die eigene Anlage, Plus mit Langzeitverlauf, Diagrammen und Wächtern und Pro mit den Werkzeugen für Inbetriebnahme und Diagnose. Wer jetzt in der Beta mitmacht, bekommt zum Start 90 Tage Pro geschenkt. Add-on, Linux und Box bleiben kostenlos.

## Wie es weitergeht

Was als Nächstes kommt, steht im [Fahrplan][7], die Reihenfolge bestimmen eure Stimmen auf GitHub. Gerade arbeite ich an den Store-Versionen und an der Windows-App. Danach warten unter anderem DALI über KNX, KNX RF und ein ioBroker-Adapter. Also gerne ausprobieren, abstimmen und schreiben, was fehlt.

[1]: https://busclear.de/
[2]: https://github.com/regetskcob/KNX-Monitor-Code
[3]: https://pub.dev/packages/knx
[4]: https://busclear.de/addon/
[5]: https://busclear.de/box/
[6]: https://busclear.de/beta/
[7]: https://busclear.de/changelog/
[8]: https://testflight.apple.com/join/fsM3ufJK
[9]: https://groups.google.com/g/knx-monitor-beta
[10]: https://play.google.com/apps/testing/de.kalkar_it.knxmonitor
