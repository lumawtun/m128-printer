# M128 photo printer

Print any photo on a Phomemo M128 label printer with no manual photo editing and no Phomemo app. `index.html` is a single-file Web Bluetooth page that does this. No build step, no dependencies. Keep it that way.

## Goals, in order

1. Put `index.html` in a public GitHub repo named `m128-printer` and turn on GitHub Pages (branch main, root). Ask before creating the public repo.
2. First real print: the alignment label. Fix position settings from the result.
3. Confirm a photo prints well. Recalibrate if needed.
4. Doom flipbook: grab frames, dither, print one frame per label. Live streaming later.

Do not commit personal photos, the printer's serial number or its Bluetooth address. The repo is public.

## Confirmed on the real printer

- Self-test page: model `M128(Label)`, firmware 1.1.3, Bluetooth mode BLE, advertises as `M128`.
- It speaks **TSPL**. Writing `\r\nSELFTEST\r\n` to 0x2AF1 printed a self-test page.
- Phomemo's battery query `1F 11 08` got no reply on 0x2AF0. Assume the M110 protocol does not apply.
- It does not have characteristic FF02, so Phomymo connects and then fails with "No Characteristics matching UUID 0000ff02".
- BLE services with a writable characteristic:

| Service | Write | Notify |
|---|---|---|
| 0x18F0 (used) | 0x2AF1 | 0x2AF0 |
| 49535343-fe7d-4ae5-8fa9-9fafd205e455 | 49535343-8841-43f4-a8d4-ecbe34729bb3 | 49535343-1e4d-4bd9-ba61-23c647249616 |
| e7810a71-73ae-499d-8c15-faa9aef0c3f2 | bef8d6c9-9c21-4c9e-b632-bd58c1009f9f | same |

- **The page's own print job works** (alignment label printed 29 Dec 2026 from a Windows laptop): connection, 128-byte writes, `SIZE 48 mm`, bitmap polarity and `DIRECTION 0,0` are all right.
- The label covers about 8.9 mm to 48.5 mm of the head, measured from that ruler. The head ends at 48 mm, so the last 0.5 mm on the right cannot print. Default `dx` = 8.5.
- Vertical position repeats well: two labels in a row both printed about 0.8 to 1 mm high. Default `dy` = 0.5 centres the photo in what can be printed. The real gap is about 6 mm; `GAP 5 mm` still lines up, so the gap sensor is doing the work.
- 203 dpi (8 dots per mm). Loaded roll: 40 x 30 mm die-cut labels, so 320 x 240 dots.
- Only one device can hold the connection. Solid blue power light = connected. Close Print Master, nRF Connect and other tabs first.
- Prints black only. The "256 Grayscale" filter in Phomemo's app gave the same result as "Standard".

## Shade calibration

Default heat is 7 (`DENSITY 7`). Measured from one phone photo of the heat test, each patch against the paper beside it, so good to a few percent:

| Dots sent | 5 | 10 | 15 | 20 | 25 | 30 | 35 | 40 | 45 | 50 | 60 | 100 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Printed darkness, heat 7 | 4 | 8 | 14 | 22 | 31 | 39 | 49 | 62 | 77 | 87 | 94 | 100 |

- **Photos confirmed on the real printer** (portrait, 29 Dec 2026). Overall darkness 0 left faces a little pale, 2 looked right, so `dark` defaults to 2. The sender's page uses its own default, so family photos get it too.
- `CAL` in `index.html` holds this curve. It only fits heat 7. If the heat default changes, measure again with the page's shade or heat test.
- Heat 4 still loses light shades. Heat 10 fills in the darks (45% already prints about 90%).
- Heat numbers here do not match the density numbers in Phomemo's app: 2 there prints far darker than `DENSITY 2`.
- `tone()` does auto levels, brightening and local contrast. `dither()` is serpentine Floyd-Steinberg with a little fixed grain.

## Guesses, not yet tested

- Whether continuous paper (`GAP 0 mm,0 mm`) works.

## What is sent for one label

```
\r\nSIZE 48 mm,30 mm\r\nGAP 5 mm,0 mm\r\nDIRECTION 0,0\r\nREFERENCE 0,0\r\nDENSITY 7\r\nCLS\r\n
BITMAP 0,0,48,240,0,<11520 raw bytes>\r\nPRINT 1,1\r\n
```

The bytes start right after the last comma of `BITMAP`.

## Testing

- Web Bluetooth needs https or localhost. On a computer, `python3 -m http.server` and open `http://localhost:8000` in Chrome. On Android, use the GitHub Pages address in Chrome. Brave blocks Web Bluetooth by default.
- From a computer with Bluetooth, Python with `bleak` can also print directly: scan for the name `M128`, write to 0x2AF1. This is the fastest way to iterate, and the base for Doom.
- A cloud session cannot reach the printer. The user has to press print and send a photo of the label.
- Labels are limited (the roll started at 100). Check output in a simulated render before printing, and print one copy at a time.
- Let the head cool between dark prints. A flashing red status light means overheating or out of paper.

## Language and remote printing

- English / Burmese toggle. English text lives in the HTML (`data-t`) and `EN`; Burmese in `MY`. Add both when adding text. The Burmese has not been checked by a native speaker yet.
- "Print from far away": the printer side makes a link ending in `#send=<secret>`. That link opens a sender-only page, in Burmese by default. The secret never goes in the repo.
- The sender dithers the photo, then sends the label (9 byte header + 9600 bytes) as one AES-GCM encrypted MQTT 5 message to every broker in `RELAYS`. Topic and key are both derived from the secret. Messages are retained with a 12 hour expiry and cleared after printing or deleting. Labels go to `<topic>/j/<id>`, print receipts to `<topic>/a/<id>`.
- The brokers are public test brokers (HiveMQ, EMQX): no uptime promise, fine for testing. `Wire` is a small hand-written MQTT client, so there is no library.
- ntfy.sh does not work for this: since 16 December 2026 it rejects messages sent from other websites.
- The printer side must have the page open, connected and receiving. It approves each label unless "Print as they arrive" is on (10 an hour at most).
- To self-host later, run an MQTT 5 broker with WebSockets over TLS and change `RELAYS`.

## Doom notes

- Rated speed is 70 mm/s, so about 2 labels per second at best before Bluetooth time. Each frame is about 11.5 KB.
- Start with a flipbook of 50 to 100 saved frames. Brighten frames, since Doom is dark. Use the same `tone()` and calibration approach.
