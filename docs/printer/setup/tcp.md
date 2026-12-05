# Network / TCP Printing

ESC/POS printers with a Wi-Fi or Ethernet interface can be used directly over the network with the `TCP Printing` printer type. S&D renders the print, opens a plain TCP connection to the printer and sends the raw ESC/POS data, the same data that is used for USB printing.

This works the same way on Windows, Linux, Mac, headless / Docker installations and Android. No printer driver, Windows print spooler, CUPS, manufacturer SDK, USB or Bluetooth connection is needed.

## Requirements

- A network ESC/POS printer that accepts **raw TCP** print jobs. This is often called `RAW`, `Port 9100` or `JetDirect` printing in the printer's manual or status sheet.
- The device running S&D and the printer must be able to reach each other, for example by being in the same (Wi-Fi) network. Guest networks or "client isolation" on the router can block this.
- The IP address (or hostname) of the printer. Most network printers can print a status sheet that shows it, for example by holding the feed button while switching the printer on. A fixed IP address (DHCP reservation in your router) is recommended so the address doesn't change.

Printers that only offer IPP, HTTP or manufacturer specific XML interfaces (for example Epson ePOS-Print) don't work with this printer type.

## Instructions

1. Connect the printer to your network and find out its IP address.
2. Open Sales & Dungeons and go to `Settings`.
3. Set `Type` to `TCP Printing`.
4. Set `Endpoint` to the address of the printer as `host:port`, for example `192.168.1.100:9100`.
5. Set `Width` to the printable width of the printer in dots, for example `576` for most 80mm printers or `384` for most 58mm printers. Check [Tested Printer](/docs/printer/models) for common values.
6. Print something to test the settings.

Example:

```text
Type:     TCP Printing
Endpoint: 192.168.1.100:9100
Width:    576
```

### Endpoint format

The endpoint always contains the host and the port, separated by `:`.

| Endpoint             | Description                                                        |
| -------------------- | ------------------------------------------------------------------ |
| `192.168.1.100:9100` | IPv4 address and port                                              |
| `printer.local:9100` | Hostname and port (only works if your system can resolve the name) |
| `[2001:db8::1]:9100` | IPv6 address in brackets and port                                  |

Port `9100` is the most common port for raw printing, but not every printer uses it. Check the manual or the status sheet of your printer.

Network printers are not detected automatically, so they won't show up on the `Devices` page. This doesn't mean that the printer is not supported. Simply enter the endpoint in the printer settings.

## Security

Raw TCP printing is not encrypted and not password protected. Anybody who can reach the printer on the network can print on it. Only use such printers in trusted networks and never make the printer's port reachable from the internet.

Some printers have settings that disable raw printing or only allow "secure" printing protocols. If raw printing is disabled, S&D can't print to the printer. S&D doesn't change any settings on the printer or your system.

## Troubleshooting

### `could not connect to tcp printer`

- Check that the printer is switched on and connected to the network.
- Check the IP address and port. The IP address can change after a restart if it isn't fixed in your router.
- Make sure the device running S&D is in the same network as the printer (not in a guest network).
- If you used a hostname, try the IP address instead.

### `wrong endpoint syntax`

The endpoint must contain the host and the port, for example `192.168.1.100:9100`. Don't add `http://` or other prefixes. IPv6 addresses must be written in brackets: `[2001:db8::1]:9100`.

### S&D reports success but nothing is printed

A successful print in S&D means that the data was delivered to the printer. It can't detect if the printer actually printed it, for example because it is out of paper or the cover is open. Check the printer and make sure it supports raw ESC/POS printing on the configured port.

### The print is too wide or cut off

The `Width` is probably wrong. Lower the width until the print fits the paper.
