# Read For Me

**Machine à lire multifonction open source pour les personnes aveugles et malvoyantes.**

Read For Me est un assistant vocal sans écran, construit autour d'un Raspberry Pi 5. On le pilote
avec un sélecteur rotatif, un bouton et un petit clavier. Il lit à voix haute des documents
imprimés (caméra, reconnaissance de texte, synthèse vocale) et annonce les mesures d'appareils
de mesure : multimètre, thermomètre, pied à coulisse.

## Les éléments de la suite

| Dépôt | Rôle | État |
|---|---|---|
| [Read_For_Me](https://github.com/read-for-me-suite/Read_For_Me) | Application de la machine à lire (Raspberry Pi 5) : modes, synthèse vocale Piper, hotspot Wi-Fi, décodage du multimètre OWON B16 (Bluetooth BLE) | actif, branche de référence `version-2026.4` |
| [thermometer](https://github.com/read-for-me-suite/thermometer) | Firmware du thermomètre Wi-Fi (ESP32 + capteur DS18B20), interrogé par la machine à lire | actif, version `v2026.4.2` |
| [multimeter](https://github.com/read-for-me-suite/multimeter) | Preuve de concept historique du multimètre OWON B16 ; le code actuel est dans Read_For_Me | historique |
| pied à coulisse | Firmware de l'émetteur radio nRF24 du pied à coulisse | dépôt à créer |

Règle d'organisation : **un dépôt par appareil qui possède son propre firmware**. Un appareil
du commerce (comme le multimètre OWON B16) n'a pas de dépôt : son décodage se trouve dans
Read_For_Me.

## Comment les éléments s'assemblent

- Chaque appareil communique avec la machine à lire selon un **contrat d'interface** décrit
  dans le README des deux dépôts concernés (par exemple, pour le thermomètre :
  `GET http://thermo.local/api` renvoie la température en texte).
- Tous les éléments suivent la même numérotation : **année.trimestre.révision** (`2026.4.x`).
- Le README de [Read_For_Me](https://github.com/read-for-me-suite/Read_For_Me) contient le
  tableau des **versions testées ensemble**.

## Accessibilité

Le projet est conçu pour et avec des utilisateurs de lecteurs d'écran (NVDA). Les documents
sont publiés de préférence en HTML ou Markdown accessibles plutôt qu'en PDF, et les pages web
doivent respecter les règles WCAG du W3C.

## Licence

Les logiciels de la suite sont distribués sous licence **GNU GPL v3**.

## Origine du projet

Projet initié en 2025 par François LB, avec le soutien de Roger P. La version 2025-2026 de
l'application a été développée avec des étudiants de l'IMT. Le thermomètre est issu du projet
ThermoWifi de My Human Kit et de l'IMT (2025).
Les contributeurs figurent dans l'historique de chaque dépôt.
