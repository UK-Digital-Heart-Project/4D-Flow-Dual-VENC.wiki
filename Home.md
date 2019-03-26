# Data organisation

## Source data

Four directories are required (per velocity-encoding direction), containing:

1. The low-Venc modulus cine-stack.
2. The high-Venc modulus cine-stack.
3. The low-Venc phase-contrast cine-stack.
4. The high-Venc phase-contrast cine-stack.

## Output data

Within the nominated output directory, the following folders are created, with self-explanatory names:

1. OFFLINE - MOCO LOW-VENC MAGNITUDE - NON-RIGID or OFFLINE - MOCO LOW-VENC MAGNITUDE - RIGID.
2. OFFLINE - MOCO LOW-VENC VELOCITY - NON-RIGID or OFFLINE - MOCO LOW-VENC VELOCITY - RIGID.
3. OFFLINE - MOCO FUSED VELOCITY - NON-RIGID or OFFLINE - MOCO FUSED VELOCITY - RIGID.
4. OFFLINE - MOCO FUSED VELOCITY DISCREPANCY - NON-RIGID or OFFLINE - MOCO FUSED VELOCITY DISCREPANCY - RIGID.
5. OFFLINE - SCREENSHOTS - NON-RIGID or OFFLINE - SCREENSHOTS - RIGID.
6. DISPLACEMENT FIELDS or TRANSFORMATION MATRICES.

Note that any older data sets lacking folders (4) and (6) will have been processed by earlier versions of the merging scripts.

There is also a plain-text summary file:

Summary - Non-Rigid Co-Registration.txt OR Summary - Rigid Co-Registration.txt.