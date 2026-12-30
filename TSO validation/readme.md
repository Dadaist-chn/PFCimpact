# TSO validation tests (FCR-N)

Test data for the Nordic FCR-N technical requirements, reported in the appendix of the paper. All records are sampled every 0.1 s. In each file the first column is time in seconds, the second the input frequency signal in Hz, and the third the measured fan power in W.

| File | Test |
|---|---|
| `nstep5.csv` | Step sequence test (time domain dynamic performance), each step held for 5 min |
| `10.csv` ... `300.csv` | Sine tests with periods of 10 to 300 s (frequency domain stability and performance). The file name is the period in seconds |
| `results.csv` | Phase shift, delay, normalised gain, open-loop response and closed-loop gain estimated from each sine test |
| `linearity5.csv` | Linearity test, each step held for 120 s |
| `PlotsRequirement.ipynb` | Notebook that produces the step, Nyquist, closed-loop gain and linearity plots |

The header of `10.csv` reads `t10,u10,u10`. The third column is the power, as in the other sine test files.
