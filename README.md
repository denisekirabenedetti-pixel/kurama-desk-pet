# Kurama – Desk Pet 🐱🤖

Un piccolo robot da scrivania dall'aspetto di gatto cartoon che reagisce
all'ambiente: muove la testa e le orecchie, cambia espressione sul display
e va a dormire quando si spegne la luce.

## Cosa fa

- **Espressioni**: gli occhi animati sul display OLED passano da felice
  ad arrabbiato a sorpreso
- **Sonno**: quando il sensore di luce rileva il buio, Kurama si addormenta
- **Movimento**: un servo muove la testa, un secondo servo muove le orecchie
- **Rilevamento**: il sensore a ultrasuoni percepisce la tua presenza
  e la testa ti segue
- **Suoni e input**: buzzer per i suoni, pulsante per interagire

## Componenti

| Componente | Funzione |
|---|---|
| ESP32 | Microcontrollore |
| Display OLED (I2C) | Occhi animati |
| 2 × servo | Testa e orecchie |
| Sensore a ultrasuoni HC-SR04 | Distanza / presenza |
| Sensore di luce | Rileva luce accesa/spenta |
| Buzzer | Suoni |
| Pulsante | Interazione manuale |

## Schema dei collegamenti

Il prototipo è simulato su Wokwi: [link al progetto Wokwi(https://wokwi.com/projects/479754172387284993)]

![Schema](docs/schema.png.png)

| Componente | Pin ESP32 |
|---|---|
| OLED SDA / SCL (indirizzo 0x3C) | GPIO 21 / GPIO 22 |
| Servo testa | GPIO 13 |
| Servo orecchie | GPIO 14 |
| HC-SR04 TRIG / ECHO | GPIO 5 / GPIO 18 |
| Sensore di luce | GPIO 34 (ingresso analogico) |
| Buzzer | GPIO 25 |
| Pulsante | GPIO 27 (INPUT_PULLUP, l'altro piedino a GND) |

## Come funziona

| Elemento | Comportamento |
|---|---|
| Orecchie | Ondeggiano lente tra 70° e 110° |
| Testa | Scansiona da 30° a 150°; si ferma se il sensore vede qualcosa a meno di 80 cm e riparte, in senso opposto, quando ti perde |
| Occhi | Ammiccano a intervalli casuali (2,5–6 secondi) |
| Pulsante | Cambia umore in ciclo: neutro, felice, triste, arrabbiato, sorpreso, sonnolento |


## Installazione

1. Installa [Arduino IDE / PlatformIO] e il supporto per ESP32
2. Installa le librerie: [es. Adafruit SSD1306, ESP32Servo]
3. Clona il repository
4. Apri lo sketch e carica il codice sulla scheda

## Prossimi passi

- [ ] Case stampato in 3D, forma rotonda da gatto
- [ ] Versione reale con componenti definitivi
- [ ] Nuovi stati d'animo legati all'ambiente
- [ ] Installa l'Arduino IDE e aggiungi il supporto per ESP32 dal Gestore schede
- [ ]  Installa dal Gestore librerie: **Adafruit SSD1306**, **Adafruit GFX** ed **ESP32Servo**
- [ ] Clona il repository e apri lo sketch
- [ ]  Seleziona la tua scheda ESP32 e carica il codice

## Licenza

[es. MIT]
