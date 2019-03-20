# Data organisation

## Source data

Four directories are required (per velocity-encoding direction), containing:

1. The low-Venc modulus cine-stack.
2. The high-Venc modulus cine-stack.
3. The low-Venc phase-contrast cine-stack.
4. The high-Venc phase-contrast cine-stack.

## Output data

Within the nominated output directory, the following folders are created, with self-explanatory names:

1. OFFLINE - MOCO LOW-VENC MAGNITUDE - NON-RIGID.
2. OFFLINE - MOCO LOW-VENC VELOCITY - NON-RIGID.
3. OFFLINE - MOCO FUSED VELOCITY - NON-RIGID.
4. OFFLINE - MOCO FUSED VELOCITY DISCREPANCY - NON-RIGID.
5. OFFLINE - SCREENSHOTS - NON-RIGID.
6. DISPLACEMENT FIELDS.

Note that older data sets lacking folders (4) and (6) will have been processed by earlier versions of the merging script.

There is also a plain-text summary file:

Summary - Non-Rigid Co-Registration.txt