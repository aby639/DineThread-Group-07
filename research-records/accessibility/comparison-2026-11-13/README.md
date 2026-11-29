# Customer menu accessibility comparison, 13 November 2026

The six logs from 13 November compare the baseline and revised menus. The keyboard logs recorded nine blocked attempts to open a dish on the baseline menu and none on the revised menu. The Chromium and Firefox logs show which menu states triggered an automated accessibility finding.

On 28 November, Bibek Rai tested one version of the menu. He opened a dish with the keyboard and checked that focus returned to the same dish when he closed the dialog. He used NVDA Speech Viewer to check the order updates and bill acknowledgement. At 200% zoom in Chrome, he added a dish to the cart using the pointer. [Bibek’s recordings and observations](../retest-2026-11-28/)

## Keyboard and browser results

| Measure | Baseline | Revised |
| --- | --- | --- |
| Blocked keyboard steps | [9 across 10 journeys](evidence/accessibility-baseline-keyboard-1794590305450--results.json.gz) | [0 across 10 journeys](evidence/accessibility-recovery-keyboard-1794595000192--results.json.gz) |
| Chromium states with at least one axe violation | [75 of 75](evidence/accessibility-baseline-axe-1794594733235--results.json.gz) | [0 of 75](evidence/accessibility-recovery-axe-1794595704683--results.json.gz) |
| Firefox states with at least one axe violation | [17 of 17](evidence/accessibility-baseline-axe-1794595353743--results.json.gz) | [0 of 17](evidence/accessibility-recovery-axe-1794595920330--results.json.gz) |

All nine blocked steps occurred when the baseline user tried to open a dish. The revised interface allowed keyboard activation on all nine attempts. Chromium recorded 225 baseline rule occurrences across the captured states. The same control could contribute a finding in several states. The [original summary](summary.json) identifies the six measured runs.

## Screen reader

On the first revised build, the bill request appeared on screen. Its confirmation was absent from the recorded NVDA speech window. The follow-up recorded an announcement that the bill had been requested. The action logs identify which build and order state the speech belongs to.

| Session | Actions | NVDA output | Displayed bill state |
| --- | --- | --- | --- |
| First check | [Action log](evidence/screenreader-1794595153110--actions.jsonl.gz) | [Speech excerpt](evidence/screenreader-1794595153110--nvda-task-speech.txt.gz) | [Screenshot](evidence/screenreader-1794595153110--recovery-bill.png) |
| Follow-up | [Action log with rendered order versions](evidence/screenreader-1794595717603--actions.jsonl.gz) | [Speech excerpt](evidence/screenreader-1794595717603--nvda-task-speech.txt.gz) | [Screenshot](evidence/screenreader-1794595717603--recovery-bill-final.png) |

## Zoom and contrast

At 200% Chrome zoom, the floating cart overlapped the dish dialog on an intermediate build. The final capture shows the focused Add button after scrolling it into view. The early colour calculation parsed OKLCH values incorrectly. The counts in Table 6.3 come from the corrected measurements. Three of 21 baseline text samples fell below their thresholds. All 22 revised samples met theirs. [Intermediate actions](evidence/screenreader-1794598647715--actions.jsonl.gz) · [Intermediate dialog](evidence/screenreader-1794598647715--recovery-native-dialog-200.png) · [Final measurements](evidence/screenreader-1794599076914--actions.jsonl.gz) · [Focused Add button](evidence/screenreader-1794599076914--recovery-native-add-focus-200.png)

The [evidence manifest](evidence/manifest.json) lists the original filenames, byte counts and SHA-256 hashes of the selected evidence. The source manifests identify the software builds. Each compressed log can be opened with gzip.
