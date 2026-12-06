# Paketescanner – Legacy-Prototyp

**Status: nicht die aktive TRAKUNA-App und keine freigegebene Produktquelle.**

Dieses Repository enthält einen frühen Kotlin-/Compose-Paketscanner-Prototyp. Die aktuelle Default-Branch-Struktur enthält eine einzelne `MainActivity.kt` und einen GitHub-Actions-Workflow, der beim Build wesentliche Gradle-Projektdateien dynamisch erzeugt. Das ist keine vollständige, reproduzierbare Android-Projektstruktur.

## Verbindliche TRAKUNA-Quellen

- **Aktive Android-App:** [mouzzlii/Fuck – TRAKUNA](https://github.com/mouzzlii/Fuck)
- **Kanonische Integrationsarchitektur und Carrier-Verträge:** [mouzzlii/multi-carrier-gateway](https://github.com/mouzzlii/multi-carrier-gateway)

Neue Scanner-, Paketshop-, Rollen-, Einstellungs- und Druckfunktionen werden ausschließlich in TRAKUNA entwickelt. Carrier-Profile, Adapterverträge und Integrationsfreigaben werden ausschließlich im Gateway gepflegt.

## Historische Grenzen dieses Prototyps

- Carrier-Zuordnungen anhand einfacher Präfix- oder Längenregeln sind nicht für operative Paketshop-Entscheidungen freigegeben.
- Eine manuelle Eingabe bzw. das Öffnen einer externen Tracking-Seite ist keine bestätigte Carrier-Integration oder Paketannahme.
- Eine vollständige Paketshop-Vorgangsverwaltung, sichere Mehrbenutzerarchitektur und Ein-Drucker-Integration sind hier nicht nachgewiesen.
- Build-Konfigurationen, Quellcode, Tests und Sicherheitsregeln dürfen nicht als TRAKUNA-Produktstand behandelt werden.

## Weiterentwicklung und Erhalt

- Keine neuen Funktionen, Releases oder parallelen Scanner-Implementierungen in diesem Repository.
- Historische Codes dürfen nur nach gezielter Prüfung, Tests und Sicherheitsvergleich in TRAKUNA übernommen werden.
- Repository, Branches und Historie bleiben als Referenz erhalten; keine stillschweigende Löschung.

## Rights and confidentiality

See [PROPRIETARY-NOTICE.md](PROPRIETARY-NOTICE.md) for the bilingual rights notice, third-party materials disclaimer, and rules for confidential information. Do not place unpublished invention details, customer data, passwords, API keys, or private signing keys in this repository.
