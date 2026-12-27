# Order-to-Cash: von der Bestellung bis zum Geld, mit n8n

**Eine Shop-Bestellung, die sich selbst abwickelt.** Ein Besucher bestellt E-Bike-Teile bei Halden Bikes, einem erfundenen Shop, und bezahlt mit Demo Pay, einem Zahlungssimulator. Dann übernimmt n8n: Lager reservieren, Rechnung nummerieren und als PDF erstellen, eine Bestätigung von einem kostenlosen KI-Modell entwerfen lassen und das Paket an einen simulierten Versanddienst übergeben. Jeder Schritt erscheint live auf der Zeitleiste der Bestellung. Wer einen Fehler einschaltet, sieht, wie der Workflow damit umgeht.

[🎬 Video ansehen](https://youtu.be/duHKRMka48Q) · [▶ Live-Demo ausprobieren](https://orders.shabbir.pro/?lang=de) · [English version](README.md)

[![Order-to-Cash Demovideo](media/poster-de.jpg)](https://youtu.be/duHKRMka48Q)

> Dieses Repository ist die Fallstudie: was das Produkt kann und wie gut es funktioniert. Die Anwendung selbst ist proprietär und nicht veröffentlicht; **ein Code-Einblick ist im Vorstellungsgespräch möglich.** Halden Bikes, seine Kunden und Adressen sind erfunden; es fließt kein echtes Geld und niemand wird angeschrieben.

---

## Das Problem

Zwischen „Bestellung eingegangen“ und „Geld auf dem Konto“ liegen in einem kleinen Onlineshop ein Dutzend Schritte: Zahlungsbestätigung, Lager, Rechnung, Bestätigungsmail, Versandetikett, Sendungsverfolgung. Meist hängen sie an Plugins, und man hofft. Schickt der Zahlungsanbieter denselben Webhook zweimal, ist ein Artikel im falschen Moment ausverkauft oder geht ein Paket verloren, repariert das jemand von Hand, oft erst nach der Beschwerde des Kunden.

Order-to-Cash zeigt dieselbe Kette als einen sichtbaren, zuverlässigen Workflow:

- **Ereignisse statt Hoffnung.** Zahlungsanbieter und Versanddienst melden sich mit signierten Webhooks. Jedes Ereignis wird geprüft, einmal gespeichert und einmal angewendet: Ein doppelter Webhook ändert nichts, ein verspäteter setzt keine Bestellung zurück.
- **Jeder Fehler hat einen Zweig.** Abgelehnte Karte, fehlgeschlagener 3-D-Secure-Check, ein Artikel nach der Zahlung ausverkauft, ein verspätetes oder verlorenes Paket: Jeder Fall endet in einem festen Zustand, mit Erstattung, wo Geld geflossen ist, und einer entworfenen Entschuldigung für den Kunden.
- **Nichts passiert im Verborgenen.** Die Bestellseite zeigt jeden Schritt, sobald er passiert, auf Deutsch oder Englisch, und das Backoffice zeigt Bestellungen, Umsatz und Lager auf einen Blick.
- **KI, wo sie hilft, aber nie am Steuer.** Ein kostenloses Modell entwirft Bestätigung und Entschuldigung zur Prüfung durch einen Menschen. Ist es ausgelastet, läuft die Bestellung ohne Entwurf weiter; Geld, Lager und Versand hängen nie davon ab.

## Was Besucher tun können

1. Einen Warenkorb aus dem Katalog von Halden Bikes füllen (Preise inklusive 19 % MwSt., nur Testgeld) und eine von drei Beispieladressen wählen.
2. Wahlweise einen Fehler einschalten: ein ausverkaufter Artikel, ein doppelter Zahlungs-Webhook, eine Verspätung oder ein verlorenes Paket.
3. Bei Demo Pay festlegen, was mit der Zahlung passiert: erfolgreich, abgelehnt, nicht gedeckt, oder ein 3-D-Secure-Check, der gelingt oder scheitert.
4. Die Bestellung live verfolgen: Lager reserviert, Rechnung nummeriert, PDF zum Herunterladen, Bestätigung entworfen, Abholung gebucht, Paket abgeholt, unterwegs, zugestellt.
5. Erstattung und Entschuldigungsentwurf sehen, wenn etwas schiefgeht.
6. Das Backoffice öffnen: Bestellungen nach Status, Umsatz in Testgeld (abzüglich Erstattungen), abgefangene Dubletten, Lagerbestand.
7. Ohne Konto: als Gast mit gefülltem Warenkorb starten und zwei Bestellungen aufgeben.

| | |
|---|---|
| ![Startseite](screenshots/01-landing-light.png) | ![Der Shop](screenshots/02-shop-light.png) |
| ![Demo Pay](screenshots/03-pay-light.png) | ![Eine Bestellung, live](screenshots/04-order-dark.png) |
| ![Ein verlorenes Paket, erstattet](screenshots/05-lost-de-dark.png) | ![Backoffice](screenshots/06-back-office-dark.png) |

Weitere Screenshots, hell und dunkel: [`screenshots/`](screenshots/).

## Ergebnisse

| | Ergebnis |
|---|---|
| End-to-End-Test der ganzen Kette | **65 Prüfungen bestanden**: Bestellungen auf Deutsch und Englisch von der Zahlung bis zur Zustellung, jeder Fehlerschalter, wiederholte, verspätete und gefälschte Webhooks |
| Derselbe Webhook zweimal | einmal angewendet; der zweite wird festgehalten und auf der Zeitleiste gezeigt, sonst ändert sich nichts |
| Fehlerfälle (abgelehnt, ausverkauft, verspätet, verloren, ein interner Fehler nach der Zahlung) | jeder endet in einem festen Zustand; wo Geld geflossen ist, wird es automatisch erstattet |
| Missbrauchsgrenzen | pro Besucher pro Minute und Tag, insgesamt pro Tag und Monat, Gäste pro Browser und pro Netz begrenzt, und ein Schalter, der neue Bestellungen pausiert |
| Auf der Live-Seite | eine Testbestellung war nach 36 Sekunden bestätigt und nach 96 vom simulierten Versanddienst zugestellt |
| Sechs Bestellungen im selben Moment | alle in unter zweieinhalb Minuten zugestellt, jede mit Entwurf; kein Absturz, kein Neustart |
| Arbeitsspeicher | n8n läuft mit einer festen Grenze von 256 MB RAM (plus Swap), geteilt mit den anderen Demos, und blieb bei diesem Test darin |
| Laufende Kosten | **0 € im Monat** zusätzlich zu einem vorhandenen Server |

## Sicherheit, Datenschutz und Kosten

- **Keine echten Zahlungen, keine echten Pakete.** Demo Pay und der Versanddienst sind Simulatoren in der Website. Es werden keine Kartendaten abgefragt, es gibt kein Konto bei einem Zahlungsanbieter oder Versanddienst, und es fließt kein Geld.
- **Keine persönlichen Adressen.** Bestellungen gehen an eine von drei erfundenen Beispieladressen; die eigene Adresse wird nie abgefragt.
- **Niemand wird angeschrieben.** Bestätigungen und Entschuldigungen sind deutlich markierte Entwürfe auf der Bestellseite und werden nie verschickt.
- **Eingaben werden geprüft, bevor sie einen Workflow erreichen.** Warenkorb, Adresse und Fehlerschalter kommen aus festen Listen; Preise rechnet der Server aus, nie der Browser.
- **Gefälschte Ereignisse werden abgewiesen.** Webhooks ohne gültige Signatur oder außerhalb ihres Zeitfensters erreichen den Workflow nie.
- **Feste Grenzen statt einer Rechnung:** nur kostenlose KI-Modelle, keine Zahlungskarte bei irgendeinem Anbieter, und Grenzen auf jedem Bestellweg.
- **Durchgehend zweisprachig:** Shop, Zeitleiste, Rechnung und Entwürfe folgen der Sprache des Besuchers.

## Technik (Überblick)

n8n für den Bestell-Workflow, Next.js und TypeScript für den Shop und seine Simulatoren, PostgreSQL, kostenlose KI-Modelle für die Entwürfe; automatisierte Tests für jeden Teil; selbst betrieben auf einem Server neben den anderen Demos.

---

Gebaut von [Shabbir](https://shabbir.pro). Code-Einblick im Vorstellungsgespräch möglich.
