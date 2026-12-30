# PFCimpact

Data, test programs and analysis scripts for the study

> Y. Xu, M. Huotari, N. Karhula, J. Mikala, J. Ketomäki, H. Ihasalo, "Investigating the impact of ventilation primary frequency control on indoor climate and cognitive performance in office settings", *Building and Environment*, vol. 287, Part A, 113730, 2026. https://doi.org/10.1016/j.buildenv.2025.113730

## Contents

| Path | Content |
|---|---|
| `dataset/environmental data/` | Sensor and fan power records for each session, one file per condition (`baseline` or `frequency`) |
| `dataset/cognitive_data.csv` | Results of the 2-back, Flanker and Stroop tests (accuracy, mean response time, inverse efficiency score). `Case`: `B` = baseline, `F` = frequency control |
| `dataset/User_Feedback_Survey.xlsx` | Questionnaire ratings on five-point scales for both conditions. The column `Altitude` holds the attitude item |
| `2-back.html`, `flanker.html`, `Stroop.html` | Cognitive tests, built from PsyToolkit |
| `AnalyzeCognition.ipynb`, `AnalyzeSurvey.ipynb`, `AnalyzeIAQ.ipynb` | Analysis notebooks |
| `TSO validation/` | FCR-N validation test data (step, sine and linearity tests) and the notebook for the plots in the appendix of the paper |
| `Ethic documents/` | Ethics application, information sheet, privacy notice, consent form template and recruitment advertisement (Aalto University Ethics Committee, ETHICS-000184) |

## Participant data

Participants are identified only by codes `P01` to `P20`, numbered by session date (two participants per session). Names, sex, age and sleep quality are not included. The key linking codes to identities is not published and is kept by the responsible researcher. Signed consent forms are not part of this repository.
