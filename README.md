# Table Split

A small tip and bill splitter for the MLH beginner challenge. Enter a bill, a tip percentage, and the number of people; it shows the tip, the combined total, and each person's share.

![Table Split running with the sample bill](screenshot.png)

## Run it

Open `index.html` in any modern browser (double-click it, or run `open index.html` on macOS / `xdg-open index.html` on Linux). It works offline: everything is embedded in the one HTML file, with no scripts, images, or network calls.

## Use

- **Bill amount**: dollars, e.g. `86.40`, or `.50` for fifty cents. `0` and `$0.00` (a zero bill) are accepted.
- **Tip percentage**: pick 10%, 15%, 18%, or 20%, or type any rate from 0 to 100, e.g. `18`, `.5`, or `17.5`.
- **Number of people**: a whole number, 1 or more.

Results update as you type. A leading zero before the decimal point is optional, so `.50` reads as `$0.50` and `.5` as `0.5%`. The example on load ($86.40, 18%, 3 people) gives a $15.55 tip, $101.95 total, and $33.98 per person.

All calculations use integer cents. The tip and per-person estimate round to the nearest cent. When the total does not divide evenly, the receipt shows exactly how to split the bill. In the default example, one person pays $33.99 and two pay $33.98.

Invalid fields pause the results and show a message under the field. Each field has a label and works from the keyboard. The active tip preset is marked as pressed.
