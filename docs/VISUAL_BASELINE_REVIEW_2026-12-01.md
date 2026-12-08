# Reviewed visual baseline reconciliation — 2026-12-01

CI run [46722410444](https://github.com/Dossiya-SE/Math-Surface-Engineer-Demo/actions/runs/46722410444) reported 113 thresholded differing pixels. The expected, actual and diff images from artifact 15526024740 were inspected. Both images are 1200 × 1218 RGB. Exact pixel comparison found 417 nonidentical pixels in five small source-line label regions (x=120–135; y=50–58,157–165,284–292,412–420,519–527). The labels changed 22→28, 26→32, 33→39, 38→44, 40→46 after the approved six-line README abstract insertion. Pixels outside these regions, including all rendered equations, were identical.

Original PNG SHA-256: `367ff7dc8fe1d3945412f65ecace3efda35010459ed03f9cc64958148834fbf1`.
Reviewed actual PNG SHA-256: `0af474ccd3eeab71b45c32722382a9facf752f10669da87d9528ff78319cd561`.
The committed replacement is losslessly re-encoded; its decompressed PNG scanlines match the reviewed actual image exactly, SHA-256 `6a480b66176a847f9a0c161566275be4f815e57c6445fd826193dda20debb51b`. Replacement PNG SHA-256: `e25298d660a07872bf5f39e40bb4c51821f0f25023d4685d05e647e5d128dfa8`.

All existing structural, semantic, MathML and screenshot assertions remain unchanged. No tolerance was relaxed. A new CI run must pass the strict screenshot comparison before merge.
