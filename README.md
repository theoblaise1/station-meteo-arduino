# Station météo Arduino

Lecture d'un capteur de température et d'humidité DHT11 et affichage des deux
valeurs sur un écran LCD 16×2 piloté en I²C. Projet transversal IoT réalisé en
première année à l'EPSI Lille.

## Matériel

- Une carte Arduino (Uno ou compatible)
- Un capteur DHT11 (broche de données sur D4)
- Un écran LCD 16×2 avec module I²C (adresse `0x27`)
- Câbles de liaison

## Bibliothèques

À installer depuis le gestionnaire de bibliothèques de l'IDE Arduino :

- `LiquidCrystal I2C`
- `DHT sensor library` (Adafruit), qui installe aussi `Adafruit Unified Sensor`

## Câblage

| Composant | Broche Arduino |
|---|---|
| DHT11 — DATA | D4 |
| DHT11 — VCC / GND | 5V / GND |
| LCD I²C — SDA | A4 (Uno) |
| LCD I²C — SCL | A5 (Uno) |
| LCD I²C — VCC / GND | 5V / GND |

Si l'écran reste vide, vérifier l'adresse I²C du module (souvent `0x27` ou
`0x3F`) et ajuster la ligne `LiquidCrystal_I2C lcd(0x27, 16, 2);`.

## Utilisation

1. Ouvrir `station-meteo-arduino.ino` dans l'IDE Arduino.
2. Sélectionner la carte et le port, puis téléverser.
3. L'écran affiche « Initialisation... » puis, toutes les deux secondes, la
   température en degrés Celsius sur la première ligne et l'humidité en
   pourcentage sur la seconde.

## Structure du projet

```
station-meteo-arduino/
├── station-meteo-arduino.ino
├── .gitignore
├── LICENSE
└── README.md
```

## Statut

Terminé. Évolutions possibles : seuils d'alerte, historique sur carte SD,
envoi des mesures en Wi-Fi.

## Contexte

Projet transversal IoT, EPSI Lille, première année (2025-2026).
Sketch finalisé en avril 2026.

## Auteur

Théo Blaise — [portfolio.theoblaise.fr](https://portfolio.theoblaise.fr/)

Licence MIT.
