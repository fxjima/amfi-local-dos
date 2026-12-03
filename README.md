# AMFI local denial of service (OE1104529540012)

Unprivileged local denial of service in the AppleMobileFileIntegrity kernel extension on Apple silicon. A standard user can open the AMFI user client and call external method selector 16. The machine panics.

## Disclosure

| | |
| --- | --- |
| Reported | January 2026 |
| Apple report | [OE1104529540012](OE1104529540012.md) |
| Apple status | Reproduced, unchanged through 3 December 2026 |
| Apple assessment | Local denial of service |
| Author assessment | Local denial of service |
| Credit | Mihai Marin |

Apple reproduced the report and assessed it as a local denial of service. I agree with that assessment. The report was still marked Reproduced in December 2026, so the original submission and proof are published here as submitted.

## Original report

`OE1104529540012.md` is the text sent to Apple in January 2026. It is unchanged. That write-up describes the panic as a user scalar processed inside the Trusted Execution Monitor. The result I stand behind is the panic: a local denial of service, with no extra entitlements and no SIP change.

## Files

- `OE1104529540012.md` — submission text
- `amfi_flag_proof.c` — proof submitted with that report

## Running the proof

The proof panics the Mac that runs it. Run it only on a machine you own and can reboot.

Environment in the original report: macOS 26.3 (25D5087f), Apple silicon.

```sh
clang -o amfi_flag_proof amfi_flag_proof.c -framework IOKit
./amfi_flag_proof
```

The program prints the boot-time Apple Security Bounty commpage target flag, waits for Enter, then calls AMFI external method 16 with that value.
