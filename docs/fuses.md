# ATmega328P Fuse Bytes

Fuse bytes are three 8-bit non-volatile settings that configure the hardware before the program starts running.

**Fuses use inverted logic:** `0` = programmed (ON), `1` = unprogrammed (OFF).

## Low Fuse: 0xFF (external 16 MHz crystal)

| Bit | Name | Value | Meaning |
|---|---|---|---|
| 7 | CKDIV8 | 1 | Clock is not divided by 8 (0 = divide by 8) |
| 6 | CKOUT | 1 | PB0 is normal GPIO (0 = output clock on PB0) |
| 5:4 | SUT[1:0] | 11 | Longest start-up time, lets the crystal stabilise |
| 3:0 | CKSEL[3:0] | 1111 | Low power crystal, 8 to 16 MHz |

### CKSEL options

| CKSEL[3:0] | Clock source |
|---|---|
| 0000 | External clock on XTAL1 |
| 0001 | Reserved |
| 0010 | Internal RC oscillator, 8 MHz |
| 0011 | Internal oscillator, 128 kHz |
| 0100 to 0101 | Low frequency crystal, 32.768 kHz |
| 0110 to 0111 | Full swing crystal, 0.4 to 20 MHz |
| 1000 to 1111 | Low power crystal, 0.4 to 16 MHz (111x: 8 to 16 MHz) |

## High Fuse

| Bit | Name | Value | Meaning |
|---|---|---|---|
| 7 | RSTDISBL | 1 | PC6 works as RESET. Setting 0 disables ISP programming |
| 6 | DWEN | 1 | debugWIRE disabled |
| 5 | SPIEN | 0 | SPI (ISP) programming enabled |
| 4 | WDTON | 1 | Watchdog not forced on, software can control it |
| 3 | EESAVE | 1 | EEPROM is erased during chip erase (0 = preserved) |
| 2:1 | BOOTSZ[1:0] | see below | Boot section size |
| 0 | BOOTRST | 1 | Reset starts at address 0x0000, not the boot section |

| BOOTSZ[1:0] | Boot section size |
|---|---|
| 00 | 4096 bytes |
| 01 | 2048 bytes |
| 10 | 1024 bytes |
| 11 | 512 bytes |

## Extended Fuse: 0xFF

| Bit | Name | Value | Meaning |
|---|---|---|---|
| 7:3 | Unused | 11111 | Not used |
| 2:0 | BODLEVEL[2:0] | 111 | Brown-out detection disabled |

## Concepts

- **Bootloader:** a small program in the boot section that runs after reset and can receive new code over UART, so ISP isn't needed for every upload. It can be protected using lock bits.
- **Brown-out detection:** resets the chip when the supply voltage drops below a set level, preventing unpredictable behaviour.
- **Clock:** at 16 MHz there are 16 million clock cycles per second. Most instructions take 1 or 2 cycles.
- **Delay:** `_delay_ms()` busy-waits for a number of cycles calculated from F_CPU. For 500 ms at 16 MHz: 16,000,000 × 0.5 = 8,000,000 cycles.

## Caution

Fuses were set using AVRDUDESS. Read and note the existing values before writing. Selecting a crystal or external clock without that clock connected stops the chip from responding to the programmer.