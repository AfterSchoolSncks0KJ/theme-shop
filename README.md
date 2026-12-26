# AURA Orbit für Auraservices

Dieses Novinzo-Theme basiert auf [Starter 1.5.7](https://github.com/emergente-labs/novinzo-theme-starter/tree/d322f29). Die Shopoberfläche bleibt englisch, die Einstellungen sind deutsch. Das Theme enthält die Liquid-Vorlagen, Manrope, Inter und JetBrains Mono, das Planetenmotiv und die kompilierte CSS-Datei. Der Produktkatalog kommt aus deinem Shop.

## Aussehen anpassen

Unter **Settings → Theme → Theme settings** können bereits gespeicherte Werte die neuen Standardwerte ersetzen.

- **Branding** verwendet als Akzentfarbe `#ff63ed`. Ohne eigenes Banner erscheint das Orbit-Motiv. Ein hochgeladenes Banner ersetzt den Planeten. Das Theme-Logo hat Vorrang vor dem Shop-Logo. Ohne beide erscheint beim Anzeigenamen „Auraservices“ die AURA-Wortmarke.
- **Startseite** zeigt den Anzeigenamen als Titel, wenn das Titelfeld leer ist. Lass die Begrüßung für die kompakte Ansicht leer. Untertitel und Buttontext sind anpassbar. Die Sternenanimation lässt sich ausschalten und respektiert die Systemeinstellung für reduzierte Bewegung.
- **Bewertung und Verkäufe** übernehmen die bisherigen manuellen Vorgaben 4.89 und 498. Prüfe beide Werte vor dem Veröffentlichen. Ein leeres Feld blendet den Wert aus. Die optionale Kundenzahl kommt von Novinzo.
- Der **Kategoriefilter** erscheint, wenn er eingeschaltet ist und das Kategorien-Plugin Kategorien liefert. Die Auswahl ist als Link teilbar. Für Produktbilder eignet sich das Format 16:9.
- **Links** unterstützt Discord, Telegram, TikTok, Reviews und Support. Verwende vollständige HTTPS-Adressen. Die Links zu den Rechtstexten stehen im Fußbereich, sobald die Inhalte im Shop vorliegen.
- **How it works** und **FAQ** lassen sich einzeln abschalten. Passe die Hinweise zu Lieferung, Zahlung und Rückgabe an. Ein leeres Frage- oder Antwortfeld blendet den jeweiligen Eintrag aus.

## Variantenauswahl

Auf der Produktseite hat jede in Novinzo angelegte Variante eine eigene Zeile mit Preis und Häkchen. Bei mehreren Produktoptionen stehen die verfügbaren Kombinationen direkt in dieser Liste. Der Preis im Kaufbutton folgt der Auswahl und enthält bei Abos den von Novinzo gelieferten Abrechnungszeitraum. Die Symbole richten sich nach dem Variantennamen. Unbekannte Typen erhalten ein Paketsymbol.

Bestände, Warenkorb und Checkout bleiben mit Novinzo verbunden. Die Liste zeigt einen bestätigten Bestand der Auswahl im Kopfbereich und knappe oder vergriffene Varianten direkt in der jeweiligen Zeile. Prüfe bei einem manuellen Update auch die neuen Dateien `assets/orbit-selection.js` und `snippets/variant-symbol.liquid`.

## Warenkorb und Checkout

Warenkorb und Checkout sind standardmäßig dunkel und verwenden das Orbit-Motiv sowie die eingestellte Akzentfarbe. Unter **Settings → Theme → Theme settings → Branding → Dunkler Checkout** kannst du für den Checkout wieder helle Flächen wählen. Der Warenkorb bleibt dabei dunkel. Ein Klick auf das Logo oder „Back to shop“ führt zurück zum Shop.

Die Regeln in `assets/input.css` verwenden die [Gestaltungsmöglichkeiten der Novinzo-Storefront](https://documentation.novinzo.com/docs/storefront). Novinzo empfiehlt helle Flächen für die dunklen Symbole. Im dunklen Checkout liegen die Symbole der Zahlungsarten auf kleinen hellen Flächen. Eingebettete Formulare von Zahlungsanbietern können eigene Farben verwenden. Das Banner steht in `templates/checkout.liquid`. Anmeldung, Bestellungen und Abos behalten ihr bisheriges Layout.

Novinzo verwaltet weiterhin das Checkout-Formular, die Warenkorbzeilen, die Zahlungsarten und die Preisberechnung. Das Theme erfasst keine zusätzlichen Kundendaten.

Prüfe in der echten Shopvorschau auch den leeren und den gefüllten Warenkorb, das Ändern der Menge, den direkten Kauf, alle aktivierten Zahlungsarten, Pflichtfelder und Fehlermeldungen. Die lokale Vorschau bildet die gehosteten Elemente mit Beispieldaten nach.

## Lokaler Build

Verwende Node.js ab Version 20 im Theme-Ordner. Bearbeite die Styles in `assets/input.css`. Der Build erzeugt `assets/theme.css`.

```sh
npm ci
npm run build
```

## Shopvorschau und Veröffentlichung

Die Dateien liegen direkt im Stammverzeichnis des Themes. Behalte beim Übertragen in ein eigenes Repository dessen bestehende Deployment-Konfiguration bei. Das Paket enthält keinen GitHub-Workflow. Ein Push in einen bereits für automatische Veröffentlichung eingerichteten Branch kann deinen Live-Shop ändern.

Für eine Vorschau mit deinen echten Shopdaten kannst du die Novinzo-CLI verwenden. Sie benötigt deinen Shopzugang und überträgt das Theme an Novinzo.

```sh
npx @emergente-labs/theme-cli dev
```

Prüfe in der Shopvorschau Banner, Links, Kategorien, Bestände, Varianten, Warenkorb, Anmeldung und Checkout. Die Verfügbarkeit erscheint auf der Produktseite erst nach der Bestandsmeldung von Novinzo. Ohne Listenpreis führt „View options“ zur Produktseite. Halte den Vorschau-Link vertraulich.

## Lizenzen

Für den Starter gilt `LICENSE`. Die Schriftlizenzen stehen in `OFL.txt` und `OFL-Manrope.txt`.
