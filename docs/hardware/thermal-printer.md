# Hardware: Thermal Printer

## How printing works
- Receipt formatting happens client-side in `src/thermalPrint.ts`, which builds a raw ESC/POS byte stream (init, alignment, bold, double-height, cut commands, etc.).
- The bytes are sent to the printer over **Bluetooth SPP** (serial port profile, UUID `00001101-0000-1000-8000-00805f9b34fb`) by a custom Capacitor plugin: `android/app/src/main/java/com/mwpos/app/BluetoothPrinterPlugin.kt`.
- Supported paper widths: **58mm and 80mm**, selectable in-app and persisted to `localStorage`.
- The plugin exposes: list paired devices, connect, disconnect, check connection status, and print — called from the web layer via `src/bluetooth.d.ts`'s typed bridge.
- The full cut command used is `GS V 0x00` (full cut) followed by feed lines, tuned for the printer model this was built against (a GOOJPRT-compatible thermal printer) — the plugin notes that font-select (`ESC M`) is intentionally not used because that model doesn't support it.

## Pairing a new printer
Pairing happens at the **Android OS level**, not inside the app:
1. Android Settings → Bluetooth → pair the printer (usually no PIN, or `0000`/`1234`).
2. Open MW-POS → the printer should now appear in the in-app device list → select and connect.
3. Print a test receipt to confirm.

## Troubleshooting
| Symptom | Likely cause / fix |
|---|---|
| Printer not in the in-app list | Not paired at the Android OS level yet — pair it in Bluetooth settings first, then reopen the app. |
| Connects but prints garbage / wrong characters | Wrong paper-width setting, or a printer model that needs different ESC/POS codes than this GOOJPRT-tuned byte stream — may need adjusting `thermalPrint.ts`. |
| Nothing prints, no error | Printer off, out of paper, or Bluetooth turned off on the tablet. Check all three, then retry — the receipt can be reprinted from the sale detail screen (logged as a reprint). |
| Printer was working, now won't reconnect | Some Android devices forget SPP connections after a while — toggle Bluetooth off/on, or re-pair. |
| Print cuts off mid-receipt | Paper width mismatch (58mm printer set to 80mm in-app, or vice versa) — check Settings. |

Every reprint, whether due to a printer failure or a manual reprint request, requires a manager PIN and is written to the audit log.
