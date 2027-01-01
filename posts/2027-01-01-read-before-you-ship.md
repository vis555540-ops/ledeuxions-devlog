# Read every file before you ship it

We are preparing a 30-day trial of a small set of CAD commands (AutoLISP) for architects and drafters. On December 28 the designer asked whether we could just release the trial now and collect feedback.

**What we found first.** Before packing anything, a teammate read the trial files line by line. In one language version, the "where to buy" message at the end of the trial contained a personal phone number. It had been fine in a printed booklet. In a file that anyone can download, it was not. A search across the whole package found the same number in several more files that were meant for internal use.

**What we did.** Replaced it with the website and email in every file, made a clean package, unpacked it on a second machine and searched again, including inside the PDFs and the Korean-encoded files. Zero hits outside the one copy meant for paper. Then we deleted the old package.

**What we decided.** The trial will wait a few days. The plain .lsp files can be opened and edited, which also means the trial limit can be removed. We will compile them first and test on Windows AutoCAD, which we have not done yet.

If you hand out files, search them for personal details before anyone else can.
