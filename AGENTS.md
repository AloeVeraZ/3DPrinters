# 3DPrinters contributor guidance

Match the printer, controller and firmware revision before touching a profile. Trace Klipper includes and macro parameters for that machine. Check for duplicate pin assignments and missing files offline. Preserve saved calibration and thermal limits. Treat flashing, heating and homing as separate hardware operations.

## Working agreement

- Check the branch and local diff first. Start with the relevant source and nearby tests. Preserve unrelated edits.
- Define the expected result and run the smallest check that demonstrates it. For a documentation change, verify paths and links. Expand testing when shared behavior changes.
- Report what changed, the check and its result, and any unverified behavior. For unfinished work, leave the next step and the revision tested. Keep secrets and private handoffs out of version control.
