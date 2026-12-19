# Claude ohne Abo nutzen: Was es pro Anfrage kostet, ob Claude Code ohne Pro läuft und welche Wege ohne Kreditkarte gehen

Ja, Claude ohne Abo zu nutzen funktioniert. Weder Pro für 20 $, Max für 100 $ noch Ultra für 200 $ im Monat sind Voraussetzung, weder zum Chatten noch für Claude Code im Terminal. Drei Wege laufen aktuell: die offizielle Anthropic Console mit vorausbezahltem Guthaben, unabhängige Pay-per-Query- und Gateway-Dienste sowie Chat-Angebote, die ganz ohne Claude-Konto auskommen. Eine Grenze bleibt: Der kostenlose claude.ai-Plan enthält Claude Code nicht, und dafür existiert kein Workaround.

Gratis ist das meiste davon trotzdem nicht. Ohne Abo zahlst du pro Nutzung statt einer Pauschale, und die entscheidende Frage ist, was eine Anfrage bei deinem Nutzungsverhalten tatsächlich kostet.

> **Für Eilige:** Gelegentliche Nutzung ist ohne Abo fast immer billiger als die Monatspauschale. Der offizielle Weg führt über die Anthropic Console, braucht aber eine Kreditkarte. Wer ohne Karte und ohne Registrierung starten will, nutzt einen Pay-per-Query-Dienst wie PayPerQ: Aufladung ab 10 US-Cent per Krypto oder Kreditkarte, laut Anbieter im Schnitt rund 2 Cent pro Anfrage, und über den Einladungslink gibt es 5 % Rabatt auf Open-Source-Modelle in der API. 👉 [PayPerQ ab 10 Cent aufladen](https://ppq.ai/invite/febae3ed)

## Wege, Claude ohne Abo zu nutzen: der Überblick

| Weg | Konto nötig? | Bezahlung | Claude Code ohne Abo? |
| --- | --- | --- | --- |
| claude.ai Free | Ja, inkl. SMS-Verifizierung | kostenlos, mit Limits | Nein |
| Anthropic Console (Pay-as-you-go) | Console-Konto | nur Kredit-/Debitkarte | Ja |
| Pay-per-Query / LLM-Gateway | nein (Claude-seitig) | Prepaid, je nach Anbieter auch Krypto | Ja |
| Bedrock, Google Cloud, Foundry | Cloud-Konto | Cloud-Abrechnung | Ja |

Wer nur chatten will, kommt mit dem Gratisplan oder kontolosen Angeboten aus. Sobald Claude Code dazukommen soll, bleiben die Console, ein Gateway oder der Weg über einen Cloud-Anbieter. Die Unterschiede stecken im Detail, deshalb schauen wir uns die wichtigsten zwei genau an.

## Der offizielle Weg: die Anthropic Console mit Prepaid-Guthaben

Die Console ist die Entwicklerplattform hinter claude.ai. Dort registrierst du dich, kaufst vorausbezahltes Nutzungsguthaben und legst gegebenenfalls einen API-Schlüssel an. Das Guthaben deckt die API, den Playground und Claude Code ab, und seit Claude Code v2.1.242 reicht sogar eine reine Console-Anmeldung ohne eigenen Schlüssel. Eine Monatsgebühr gibt es nicht, abgerechnet wird pro Token.

Neue Konten starten mit einem kleinen Startguthaben. Anthropic nennt selbst nur „a small amount of Free Credits" ohne Zahl, mehrere unabhängige Anleitungen berichten übereinstimmend von rund 5 $. Die wichtige Einschränkung: Dieses Startguthaben verfällt nach 14 Tagen. Behandle es als Test, nicht als Reserve. Gekauftes Guthaben gilt ein Jahr, und optional lässt sich ein Auto-Reload einschalten, das Guthaben also automatisch nachfüllen. Abgerechnet wird nur für erfolgreiche Aufrufe, aber eine Anfrage, die mitten im Vorgang abbricht, wird dennoch berechnet.

Beim Bezahlen ist Anthropic restriktiv: Nur Kredit- und Debitkarten werden akzeptiert, PayPal und Venmo nicht, Rechnungen nur über den Vertrieb. Das ist einer der Hauptgründe, warum unabhängige Dienste mit Krypto- und Wallet-Zahlung überhaupt eine Existenzberechtigung haben.

Ein Hinweis für alle, die ältere Artikel lesen: Seit dem 30. Oktober 2026 heißt der Plan für 100 $ einfach Max (vorher Max 5x) und der für 200 $ Ultra (vorher Max 20x). Die Preise blieben gleich, viele Vergleichsseiten verwenden aber weiterhin die alten Namen. Bestätigte Ultra-Konten fallen außerdem nicht unter das rollierende 5-Stunden-Limit.

## PayPerQ: Claude pro Anfrage, ohne Abo und ohne Registrierung

PayPerQ (ppq.ai) ist ein Pay-per-Query-Dienst mit hunderten Modellen von Anthropic, OpenAI, Google Gemini, Mistral und weiteren Anbietern. Die Web-App läuft im Browser ohne Konto, Unterhaltungen werden laut Anbieter standardmäßig nur lokal auf deinem Gerät gespeichert, und der Zugriff ist auch über Tor oder VPN möglich.

| Nutzungsweg | Was du bekommst | Bezahlung | Typische Kosten | Start |
| --- | --- | --- | --- | --- |
| Web-App | Chat, Bild- und Video-Generierung, Modellwechsel per Klick, kein Konto nötig | Krypto oder Kreditkarte, Aufladung ab 10 US-Cent | laut Anbieter rund 2 Cent pro Anfrage | [PayPerQ ohne Registrierung testen](https://ppq.ai/invite/febae3ed) |
| API | OpenAI-kompatible Schnittstelle für eigene Tools und Agents | dito | pro Token, modellabhängig | [API-Key mit Einladungsrabatt erstellen](https://ppq.ai/invite/febae3ed) |
| Whisper Desktop | Diktier-App für macOS, Windows und Linux, nutzt den PPQ-API-Key | dito | laut Anbieter im Schnitt 2,50 $/Monat | [Whisper-App ansehen](https://ppq.ai/invite/febae3ed) |

Die Kostenrechnung ist simpel: Laut Anbieter gibt ein durchschnittlicher Nutzer rund 2 Cent pro Anfrage aus und im Web-App-Durchschnitt etwa 4 $ im Monat. Kleine Fragen kosten weniger, lange Antworten und Bild- oder Videogenerierung mehr. Bezahlt wird per Kryptowährung (unter anderem Bitcoin, Monero und Litecoin) oder per Kreditkarte.

Zwei Details stechen hervor. Seit März 2026 gibt es Private AI Models, die in Trusted Execution Environments laufen und deren Prompts Ende-zu-Ende im Browser verschlüsselt werden, sodass laut Anbieter nicht einmal PayPerQ sie mitlesen kann. Und AutoClaw wählt auf Wunsch automatisch ein passendes Modell für den jeweiligen Prompt aus und senkt die Kosten laut Anbieter um bis zu 70 %.

Über die API läufst du mit einem Schlüssel (Präfix ppq_), tauschst in bestehenden Anwendungen Endpunkt und Key aus und zahlst pro Token. Die Schnittstelle ist OpenAI-kompatibel, weswegen tausende bestehende Tools ohne Umbau funktionieren. Über Einladungslinks bekommen neue Nutzer 5 % Rabatt auf Open-Source-Modelle in der API. 👉 [PayPerQ mit Einladungsrabatt nutzen](https://ppq.ai/invite/febae3ed)

Für Claude Code gilt eine Eigenheit. Die CLI erwartet offiziell einen Endpunkt im Anthropic-Format und liest dafür die Variable ANTHROPIC_BASE_URL aus; spezialisierte Gateways wie QCode (Aufladung ab 5 $, Nutzungspläne ab 4 $ für 7 Tage) oder OmniaKey (reines Prepaid) sind genau dafür gebaut. PayPerQ dokumentiert auf seinem Blog seit Januar 2026 ebenfalls eine Claude-Code-Anbindung über den PPQ-API-Key. Prüfe die aktuelle Anleitung, bevor du Zeit ins Setup steckst, denn Details an solchen Schnittstellen ändern sich gelegentlich.

## Was Claude ohne Abo pro Token kostet

Für die direkte Abrechnung über die Console gelten die Anthropic-Listenpreise (USD je Million Tokens, Stand Ende Oktober 2026; auf Diensten von Drittanbietern gelten eigene Preise):

| Modell | Eingabe | Cache lesen | Ausgabe | 100K rein, 20K raus |
| --- | --- | --- | --- | --- |
| Claude Haiku 5.5 | 0,10 $ | 0,01 $ | 0,50 $ | 0,02 $ |
| Claude Sonnet 5.5 | 2 $ | 0,10 $ | 10 $ | 0,40 $ |
| Claude Opus 5.5 | 4 $ | 0,20 $ | 20 $ | 0,80 $ |
| Claude Fable 5.1 | 10 $ | 0,25 $ | 50 $ | 2,00 $ |

Ein großer Teil der Rechnung fällt wesentlich niedriger aus, als diese Tabelle vermuten lässt. Prompt Caching liest wiederkehrenden Kontext zum Bruchteil des Preises: Bei Sonnet 5.5 kostet ein gecachter Input-Token 0,10 $ statt 2 $ pro Million, und verschiedene Auswertungen kommen zum Ergebnis, dass Caching rund drei Viertel der Rechnung einspart. Umgekehrt multipliziert alles, was den Cache bricht, die Kosten: Repository-Wechsel, ständige Neustarts und Modellwechsel mitten in der Sitzung.

Wann lohnt sich das 20-$-Pro-Abo? Bei täglicher, stetiger Nutzung fast immer. Pro enthält mindestens das Fünffache der Gratisnutzung pro 5-Stunden-Fenster, und Claude Chat, Cowork und Claude Code teilen sich dieses Kontingent. Die Token-Abrechnung gewinnt, wenn du in Schüben arbeitest, die Ausgaben an echte Anfragen gekoppelt sein sollen, mehrere Tools ein gemeinsames Prepaid-Guthaben teilen oder für CI-Server wiederrufbare Schlüssel brauchst. Eine Testphase für Pro oder Max gibt es übrigens nicht.

## Fallstricke bei der Einrichtung

1. **Umgebungsvariablen schlagen das Abonnement.** Das Claude Help Center schreibt wörtlich: „Claude Code prioritizes environment variable API keys over authenticated subscriptions". Hast du einen API-Schlüssel gesetzt, wirst du pro Token abgerechnet, selbst während du mit Pro eingeloggt bist. Die aktive Methode zeigt dir der Befehl /status an.
2. **Die /logout-Falle.** Wer sich früher einmal mit einem Anthropic-Konto in Claude Code angemeldet hat, sollte vor dem Wechsel auf einen API-Schlüssel in der CLI /logout ausführen, die Sitzung beenden und neu starten. Eine zwischengespeicherte Anmeldung übersteuert sonst die Variablen und äußert sich als kryptischer „model-not-found"-Fehler.
3. **Leere Schlüssel explizit setzen.** Bei manchen Drittanbietern (dokumentiert ist das Muster für OpenRouter) muss ANTHROPIC_API_KEY ausdrücklich leer bleiben, sonst versucht Claude Code weiterhin, Anthropic direkt zu erreichen.
4. **Reihenfolge der Anmeldedaten.** ANTHROPIC_AUTH_TOKEN hat Vorrang vor ANTHROPIC_API_KEY und vor gespeicherten Abonnement-Anmeldedaten. Ein korrekt konfiguriertes Gateway hängt dann nicht mehr von einem Claude-Abo ab.
5. **Claude Code im Browser läuft nicht über lokale Variablen.** Die gehostete Variante authentifiziert sich über Abonnement-Anmeldedaten und braucht dafür doch ein Abo. Die environment-variable-Routen gelten für die lokale CLI.

## Claude ganz ohne Konto: die Gratis-Optionen

Der kostenlose claude.ai-Plan wurde 2026 aufgewertet: Standardmodell ist seit dem 1. Juli Claude Sonnet 5, dazu kommen Websuche, Datei-Uploads, Projects und Artifacts, die früher hinter der Bezahlwand lagen. Das Kontingent läuft in einem rollierenden 5-Stunden-Fenster, berichtet werden etwa 30 bis 100 Nachrichten pro Tag, und Werbung gibt es keine. Registrieren musst du dich trotzdem, und das geht nur mit echter Handynummer: ein sechsstelliger SMS-Code, VoIP- und Google-Voice-Nummern sowie Festnetz werden abgelehnt, eine Nummer deckt höchstens drei Konten ab, und wer unter 18 ist oder dafür gehalten wird, muss über Yoti oder Persona das Alter nachweisen.

Wer gar kein Konto will, fährt mit Duck.ai am besten. Der Chat von DuckDuckGo bietet Claude Haiku 5.5 kostenlos und ohne Anmeldung an, als eines von sechs Gratismodellen neben Mistral Small 4, GPT-6 Luna, GPT-5.4 mini, gpt-oss-120b und Gemma 4 31B. Deine IP-Adresse wird entfernt, bevor die Anfrage beim Modell-Anbieter landet, Chats werden standardmäßig weder gespeichert noch zum Training verwendet. Die Verträge von DuckDuckGo verlangen die sofortige Löschung (Zero Data Retention), mit Ausnahmen: Anthropic darf einen Chat bis zu eine Stunde für das Prompt Caching im Kurzzeitspeicher halten, und gesetzliche oder Missbrauchsfälle bleiben erlaubt. Ein Tageslimit gibt es; Duck-Abonnenten schalten zusätzlich Sonnet 5.5 (Plus) und Opus 5.5 (Pro) frei.

Fello AI umgeht die Claude-Registrierung über eine native App für Mac, iPhone und iPad, die ohne Claude-Konto und ohne Telefonprüfung läuft (Gratisversion oder 11,99 €/Monat). Poe braucht ein Poe-Konto und bietet kostenlose und bezahlte Pläne. Finger weg von Seiten, die „Claude kostenlos ohne Login" versprechen und nicht von Anthropic betrieben werden: Für das, was diese Seiten mit deinen Nachrichten machen, gilt kein Datenschutzversprechen von Anthropic.

## Welcher Weg für wen passt

- **Nur gelegentlich chatten, ohne Kontospuren:** Duck.ai, kostenlos mit Tageslimit.
- **Chatten und Modelle mischen, anonym bezahlbar:** die PayPerQ-Web-App, Aufladung ab 10 US-Cent, im Schnitt rund 2 Cent pro Anfrage.
- **Claude Code in Schüben nutzen:** Prepaid in der Console (mit Karte) oder ein Gateway; PayPerQ passt, wenn Krypto-Zahlung und viele Modelle in einem Guthaben zählen.
- **Täglich stundenlang coden:** Pro für 20 $ ist fast immer günstiger als Token-Abrechnung.
- **Unternehmen mit Cloud-Vertrag:** Bedrock, Google Cloud oder Foundry.

Vor dem Start noch zwei Punkte prüfen. Alle Preise laufen in US-Dollar, und die Modellpreise der Drittanbieter stehen auf deren jeweiligen Modellseiten, maßgeblich ist die Kassenseite. Das Console-Startguthaben verfällt nach 14 Tagen, plane es also als Test. 👉 [PayPerQ starten und selbst ausprobieren](https://ppq.ai/invite/febae3ed)
