
# KARP.me.uk Business Card

An NFC business card for [karp.me.uk](https://karp.me.uk).

![3D render](2026-12-27_17-19-13.png)

## About

KARP is the theater group I'm in with my friends. "Karp" is Polish for carp, which is why there's a big carp on the card. The chip can be rewritten, so you can change the link.

## Design choices

- **Credit card size**, so it fits in a wallet.
- **All the artwork is on the back and all the parts are on the front**, so the components don't get in the way of the images.
- **White on black**
- **A QR code as a backup**

## Schematic

![Schematic](2026-12-27_17-22-13.png)

## Layout

![PCB](pcb-layout.png)

## Bill of Materials

| Designator | Part | Quantity | LCSC part | Cost for 5 cards |
|---|---|---:|---|---:|
| U1 | NT3H2111W0FHKH NFC chip | 1 | C710403 | $2.74 |
| D1 | LED, 0805 | 1 | C2296 | $0.63 |
| R1 | 47 Ω resistor, 0603 | 1 | C114623 | $0.22 |
| C1 | 220 nF capacitor, 0603 | 1 | C21120 | $0.75 |
| PCB | black with white silkscreen at JLCPCB | 1 | – | $2.00 |
| **Total** | | | | **$6.34** |
