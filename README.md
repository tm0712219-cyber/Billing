# TollFlow POS

The user wants to build a toll booth billing web app: "i am going to create the billing software as in this printer", "as per this same printer words i need", "add customize in timing and amount like editable option".

## Locked

The builder must strictly follow the exact wording, structure, rates, and layout from the user's uploaded receipt and tariff chart:

1. Official Tariff Categories & Rates (Dilawarpur Toll Plaza - NH61):
   - Category 1: CAR / JEEP / VAN / LMV — Base: Rs. 55 | UPI (1.25x): Rs. 68.75
   - Category 2: LCV / LGV / MINI BUS — Base: Rs. 85 | UPI (1.25x): Rs. 106.25
   - Category 3: BUS / TRUCK — Base: Rs. 180 | UPI (1.25x): Rs. 225.00
   - Category 4: 3 AXLE — Base: Rs. 195 | UPI (1.25x): Rs. 243.75
   - Category 5: HCM / EME / MAV  — Base: Rs. 285 | UPI (1.25x): Rs. 356.25
   - Category 6: OVERSIZED  — Base: Rs. 345 | UPI (1.25x): Rs. 431.25

2. Exact Thermal Receipt Text & Formatting (58mm/80mm thermal slip):
   - Organization: National Highways Authority of India
   - Concessionaire: M/S Laxmi Auto
   - Stretch: Km 615.000 to 668.600 on New NH61
   - Plaza: Dilawarpur Toll Plaza
   - Separator: Dashed line
   - Ticket No. : Unique sequence starting at IDFUCD26112026182748; existing ticket IDs remain unchanged
   - Booth & Operator No: [Booth] & [Operator ID] (default 1 & 1004)
   - Date & Time : [YYYY-MM-DD HH:mm:ss]
   - Valid Till : [YYYY-MM-DD HH:mm:ss]
   - Vehicle No. : [Entered registration plate]
   - Type of Vehicle : [Selected category name]
   - Type of Journey : Single / Return / Monthly
   - Mode of Payment : UPI / Cash / FASTag
   - Fee : Rs. [Amount]
   - Overload section:
     Only for overloaded vehicle:
     Standard wt.of vehicle : [weight] Kg.
     Actual wt. of vehicle : [weight] Kg.
     Overloaded vehicle Fees: Rs. [amount]
   - Footer:
     NHAI Helpline Number- 1033
     All Fee Payments via FASTAG only w.e.f. 15th DEC 2019 (Note- Double Fare Charged Due To Non Compliance of FASTAG Rule)
     Wish You Safe & Happy Journey

3. Customizable Timing & Amount:
   - Date & Time and Valid Till inputs must be editable directly by the operator, with a "Set to Current Time" button and a "+24h Return" shortcut.
   - Fee amount must be editable directly: selecting a category populates the standard/UPI fee, but the operator can override it with any custom amount.
   - Overloaded vehicle fields (Standard weight, Actual weight, Overload Fee) must also be editable.

4. Thermal Printing:
   - Clean, pixel-perfect CSS `@media print` layout sized specifically for thermal paper roll widths (58mm and 80mm).
   - Monospace font with high contrast, crisp borders, and no printer margin cutoffs.
   - Single-click or keyboard shortcut (Enter) triggers browser print dialog immediately.

## Open

- Full keyboard shortcut support for rapid booth operation (Numbers 1-6 to choose category, Space to toggle payment, Enter to print, Esc to clear).
- UPI Dynamic QR Code generation: when UPI is selected, generate a scannable UPI QR code with the exact fee amount and booth VPA so drivers can scan and pay directly from the booth screen or printed slip.
- Shift Management & History:
  - Track current shift collection total, breakdown by Cash vs UPI, and count of issued tickets.
  - Transaction log table with search by vehicle plate or ticket number, reprint option, and daily shift report download (CSV/print).
- Plaza & Booth Configuration: Settings panel to modify Plaza Name, Highway stretch, Concessionaire name, Booth number, Operator ID, UPI VPA ID, and thermal printer roll size (58mm / 80mm).
- Modern, clean POS UI theme with responsive layout supporting desktop monitors and POS touchscreens.

build a real working app, not a clickable prototype; the screen and kit files show layout, content and look (a wireframe's, structure only) and are never code to copy. The screens are the moments the user designed, not the whole product. Before building, walk through each flow as its user would and design what the pictures leave out, as a product designer would for this product: the steps a flow needs to finish and how the app responds to what the user does, including the moments its users will actually run into, like waiting on something or finding nothing yet. Add nothing a user of this product would never meet, and keep an app the user wants simple, simple. Never leave a step the product's core flows need as "coming soon", unless the brief says the user chose to. Where such a step needs an outside service, build every part up to it and say in your reply what's left to connect. Fill product gaps only, never a look the design set: an added step reuses the UI kit's tokens, chrome and parts and the nearest designed screen's layout, with no new visual direction. Look at every screen's picture before writing code; design.md says which picture or sheet holds each screen. Open the UI kit's shells and parts HTML for the header, tab bar, composer and components, not only its tokens. Use each finished screen's copy exactly as design.md lists it; never invent copy for one. A wireframe under design.md's Wireframes gives structure only: build it in the design's look, as design.md says. The screens' photos are placeholders for the mockups only: replace every photo design.md lists with the user's own upload for it, else as design.md says (a photo without people re-composed with imagegen--edit_image from it as a reference, a photo of people generated from its brief and never from the photo), and ship no set photo or its URL. For a design that came with no design.md, every photo on assets.lovable.dev or images.unsplash.com is a set photo: replace it with the user's own upload for it, else a new image generated for its slot, any person in it one who doesn't exist, never from the photo or a picture showing it. Build and check each screen at the canvas it was drawn at: phone 393×764, tablet landscape 1133×744, tablet portrait 744×1133, desktop 1280×832. After building, screenshot the app at those sizes and states, compare each finished screen with its picture, and fix every visual difference you didn't choose; check a wireframe's screen against its structure, never its grey look. End your reply with "Changed from the mockups": each deliberate change and why, and "Added beyond the mockups": each step, state or interaction you built that no screen shows.

This project was built with [Lovable](https://lovable.dev).

## Thermal receipt printing

The receipt preview, thermal print layout, and downloadable PDF use the same client-safe receipt formatter. New installations default to 80mm paper; 58mm remains configurable. Printer and receipt settings, including an uploaded monochrome logo, are stored on the current device. Newly issued tickets snapshot their plaza/header/footer details for reprints; older tickets retain their original transaction values.

Printing uses the browser's system print dialog. Install USB or network printers in the operating system and select them there; browser pages cannot reliably detect printer connection status or send raw ESC/POS commands without a native printer bridge. PDF export downloads a receipt PDF directly. Settings and shift reports are available at `/admin`; the main ticket screen is `/`.

The admin route uses a shared password configured as the server-side `ADMIN_PASSWORD` secret. Set a strong value in the deployment's secret manager; do not use a `VITE_` variable or commit it to source. For local PowerShell development, set `$env:ADMIN_PASSWORD` before starting `npm run dev`, then restart the server. Successful sign-in uses an HTTP-only, SameSite session cookie that expires after eight hours. Use HTTPS for network access; HTTP connections can expose passwords in transit.

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/b4bbcaa3-2b19-4ac0-89d8-240682ef1a30).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```
