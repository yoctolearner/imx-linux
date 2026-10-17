# UART2 Loopback Test

This document describes how to perform a UART2 loopback test on the i.MX6ULL board by physically shorting the UART2 TX and RX pins.

## Prerequisites

- i.MX6ULL board
- Serial connection to the board using Minicom
- UART2 TX and RX pins
- Jumper wire to short TX and RX
- `/dev/ttymxc2` available on the Linux system

## UART Configuration

The board uses:

```text
ttymxc0 → Linux console / Minicom
ttymxc2 → UART2 loopback test
```

Verify that `ttymxc2` is available:

```bash
ls -l /dev/ttymxc2
```

You can also verify the UART configuration:

```bash
stty -F /dev/ttymxc2
```

Expected output should contain:

```text
speed 115200 baud
```

## Hardware Connection

Physically short the **UART2 TX and RX pins** together.

```text
             i.MX6ULL
          ┌─────────────┐
          │             │
 UART2 TX ├─────────────┼────┐
          │             │    │
          │             │    │
          │             │    │ Jumper
          │             │    │
 UART2 RX ├─────────────┼────┘
          │             │
          └─────────────┘
```

> **Important:** Make sure you are shorting the TX and RX pins corresponding to `ttymxc2`. Do not short the console UART (`ttymxc0`).

## Software Configuration

Keep the Minicom connection to `ttymxc0` open.

Configure `ttymxc2` with the following settings:

```bash
stty -F /dev/ttymxc2 115200 cs8 -cstopb -parenb -echo
```

The configuration is:

| Parameter | Value |
|---|---|
| Baud rate | 115200 |
| Data bits | 8 |
| Stop bits | 1 |
| Parity | None |
| Echo | Disabled |

## Start the UART Receiver

Start a background process to continuously read data from `ttymxc2`:

```bash
cat /dev/ttymxc2 &
```

The command will return a background process ID, for example:

```text
[1] 605
```

## Transmit Test Data

Send test data through UART2:

```bash
printf 'ABC123' > /dev/ttymxc2
```

Since TX and RX are physically shorted, the transmitted data should be received back.

Expected output:

```text
ABC123
```

You can also test with a longer string:

```bash
printf 'UART2 LOOPBACK TEST\r\n' > /dev/ttymxc2
```

Expected output:

```text
UART2 LOOPBACK TEST
```

## Complete Test

The complete sequence is:

```bash
stty -F /dev/ttymxc2 115200 cs8 -cstopb -parenb -echo

cat /dev/ttymxc2 &

printf 'ABC123' > /dev/ttymxc2
```

Expected result:

```text
ABC123
```

## Test Flow

```text
              Linux Application
                     │
                     ▼
              /dev/ttymxc2
                     │
                     ▼
              UART2 Controller
                ┌────┴────┐
                │         │
               TX         RX
                │         ▲
                │         │
                └─────────┘
                  Shorted
                     │
                     ▼
              cat /dev/ttymxc2
```

## Troubleshooting

If no data is received, verify the following.

### Check UART device

```bash
ls -l /dev/ttymxc2
```

### Check UART configuration

```bash
stty -F /dev/ttymxc2
```

### Check that the receiver is running

```bash
ps | grep '[c]at /dev/ttymxc2'
```

### Check kernel UART detection

```bash
dmesg | grep -i tty
```

Expected output should contain something similar to:

```text
21ec000.serial: ttymxc2 at MMIO 0x21ec000 ... is a IMX
```

### Check pinmux

If the UART device exists but loopback does not work, verify that the **UART2 TX/RX pins are correctly configured in the Linux device tree/pinmux**.

The UART controller being registered as `/dev/ttymxc2` does not by itself guarantee that the correct physical pins are configured for UART TX/RX.

## Result

The UART2 loopback test is successful when data transmitted through:

```text
/dev/ttymxc2
```

is received back through the same UART after physically shorting its TX and RX pins.

**Expected result:**

```text
TX → RX → ABC123 received
```
