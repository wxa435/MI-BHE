# Minimally processed full-trial motor-imagery EEG

Each `sub-XXX.npz` file contains the eight EEG channels F3, F4, Fz, C3, C4,
Cz, P3, and P4, in that order. The continuous BrainVision recording is
resampled from 500 Hz to 250 Hz
with MNE's anti-alias processing before epoching. No additional notch or
band-pass filter, rereferencing, baseline correction, normalization, or
artifact cleaning is applied. MNE applies the BrainVision header calibration
on read; values are stored as `float32` microvolts in `signals_uv`.

Each epoch covers the complete 9.25-second trial:

- fixation: 0.00-2.00 s
- cue: 2.00-3.25 s
- motor imagery: 3.25-7.25 s
- rest: 7.25-9.25 s

Because 9.25 s x 250 Hz is 2312.5 samples, the exporter follows the existing
processing code's Python `round()` convention and stores 2312 samples per
trial. The stored sample times run from 0.000 s through 9.244 s.

The first trial onset is 60 s after recording start. `sub-003` session T3 uses
62 s. The 46-50 s offsets derived from computer timestamps are not used because
the EEG and experiment computers were not clock-synchronized. Subsequent trial
onsets advance using each CSV row's measured duration.

Labels are separate arrays in the same NPZ file and are never appended as a
signal channel: left=0, right=1, tongue=2, feet=3. Session membership and the
original within-session trial number are retained in `sessions` and
`trial_numbers`.

Load safely without pickle:

```python
import numpy as np

data = np.load("sub-001.npz", allow_pickle=False)
X = data["signals_uv"]
y = data["labels"]
sessions = data["sessions"]
```

Before public release, replace the placeholder license in
`dataset_description.json` and add the ethics approval, informed-consent data
sharing statement, authors, citation, acquisition hardware, and contact details.
