# GSM Based Home Appliance Control System: Documentation

## 1. Abstract
This project controls home appliances remotely through SMS. A GSM modem receives a text message, an LPC2129 (ARM7) microcontroller decodes the command and switches the selected appliance, and a 20x4 LCD displays the live status. A push button gives an instant "all off" function through an external interrupt.

## 2. Objectives
- Control appliances from any place that has mobile network coverage
- Show the status of every appliance on an LCD
- Reject invalid commands and alert the user by SMS
- Provide a hardware switch to turn everything off at once

## 3. Components
| Component | Purpose |
|---|---|
| LPC2129 (ARM7) | Main controller |
| GSM modem (SIM800/SIM900) | Receives and sends SMS |
| 20x4 LCD | Displays appliance status |
| L293D motor driver | Drives the DC fan |
| DC fan | Appliance 3 |
| 2 LEDs | Light 1 and Light 2 |
| Buzzer | Appliance 4 |
| Push button | Emergency "all off" (EINT1) |
| Power supply | 5V logic, separate motor supply |


## 4. Pin Connections
| Device | Pin |
|---|---|
| GSM modem (UART0 TX/RX) | P0.0, P0.1 |
| LCD data and control | P0.4 to P0.13 |
| Reset button (EINT1) | P0.14 |
| Light 1, Light 2 | P0.17, P0.18 (active low) |
| Fan (L293D 1A, 2A) | P0.19, P0.20 |
| Buzzer | P0.21 (active low) |

### Fan control (L293D)
| 1A | 2A | Fan |
|---|---|---|
| 0 | 1 | ON |
| 1 | 1 | OFF |
| 0 | 0 | OFF |
| 1 | 0 | Reverse |

## 5. SMS Commands
| Command | Action |
|---|---|
| `light1on` / `light1off` | Light 1 ON / OFF |
| `light2on` / `light2off` | Light 2 ON / OFF |
| `fanon` / `fanoff` | Fan ON / OFF |
| `buzzeron` / `buzzeroff` | Buzzer ON / OFF |

Commands must be lowercase with no spaces. Any other text sends back "Invalid Command is received".

## 6. Working
1. **Start-up:** GPIO, UART0 (9600 baud), LCD and the external interrupt are initialised. All appliances start OFF.
2. **GSM setup:** the controller sends these AT commands:
   - `AT` checks the modem
   - `AT+CMGF=1` selects SMS text mode
   - `AT+CNMI=2,2,0,0,0` sends new SMS straight to the UART
3. **Ready message:** an SMS "Gsm Is Ready To receive the commands" is sent to the owner.
4. **Command handling:** the program reads the `+CMT` header and the message body from the UART and compares the text with the known commands using `strcmp`.
5. **Action:** the matching appliance is switched and the LCD line is updated. An unknown command triggers the invalid-command SMS.
6. **Emergency off:** pressing the button raises the EINT1 interrupt. The ISR turns all appliances OFF and refreshes the LCD.


## 7. Software
- Language: Embedded C
- IDE: Keil uVision
- Flash tool: Flash Magic
- Files:
  - `main.c` is the main program
  - `uart.h` has the UART driver and timer delays
  - `lcd_driver.h` is the LCD driver
  - `delay.h` has the delay functions

## Authur Name
 **KANMANI P** 
