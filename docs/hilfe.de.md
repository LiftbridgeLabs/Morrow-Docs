# Hilfe zu Morrow

Die App gibt es auf Deutsch. Die ausführlichen Anleitungen sind derzeit auf Englisch; die häufigsten Fragen sind unten auf Deutsch beantwortet. Bei allem anderen hilft dir der Support gern, auch auf Deutsch: **support@liftbridgelabs.app**.

## Anleitungen (Englisch)

- [Getting started](https://morrowplayer.com/docs/getting-started): Morrow installieren und den ersten Server hinzufügen
- [BookOrbit on iPhone, iPad, CarPlay and Apple TV](https://morrowplayer.com/docs/bookorbit-setup), [Audiobookshelf on iPhone, iPad, CarPlay and Apple TV](https://morrowplayer.com/docs/audiobookshelf-setup), [Grimmory on iPhone, iPad, CarPlay and Apple TV](https://morrowplayer.com/docs/grimmory-setup): die Einrichtung für deinen Server
- [Troubleshooting](https://morrowplayer.com/docs/troubleshooting): wenn eine Verbindung, Wiedergabe oder ein Download nicht klappt
- [FAQ](https://morrowplayer.com/docs/faq): alle Fragen und Antworten
- [Server compatibility](https://morrowplayer.com/docs/server-compatibility): was jedes Server-Update an Morrow ändert

## Häufige Fragen

### Ist Morrow ein Hörbuch-Server?

Nein. Morrow ist ein Player, der sich mit einem BookOrbit-, Audiobookshelf- oder Grimmory-Server verbindet, den du bereits betreibst. Morrow enthält, hostet oder verkauft keine Hörbücher.

### Kann ich mehr als einen Server verbinden?

Die kostenlose Version verbindet einen Server. Morrow Unlock hebt diese Grenze auf, sodass du mehrere hinzufügen und auf Home zwischen ihnen wechseln kannst. Jeder Server bleibt dabei völlig eigenständig: Morrow führt nichts zwischen ihnen zusammen und synchronisiert nichts, auch wenn dasselbe Hörbuch auf mehreren liegt.

### Was ist kostenlos, und was bringt Morrow Unlock?

Die kostenlose Version ist ein vollständiger Player: Wiedergabe mit Kapiteln, einstellbarem Tempo und Schlaftimer, CarPlay, das Widget, die Steuerung im Sperrbildschirm, die Warteschlange mit automatischem Weiterspielen, ein verbundener Server und bis zu drei geladene Bücher.

Morrow Unlock ist ein einmaliger Kauf (einzeln oder für die Familie) mit unbegrenzten Downloads, automatischem Laden des nächsten Buchs der Warteschlange, Akzentfarben und beliebig vielen Servern. Es gibt kein Abo.

### Funktioniert Morrow offline?

Ja, auf zwei Wegen:

- **Downloads**: Der Download-Knopf auf der Detailseite eines Buchs (oder in der Wiedergabe) speichert das ganze Buch auf dem Gerät, bis du es entfernst. Ein vollständig geladenes Buch spielt ohne Verbindung zum Server, auch im Flugmodus.
- **Wiedergabe-Cache**: Während ein Buch gestreamt wird, kann Morrow es automatisch auf dem Gerät speichern, damit es beim nächsten Mal sofort startet. Das Limit legst du in den Einstellungen fest.

Über Mobilfunk wird standardmäßig nichts geladen; in den Einstellungen gibt es dafür einen eigenen Schalter.

### Was wird zwischen meinen Geräten synchronisiert?

**Deine Stelle im Buch überall**, weil der Fortschritt auf deinem eigenen Server gespeichert wird: iPhone, iPad, Apple TV, Android und der Web-Player deines Servers sehen dieselbe Position.

**Alles andere nur innerhalb einer Plattform.** Die Liste „Als Nächstes“, aus „Weiterhören“ weggewischte Bücher, zuletzt gespielte Titel, das Tempo pro Buch, die Anordnung der Regale und der Hörverlauf werden über deine private iCloud-Datenbank zwischen iPhone, iPad und Apple TV synchronisiert, wenn du „Server und ‚Als Nächstes‘ synchronisieren“ einschaltest. Alles ist Ende-zu-Ende verschlüsselt.

### Zählt mein Hören in der Statistik von BookOrbit?

Ja, ab BookOrbit 3.2.0. Morrow sendet jede Hörsitzung an BookOrbit, sobald du aufhörst zu hören. Deine Statistiken, Serien und das Leseprotokoll jedes Buchs in BookOrbit enthalten dann auch, was du in Morrow hörst. Als Quelle steht dort „iOS app“.

Deinen Hörverlauf von vor Morrow 1.10.1 kannst du nachträglich senden: Öffne die **Einstellungen**, wähle deinen BookOrbit-Server und tippe unter **Hörverlauf** auf **Bisherigen Hörverlauf an BookOrbit senden**.

- Gesendet werden die Sitzungen, die Morrow auf diesem Gerät gespeichert hat, bis zu den letzten 20 pro Buch.
- Sie zählen als Hörzeit, ohne Position, deshalb ändert sich der Status eines Buchs dabei nie.
- Jede Sitzung wird nur einmal gezählt, egal wie oft du tippst.
- Hast du ein Buch auf diesem Gerät auch mit einem anderen Konto oder Server gehört, hält Morrow diese Sitzungen zurück und fragt vorher. Ältere Sitzungen speichern nicht, zu welchem Konto sie gehören, deshalb zählen sie nach dem Senden alle als Hörzeit dieses Kontos.

### Unterstützt Morrow CarPlay?

Ja: Home, Sammlungen, die ganze Bibliothek von A bis Z, Offline-Downloads, Serverwechsel und die Steuerung unter „Jetzt läuft“. Unter **Einstellungen > CarPlay** legst du auf dem iPhone fest, ob dein aktuelles Buch beim Verbinden startet, welcher Tab zuerst erscheint, wie die Bibliothek sortiert ist und welche Regale im Auto zu sehen sind.

### Mein Server liegt hinter Cloudflare oder einem anderen Proxy, der einen Header verlangt

Öffne den Server in den **Einstellungen**, scrolle zu **Erweitert** und füge die Header hinzu, die dein Proxy erwartet. Die Vorlage **Cloudflare Access** trägt `CF-Access-Client-Id` und `CF-Access-Client-Secret` mit einem Tipp ein; füge dort die Werte deines Cloudflare-Service-Tokens ein.

### Kann ich Morrow außerhalb meines Heimnetzes nutzen?

Ja, sofern dein Server sicher von deinem Gerät aus erreichbar ist. Empfohlen ist HTTPS über einen korrekt eingerichteten Reverse-Proxy.

### Was ändert ein Server-Update an Morrow?

Ein Server-Update kann ändern, was Apps dürfen. Was jedes Update für Morrow bedeutet, steht laufend aktualisiert auf Englisch unter [Server compatibility](https://morrowplayer.com/docs/server-compatibility). Wenn dort etwas für eine Serverversion als betroffen steht, kannst du mit dem Update deines Servers warten, bis das passende Morrow-Update da ist.

Das Wichtigste zu BookOrbit 3.13.0 (erschienen am 16. Dezember 2026): Morrow 1.15.1 für iPhone und iPad zeigt in der Statistik unter dem Namen deines Servers wieder alle Zeilen. In älteren Versionen fehlen dort „Autoren“, „Reihen“ und „Top-Autor“. Die Lösung für Apple TV und Android ist unterwegs. Wiedergabe, Fortschritt, Lesezeichen, Downloads, deine Bibliothek und Morrows eigene Hörstatistik sind nicht betroffen.

Das Wichtigste zu BookOrbit 3.7.0 (erschienen am 8. November 2026): Diese Version erlaubt einige Serverfunktionen nur noch BookOrbits eigener iPhone-App. Dafür nutzt BookOrbit App Attest, eine Apple-Funktion, mit der ein Server prüfen kann, ob eine Anfrage wirklich von einer bestimmten App kommt. BookOrbit akzeptiert diese Prüfung nur von der eigenen App, und keine Servereinstellung lässt andere Apps zu.

- Wiedergabe, Fortschritt, Lesezeichen, Downloads, deine Bibliothek, die Suche und Weiterhören funktionieren wie bisher.
- Smart Scopes, in den Sammlungen und in CarPlay: Morrow 1.13.1 für iPhone und iPad lädt sie mit 3.7.0, und ein Scope mit mehr als 50 Büchern zeigt jetzt alle. Auf Android gilt das ab Build 31. Ältere Versionen können sie nicht laden.
- BookOrbits Serie in der Statistik, also die Zeilen „Serie auf diesem Server“ und „Längste Serie“ unter dem Namen deines Servers: sind mit Morrow 1.14 für iPhone und iPad, 1.5 für Apple TV und Build 31 für Android wieder da. Ältere Versionen zeigen sie mit 3.7.0 nicht. Morrows eigene Hörstatistik, die auf deinen Geräten gezählt wird, ist nicht betroffen.
- Zusammengeführte Bücher: Mit 3.7.0 lassen sich doppelte Exemplare eines Buchs zu einem zusammenführen. Ein zusammengeführtes Exemplar spielt weiter, und sein Fortschritt landet beim Buch, in das es zusammengeführt wurde. Noch folgt Morrow der Zusammenführung nicht überall: Ein geladenes Exemplar kann als „nicht mehr auf deinem Server“ erscheinen, und ein zusammengeführtes Exemplar verschwindet aus „Als Nächstes“. Eine Lösung ist geplant.

### Wo melde ich einen Fehler?

Am einfachsten per E-Mail an **support@liftbridgelabs.app**, gern mit einer Diagnosedatei: **Einstellungen > Über > Diagnose per E-Mail**. Sie enthält keine Titel, Adressen oder Kontodaten. Du kannst Fehler auch im [Fehlerformular](https://github.com/LiftbridgeLabs/Morrow-Docs/issues/new?template=bug-report.yml) auf GitHub melden (auf Englisch).

## Datenschutz

Die [Datenschutzerklärung auf Deutsch](https://liftbridgelabs.app/products/morrow/privacy/de).
