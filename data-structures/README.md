# Data structures: prime minister tree

A binary search tree of the 57 UK prime ministers from Robert Walpole to Rishi Sunak, keyed on days in office, where each node counts the nodes below it so "who is the nth shortest serving" is answered by walking a single path. It also deletes nodes with zero, one or two children and does an in order walk with an explicit stack. We were given a sample data file of prime ministers to build from. It dates from Sunak's first day in office in October 2022, so it stops there. I wrote the tree and all the code around it. Language: Java.

The top four levels of the tree, built by running PMTree with the data file. Each box shows the prime minister, days in office and how many nodes sit below it:

```mermaid
graph TD
    N7614["Sir Robert Walpole<br/>7614 days, 56 below"]
    N484["The Earl of Wilmington<br/>484 days, 55 below"]
    N225["The Duke of Devonshire<br/>225 days, 12 below"]
    N3841["Henry Pelham<br/>3841 days, 41 below"]
    N144["The Viscount Goderich<br/>144 days, 4 below"]
    N317["The Earl of Bute<br/>317 days, 6 below"]
    N2760["The Duke of Newcastle<br/>2760 days, 34 below"]
    N4438["Lord North<br/>4438 days, 5 below"]
    N7614 -- shorter --> N484
    N484 -- shorter --> N225
    N484 -- longer --> N3841
    N225 -- shorter --> N144
    N225 -- longer --> N317
    N3841 -- shorter --> N2760
    N3841 -- longer --> N4438
```

Walpole is the root because the data starts with him, and he has nothing on his longer side because no one has served longer. In a real run the tree holds 57 prime ministers. Asking for the 10th, 20th, 30th, 40th and 50th shortest serving returns The Lord Grenville (407 days), Spencer Perceval (951 days), The Earl Grey (1,324 days), Harold Macmillan (2,471 days) and Henry Pelham (3,841 days).

The source code is private. Selected parts are available to employers for technical review. Contact me at [mkhodir77@gmail.com](mailto:mkhodir77@gmail.com).

Copyright 2026 Mustafa Khodir. All rights reserved. Photos, videos and designs may not be reused without permission.
