# SOIMONBOARD

Soimonboard is a custom RP2040-based devboard in a Pico form factor. It's got all the basic parts of a Pi Pico, plus a cool color!
<img width="486" height="840" alt="Screenshot 2026-12-17 184002" src="https://github.com/user-attachments/assets/eb24497b-aec9-426f-8c82-93de91ce675a" />

# Design & Inspo
The inspo for this came from some past designs I've built. After constantly buying Pi Picos off amazon (which are like crazy expensive), I thought, why not just build it? The main purpose of this is to serve as a low-cost devboard design, which I can use in further projects to mitigate costs.
For that reason, I also made the board in a Pi Picos form factor, so it can fit on any standard devboard.

# PCB
Soimonboard is pretty simple. It's got a 12MHz crystal oscillator (4 pads), a 128mb flash, a RP2040, a bunch of capacitors and resistors (min 0402), and a 4 pin test pad, alongside the 2 20 pin GPIO pins. The PCB has two layers, the top one being for signals and a bottom GND plane, to minimize signal interference. 
<img width="683" height="323" alt="Screenshot 2026-12-03 192021" src="https://github.com/user-attachments/assets/d1322bbe-3236-45e5-8628-874495498b45" />
<img width="131" height="303" alt="Screenshot 2026-12-03 192011" src="https://github.com/user-attachments/assets/95a800dc-c852-461f-9e5f-2414f1794dde" />
<img width="146" height="314" alt="Screenshot 2026-12-03 192006" src="https://github.com/user-attachments/assets/e509b1d5-68f5-4c4a-b968-4835706cb685" />

# ASSEMBLY
The whole board comes finished from JLCPCB with no modifications, and economic PCBA, so no assembly is required.

# BOM
| Part | Type | Quantity | Unit Price (USD) | Line Total (USD) | Link | Vendor | Funding | Notes |
|---|---|---:|---:|---:|---|---|---|---|
| JLCPCB PCB & Assembly | PCB | 1 | $56.45 | $56.45 | [JLCPCB Cart](https://cart.jlcpcb.com/shopcart/cart) | | Grant | From Gerbers, LeadFree HASL |
| JLCPCB Shipping | Shipping | 1 | $1.50 | $1.50 | [JLCPCB Cart](https://cart.jlcpcb.com/shopcart/cart) | | Grant | Global Standard Direct |
| JLCPCB Coupon | Part | 1 | $0.00 | $0.00 | [JLCPCB Cart](https://cart.jlcpcb.com/shopcart/cart) | | Grant | $9 JLCPCB Coupon |
| **Total** | | | | **$57.95** | | | | |

