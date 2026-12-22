# Last ₹100: Design

## Atmosphere
A hostel room in the last week of the month, drawn like an old adventure game: one lamp, a desk, a fan, a thinning wallet. The month is printed on a receipt. Pale parchment to play on, deep charcoal for night and endings, brass seams, one pink key.

## Colours (CSS tokens)
| Token | Hex | Use |
|---|---|---|
| --parchment | #FEFAE7 | Play background |
| --stone | #E6E3D7 | How-to strip |
| --ink | #1C1C1C | Text on light |
| --muted | #605F59 | Supporting text |
| --charcoal | #0E0E0E | Room scene, end screen |
| --brass | #C9A771 | Rules, day numbers |
| --pink | #EE67D1 | Action keys only |
| --pink-foot | #B4459C | Key lip and focus ring |
| --plum | #390038 | Text on pink |
| --coral | #F0776E | Money lost |
| --teal | #5CC0B6 | Money saved |

On parchment, coral and teal are for marks and borders; amounts stay in ink with a plus or minus sign.

## Type (Google Fonts)
- Jacquarda Bastarda 9, 400 only: title and day headings. 56px desktop, 36px phone, line height 0.95. Fallback Georgia.
- Mona Sans 400 to 700: problems and prose, 17px / 1.5.
- JetBrains Mono 400 to 700: receipt, money, timer, keys. Fallback monospace.

## Screens
### Start
Desktop: title, one-line promise and START key on the left; a sample receipt on the right. Phone: stacked. Below, a low cutout frieze of five tiny scenes (bed, canteen, bus, books, ATM), then a brass seam.
Promise: "Seven days. ₹2,000. Think cheaper than you panic."

### Play
Top: lamplit room in a square-cornered 6px frame, about 28% of height, hidden when the phone keyboard is open. Middle: day, problem, timer. Below: receipt panel. Bottom: input and pink ENTER key, bottoms aligned.

### End
Charcoal scene change. The receipt sits under the lamp with a PAID or BROKE stamp. Keys: PLAY AGAIN (pink), COPY RECEIPT (grey #B7B5BC with foot #8C8B92).

## Components
- Pink key: 6px corners, hard shadow 0 4px 0 var(--pink-foot), mono 700 14px uppercase. Pressing moves it down 4px.
- Receipt panel: #FBFBFC, 1px #E6E8EC border, 8px corners, shadow 0 20px 40px -24px rgba(28,28,28,.45). Dashed row dividers.
- Brass seam: 2px line with a small rotated square at the centre.
- Stamps: mono 700, 2px border, tilted 6 degrees, always with words.

## The room (inline SVG, drawn in code)
Olive and charcoal block shapes with 2px near-black outlines. An amber lamp with a soft radial glow. The room shows your money: full money means a tiffin, posters and bright lamp; under ₹1,000 the food goes; under ₹400 the lamp flickers and the fan stops.

## Motion
Receipt prints in short jerks. Stamp slams with a thud. Money ticks down. Under 5 seconds the timer pulses. Respect prefers-reduced-motion and include a mute button.

## Voice
A blunt, warm friend: "Cab? Ameer aadmi." "Langar. Respect." Short sentences, no hype.

## Do not
Gradient hero, rounded card grid, pill buttons, glassmorphism, emoji as art, pink backgrounds, or assets copied from another product.
