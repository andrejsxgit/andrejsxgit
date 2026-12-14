## How much of a block explorer’s history can we verify?

I’m testing this on Filecoin Calibration. My Python tool compares the blocks, transaction receipts and events shown by Blockscout with records from the GLIF RPC endpoint.

![All 14 sampled blocks matched. Nine receipts matched and five were unavailable from the RPC.](./coverage.svg)

All **213 transaction hashes** appeared in the same order across 14 sampled blocks. Checking receipts was harder. The RPC returned an error on 12 block log queries. Looking up individual receipts let me verify seven of those cases.

In total, **9 of 14** sampled receipts matched. Five were unavailable from the RPC, leaving 19 events unverified. I found no discrepancy in the records I could compare.

[Explore the code](https://github.com/andrejsxgit/calibration-index-check) · [View the sample data](https://github.com/andrejsxgit/calibration-index-check/blob/main/comparison.csv) · [Run the checks](https://github.com/andrejsxgit/calibration-index-check#reproduce-the-results)

You can reproduce the comparison offline with Python 3.9 or later. No API key or wallet is needed.
