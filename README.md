# Keyboard Matrix Lab — Diodes & Ghosting

An interactive 3×3 keyboard switch matrix demonstrating active-LOW MCU scanning, phantom keypresses (ghosting), and isolation using one diode per key.

<img width="880" alt="image" src="https://github.com/user-attachments/assets/bf9b3566-7003-4c84-986c-75213bda5f26" />

Link to live app: https://realityexpander.github.io/ECE-102-Simulate-Diode-No-Diode-Keyboard-Matrix-App/

Conversation that generated the app: https://chatgpt.com/share/6b207bc2-e8ec-83e9-a371-9d4509313150

## Run locally or on GitHub Pages

Open `index.html` in a modern browser. No dependencies, server, or network connection are required. To publish, put `index.html` and this README in a GitHub repository and enable GitHub Pages from the repository's Settings → Pages (deploy from your chosen branch/root).

## Compact interface

The schematic and paired key matrices are shown side by side on desktop. Scan controls sit immediately above MCU status, and the key-color legend is next to Physical switches. The scanning pseudocode is expandable to save screen space. The schematic is 15% shorter in SVG design coordinates (530 → 450.5), with unchanged text sizes and diode symbols reduced by 10%. Use the header Dark mode / Light mode control to change the theme. Narrow screens use a stacked layout.

## Demonstration

1. Select **Without diodes**, then click **Ghosting demo (1, 2, 4)**. It latches switches 1, 2, and 4 and pauses on Row 2, Column 2 in sequential mode.
2. Observe that C1 and C2 are LOW, even though SW5 is open. The full-scan decoded display reports 1, 2, 4, and ghost key 5.
3. Select **With diodes** without releasing the keys. C2 now reads HIGH during Row 2; the full-scan decoded display reports only 1, 2, and 4. The diode on SW1 prevents the reverse traversal in the phantom path.
4. Use **Run**, **Pause**, or **Step** to observe the scan. The default sequential mode samples one column per step (nine steps per full matrix); optional parallel mode reads all three columns per row (three steps). The dashed outline identifies the sampled input and corresponding decoded key. The same speed slider sets the duration of each step in either mode. Toggle any key by clicking its schematic switch or key button, or pressing 1–9 on a physical keyboard. Schematic switches also support Tab and Enter/Space. The speed slider slows the scanning for teaching; the Current flow checkbox toggles the bright yellow animated path overlays. Pausing freezes the selected row and column sample, not current animation (unless reduced-motion accessibility settings apply). Press all / Release all / Reset are also available.

## Circuit

Each column is pulled up to 3.3 V by a 10 kΩ resistor. The MCU drives one row LOW at a time and configures the remaining rows as high-impedance inputs (no internal pull-ups). Closed switches connect their column to their row; open switches do not. In diode mode, the diode anode faces the column and its cathode (bar) faces the row. Each diode is in series with its switch.

```
          C1     C2     C3
R1        SW1    SW2    SW3
R2        SW4    SW5    SW6
R3        SW7    SW8    SW9
```

While R2 is LOW, the diode-free phantom route is:

`+3.3 V → C2 pull-up → C2 → SW2 → R1 → SW1 → C1 → SW4 → R2 → GND`

SW5 remains physically open. The row 1 GPIO is high impedance, but its shared row wire can still conduct. The diode in SW1 blocks row-to-column current, interrupting this route.

## Scanning algorithm

```c
while (true) {
    for (int row = 0; row < 3; row++) {
        setAllRowsHighImpedance();
        setRowOutputLow(row);
        waitForInputsToSettle();
        for (int col = 0; col < 3; col++) {
            keys[row][col] = (readColumn(col) == LOW);
        }
    }
}
```

The live register shows current row GPIO and column input levels, as well as sampled key states. Samples are invalidated whenever switch or diode configuration changes; unsampled keys show `?`. The register identifies the current column and its sampled logic level. Column inputs remain electrically connected regardless of which one is being read. The separate full-scan prediction computes all three scan phases for immediate comparison.

## Model and limitations

The engine models six electrical nodes (three rows and three columns). Each closed switch creates a directed column-to-row edge in diode mode or two opposite edges without diodes. A column is LOW if a directed path reaches the active row. A breadth-first search finds one representative path per LOW column. It supports all 512 switch combinations in each mode. A highlighted blocked diode identifies the first reverse traversal in a representative otherwise-valid phantom path; other potential paths are not enumerated.

This is an ideal digital connectivity model, not SPICE: it does not calculate voltages, branch current magnitudes, forward voltage, contact bounce, leakage, or settling transients. Real GPIO thresholds must be compatible with the diode voltage drop. The firmware model intentionally does not suppress ambiguous key combinations. Hi-Z describes the GPIO drive state, not necessarily the row wire voltage.

High-contrast blue and yellow highlights are supplemented by labels. Animated marks show conventional current direction, not electron flow. The diagram shows representative paths, not a unique physical current distribution in networks containing loops.

Copyright 2026 Chris Athanas

