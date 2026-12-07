# GSM-BASED-HOME-APPLICANCES-CONTROL-SYSTEM-WITH-STATUS-FEEDBACK-USING-LPC229
Control home appliances by SMS using an LPC2129 (ARM7) and a GSM modem.

## Components
- LPC2129 (ARM7)
- GSM modem (SIM800/SIM900)
- 20x4 LCD
- L293D motor driver + DC fan
- 2 LEDs (lights), buzzer
- Reset push button

## SMS Commands
| Command | Action |
|---|---|
| `light1on` / `light1off` | Light 1 ON / OFF |
| `light2on` / `light2off` | Light 2 ON / OFF |
| `fanon` / `fanoff` | Fan ON / OFF |
| `buzzeron` / `buzzeroff` | Buzzer ON / OFF |

Any other text sends back "Invalid Command is received".
Commands must be lowercase with no spaces.

## How It Works
1. The GSM modem receives the SMS.
2. The LPC2129 reads it over UART0.
3. It switches the appliance and shows the status on the LCD.
4. The reset button (external interrupt) turns everything OFF.

## Pin Connections
| Device | Pin |
|---|---|
| GSM modem (UART0) | P0.0, P0.1 |
| LCD | P0.4 - P0.13 |
| Reset button (EINT1) | P0.14 |
| Light 1, Light 2 | P0.17, P0.18 |
| Fan (L293D 1A, 2A) | P0.19, P0.20 |
| Buzzer | P0.21 |

## Usage
1. Replace `+91XXXXXXXXXX` in `main.c` with your phone number.
2. Build in Keil uVision and flash the hex file to the LPC2129.
3. Insert an active SIM card and power on.
4. Wait for the "Gsm Is Ready To receive the commands" SMS, then send a command.

## Files
- `main.c` - main program
- `uart.h` - UART and timer delay functions
- `lcd_driver.h` - LCD driver
- `delay.h` - delay functions
