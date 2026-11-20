<img align="right" width="250" src="https://raw.githubusercontent.com/gematik/gematik.github.io/master/Gematik_Logo_Flag_With_Background.png"/> <br/>

# VSDM 2.0 Implementierungsleitfaden, FHIR-Profile und API

## Disclaimer
Dieses Dokument beschreibt die für die Implementierung des Versicherungsstammdatenmanagements (VSDM) 2.0 erforderlichen Vorgaben. Weitere Vorgaben zur Implementierung der Anteile von PoPP und Zero Trust sind nicht Bestandteil dieses Dokuments. Die Implementierungsvorgaben für PoPP und Zero Trust erfolgt in den jeweiligen Implementierungsleitfäden der Produkttypen.

Die in der Spezifikation VSDM 2.0 [gemSpec_VSDM_2] enthaltenen und in den Steckbrief [gemSST_CS_VSDM_2] ausgeleiteten Anforderungen an Clientsysteme haben informativen Charakter und treffen Festlegungen über diesen Implementierungsleitfaden hinaus. Die Anforderungen dienen zur Unterstützung der Implementierung durch Primärsystemhersteller.

Neben diesem Implementierungsleitfaden stellt die gematik zusätzlich eine OpenAPI-Beschreibung in GitHub zur Verfügung. Diese umfasst zusätzliche Informationen und Hinweise an die PS-Hersteller aus Entwicklersicht.

Dieser Implementierungsleitfaden betrachtet Vorgaben für GKV und PKV.

## Einleitung
Die gematik geht neue Wege und möchte auf diesem Weg die Nutzung der Schnittstellen rund um das VSDM 2.0 vorstellen. Die Beschreibung dieser API ergänzt die normativen Dokumente der gematik sowie die Festlegungen über die VSDM-Profile (inkl. Beispielen) des genutzten FHIR-Standards.

Auf den folgenden Seiten stellt die gematik die Nutzung der Schnittstellen durch die Primärsysteme der Leistungserbringer vor.

## Was ist VSDM 2.0

VSDM steht für „Versichertenstammdatenmanagement“. Es ist ein Teil der Telematikinfrastruktur (TI) im deutschen Gesundheitswesen und dient der Verwaltung und dem Abgleich der Stammdaten von gesetzlich versicherten Personen.
Mit dem Versichertenstammdatenmanagement (VSDM) 2.0 wird die bisherige Verarbeitung von Versichertenstammdaten innerhalb der Telematikinfrastruktur (TI) grundlegend modernisiert. Ziel ist es, die Aktualisierung, Prüfung und Bereitstellung von Stammdaten effizienter, sicherer und flexibler zu gestalten – sowohl für die gesetzliche Krankenversicherung (GKV) als auch für die private Krankenversicherung (PKV).

VSDM 2.0 ist die Weiterentwicklung des bestehenden VSDM 1.0. Während im bisherigen VSDM (Version 1) die Prüfung der Versichertenstammdaten ausschließlich über die elektronische Gesundheitskarte (eGK) erfolgte, erweitert VSDM 2.0 das Verfahren um neue technische Möglichkeiten und standardisierte Schnittstellen. Dadurch wird eine bessere Integration in bestehende Primärsysteme, eine verbesserte Nutzererfahrung sowie eine höhere Prozesssicherheit im Praxis- und Klinikalltag erreicht.

Die Versichertenstammdaten (VSD) werden mit VSDM 2.0 nicht mehr auf der eGK des Versicherten gespeichert und aktualisiert sondern direkt vom Primärsystem (PS) des Leistungserbringers (LE) vom Fachdienst der Krankenkasse bzw. der privaten Krankenversicherung abgerufen und ggf. im PS aktualisiert. Durch die Entkopplung von VSD und eGK können alle Krankenversicherungen (gesetzliche wie private) gemeinschaftlich betrachtet werden.
Während bei VSDM 1.0 in den Anwendungsfällen die Komponenten Konnektor, eHealth Kartenterminals, eGK, SMC-B, Intermediär und schließlich die VSDM-Backend-Dienste des Versicherers zum Einsatz kommen, reduziert VSDM 2.0 die Abhängigkeiten von diesen Komponenten. 
Mit der Initiative TI 2.0 wird die gesamte Infrastruktur modernisiert und auf den neuesten Stand der Sicherheits- und Architekturprinzipien gebracht.

Dieser Implementierungsleitfaden richtet sich an Primärsystemhersteller und beschreibt die technischen, organisatorischen und fachlichen Anforderungen für die Integration der VSDM 2.0-Schnittstellen in Praxisverwaltungssysteme, Krankenhausinformationssysteme und weitere primäre Anwendungssysteme. Dabei werden die unterschiedlichen Rahmenbedingungen und Datenflüsse von GKV und PKV berücksichtigt, um eine einheitliche, standardkonforme Umsetzung sicherzustellen. Neben der Beschreibung der Schnittstellen werden praxisnahe Hinweise zur Implementierung gegeben.

Die Harmonisierung der Verfahren zwischen GKV und PKV ist ein zentrales Ziel von VSDM 2.0. Sie schafft die Grundlage für eine einheitliche Kommunikation und vereinfacht die Integration in unterschiedliche Systemlandschaften. Damit leistet VSDM 2.0 einen wichtigen Beitrag zur digitalen Vernetzung im Gesundheitswesen und bildet eine Voraussetzung für zukünftige Anwendungen der elektronischen Gesundheitskarte und der TI 2.0.

In der TI 2.0 wird der Nachweis des Versorgungskontextes mittels PoPP („Proof-of-Patient-Presence“) von fachlichen Anwendungsfällen entkoppelt. Bei VSDM 2.0  ist dies die Bereitstellung demografischer Daten. Die Versicherer stellen also eine einfache FHIR-REST-API bereit, mit der die Client-Software der Arztpraxis „nur“ zusätzliche Daten anfordert, indem sie ein legitimes PoPP-Token bereitstellt.

Mit VSDM 2.0 werden auch die privaten Krankenversicherer (PKV) die Vorteile der Bereitstellung der Versichertenstammdaten für die Versicherten und die Leistungserbringer nutzen, z.B. Wegfall manueller Datenübernahmen in das Primärsystem und sofortige Übersicht aller vertraglichen Leistungen. Hier finden Sie die relevanten User Stories für die Leistungserbringer in Verbindiung mit privat versicherten Patienten: [Link einfügen]

Im nachfolgend verlinkten Kapitel finden Sie eine Übersicht, in welchem Kontext VSDM, PoPP und Zero Trust zueinander stehen:

[Kontext VSDM/PoPP/ZeroTrust](docs/vsdm_kontext_popp_zt.md)


**Funktionen des VSDM:**
- **Stammdatenabgleich:** Über das VSDM 2.0 werden die Versichertenstammdaten, wie Name, Geburtsdatum, Anschrift, und Versicherungsschutz, bei jedem Arztbesuch online abgerufen und ggf.  aktualisiert.
- **Sicherstellung der Aktualität:** Es soll sichergestellt werden, dass die im Primärsystem gespeicherten Daten stets aktuell sind.
- **Datensicherheit:** Die Daten werden verschlüsselt und sicher über die Telematikinfrastruktur übertragen.

## Anwendungsszenarien
In diesem Kapitel finden Sie eine Beschreibung der Anwendungsszenarien VSDM 2.0 für die relevanten Sektoren des Gesundheitswesens.

[Anwendungsszenarien](docs/vsdm_anwendungsszenarien.md)

## Anwendungsfälle in VSDM 2.0
Im nachfolgend verlinkten Kapitel finden Sie die Übersicht der Anwendungsfälle im Kontext VSDM 2.0.

[Anwendungsfälle](docs/vsdm_anwendungsfaelle.md)

## Abläufe im Primärsystem
Im Rahmen der Anwendungsfälle finden im Primärsystem weitere Abläufe im Zusammenhang mit der Versorgung des Versicherten statt. Hier finden Sie Informationen zu den Abläufen im Primärsystem und Interaktionen des Primärsystems mit dem Nutzer.

[Abläufe](docs/vsdm_ablauf_ps.md)

[Primärsystem-Interaktionen](docs/vsdm_psinteraktionen.md)

## Informationsmodell VSD
Hier geht es zur Informationsseite zum neuen Informationsmodell für VSDM 2.0.

[Informationsmodell](docs/vsdm_informationsmodell.md)

## Prüfziffer
Bei jedem erfolgreich durchgeführten Abruf der VSD wird von Fachdienst VSDM 2.0 auch immer die Prüfziffer übermittelt. Diese wird im Primärsystem gespeichert und kann den Abrechnungsunterlagen beigefügt werden.

Hier finden Sie weitere Informationen zur Prüfziffer für VSDM 2.0.

[Prüfziffer](docs/vsdm_pruefziffer.md) 

## Fehlerbehandlung

Hier geht es zur Informationsseite zum Umgang mit Fehlermeldungen

[Fehlermeldungen](docs/vsdm_errorcodes.md)

Hier geht es zur Informationsseite zu Statuscodes 

[Statuscodes](docs/vsdm_statuscodes.md)


## FHIR Profile VSDM 2.0

In VSDM 1.0 wurde ein proprietäres XML-Datenformat in einer SOAP-Servicekette verwendet. Mit VSDM 2.0 wird der VSD Datensatz in den FHIR-Standard migriert, der im deutschen Gesundheitswesen immer mehr zum Einsatz kommt. Die FHIR-Profile und Beispielressourcen werden im offiziellen [VSDM 2 simplifier project](https://simplifier.net/vsdm2) veröffentlicht.

## Mitgeltende Dokumente
Hier finden Sie eine Übersicht zu den weiterführenden Dokumenten zur Implementierung.

- [Spezifikation VSDM 2.0](https://gemspec.gematik.de/prereleases/Draft_ZeroTrust_VSDM2_24_1/gemSpec_VSDM_2_V1.0.0_CC/)
- [FHIR-Profile VSDM 2.0](https://simplifier.net/vsdm2)
- [Steckbrief Clientsystem-Schnittstelle zum VSDM 2.0](https://gemspec.gematik.de/docs/gemSST/gemSST_CS_VSDM_2)

## Weiterführende Informationen

| Quelle | Herausgeber: Titel |
| :------------- | :------------ |
| gemSpec_PoPP_Service | gematik: Spezifikation Proof of Patient Presence-Service  |
| gemSpec_ZETA | gematik: Spezifikation Zero Trust Access (ZETA) |
| gemGlossar | gematik: Glossar der Telematikinfrastruktur | 


## Branch Modell
In diesem Repository werden Branches verwendet um den Status der Weiterentwicklung und das Review von Änderungen abzubilden.
Folgende Branches werden verwendet

- main (enthält den letzten freigegebenen Stand der Entwicklung; besteht permanent)

- develop (enthält den Stand der fertig entwickelten Features und wird zum Review durch Industriepartner und Gesellschafter verwendet; basiert auf main; nach Freigabe erfolgt ein merge in main und ein Release wird erzeugt; besteht permanent)

- feature/ilf (in feature branches werden neue Features entwickelt (ggf. basierend auf develop); nach Fertigstellung erfolgt ein merge in develop; der feature branch wird nach dem merge gelöscht)

## License

Copyright 2023-2026 gematik GmbH

Apache License, Version 2.0

See the [LICENSE](./LICENSE/LICENSE.md) for the specific language governing permissions and limitations under the License

## Additional Notes and Disclaimer from gematik GmbH

1. Copyright notice: Each published work result is accompanied by an explicit statement of the license conditions for use. These are regularly typical conditions in connection with open source or free software. Programs described/provided/linked here are free software, unless otherwise stated.
2. Permission notice: Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:
    1. The copyright notice (Item 1) and the permission notice (Item 2) shall be included in all copies or substantial portions of the Software.
    2. The software is provided "as is" without warranty of any kind, either express or implied, including, but not limited to, the warranties of fitness for a particular purpose, merchantability, and/or non-infringement. The authors or copyright holders shall not be liable in any manner whatsoever for any damages or other claims arising from, out of or in connection with the software or the use or other dealings with the software, whether in an action of contract, tort, or otherwise.
    3. We take open source license compliance very seriously. We are always striving to achieve compliance at all times and to improve our processes. If you find any issues or have any suggestions or comments, or if you see any other ways in which we can improve, please reach out to: ospo@gematik.de
3. Parts of this software and - in isolated cases - content such as text or images may have been developed using the support of AI tools. They are subject to the same reviews, tests, and security checks as any other contribution. The functionality of the software itself is not based on AI decisions. 


## API Dokumentation VSDM 2.0

Wie oben erwähnt, wird das VSDM 2.0 auf die Verwendung einer RESTful FHIR-API reduziert, die hier dokumentiert ist:

[vsdm2.yaml](./src/openapi/vsdm2.yaml).

Zusätzliche Informationen zu Design-Entscheidungen und Abweichungen vom FHIR-Standard finden Sie hier:

[API Design & FHIR-Konformität](docs/vsdm_api_design.md)



# Kontakt

Gehen Sie zu <https://www.gematik.de> oder <OSPO@gematik.de>
