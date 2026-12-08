# Password generator specification

## Purpose

Provide a portable, offline password generator for use in a modern browser.

## Requirements

- **R1 — Portability.** Open `index.html` directly from disk. The file is the entire application and requires no installation, server, dependencies, or internet access.
- **R2 — Controls.** Set length from 15 through 50 characters. Default to 20 with uppercase, lowercase, digits, and symbols enabled. Each class can be toggled independently. Generate immediately on load and on settings changes, and provide a Regenerate button. With all classes deselected, clear the output and disable generation and copying until a class is selected.
- **R3 — Generation.** Every selected class appears at least once, and no unselected class appears. Sample uniformly from valid outputs using Web Crypto and rejection sampling. If secure randomness fails, clear the result and explain the error.
- **R4 — Comparison.** Show a labeled entropy meter and bits, computed as the base-two logarithm of the number of valid outputs. Use Low (below 60 bits), Moderate (60 to below 80), High (80 to below 120), and Very high (120 and above). These are project-defined comparison bands. Provide a separate indication of whether the settings include letters, digits, and symbols, as recommended by the linked ENISA guidance.
- **R5 — Copy.** Copy the current password on explicit request. Report success or offer manual copying with the password selected when browser clipboard access fails.
- **R6 — Privacy and accessibility.** Keep generation and scoring local. Avoid persistence, telemetry, and secret logging. Support keyboard navigation, visible focus, labeled settings, readable text feedback, and narrow screens.

- **R7 — Favicon.** Display a mint six-point asterisk on a rounded dark tile as the browser tab icon. Embed the icon in the HTML for offline use.

## Guidance

The July 2014 ENISA end-user guidance recommends passwords longer than eight characters with alphanumeric and special characters, unique passwords for each account, password managers, and two-factor authentication. The default profile follows the character guidance. Custom settings let users accommodate site restrictions and visibly identify profiles that omit a recommended category. [ENISA password guidance](https://www.enisa.europa.eu/sites/default/files/all_files/ENISA%20guidelines%20for%20passwords.pdf)

The 15-character floor reflects the current NIST SP 800-63B-4 single-factor verifier minimum. Character controls are generator preferences. The 50-character generator cap is a product requirement. NIST separately recommends that verifiers accept passwords up to at least 64 characters. This project implements password generation and does not provide account authentication. [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html)

## Acceptance checks

1. Open the file offline. Confirm that it immediately displays a 20-character password with all four classes and a strength estimate.
2. Verify both length boundaries and each class alone. Verify that mixed settings include every selected class and that deselecting all classes clears the output.
3. Regenerate and confirm that the result still matches the settings. Compare a 15-digit password with a 50-character password using all four classes. Confirm that the text below the meter explains what a higher bit count means.
4. Copy and paste into a temporary local field. Where clipboard access is blocked, verify that the password is selected and the page offers keyboard copying.
5. Use the controls by keyboard and at a narrow viewport. Confirm that labels and status messages remain understandable without color.
6. Open `index.html` directly from disk and confirm that the browser tab displays the mint asterisk on a dark tile.
