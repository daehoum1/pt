# 투고 화면 입력용 (https://submit.elsevier.com/NEUCOM)

## 올릴 파일
| 순서 | 파일 | 항목(Item type) |
|---|---|---|
| 1 | cover_letter.pdf | Cover Letter |
| 2 | highlights.txt | Highlights |
| - | abstract.pdf (원고 첫 쪽) | Abstract |
| 3 | manuscript.pdf | Manuscript |
| 4 | latex_source_files.zip | LaTeX source files |
| 5 | Figure_1.pdf, Figure_2.pdf | Figure |
| 6 | author_biographies.txt, author_jo.jpg, author_um.jpeg | Author biography / photo |
| 7 | conference_paper_ICLR2027.pdf | Related manuscript / Other |

항목 이름은 화면에서 조금 다를 수 있음.
Manuscript에 PDF를 받지 않으면 zip을 풀어 .tex, .bbl, .bib, .bst, .cls, .sty를 Manuscript로, 그림과 사진을 Figure로 올림.

## Article type
Regular article (Type 1)

## Title
Cross-Modal Knowledge Distillation with Labels from Few Subjects

## Abstract (229 words)
Cross-modal knowledge distillation transfers knowledge from a teacher modality to a student modality. In applications such as wearable sensing, unlabeled pairs of the two modalities can be collected from many subjects, whereas labels are often available from only a few subjects. Existing methods for selecting the distillation weight typically assume uncorrelated labeled samples. However, this assumption does not hold when one subject provides many samples. In this paper, we study how to determine whether and how much to distill in this setting. We analyze the gain of distillation when the labels are correlated within a subject. Based on this gain, we show that cross-validation over samples underestimates the distillation weight when the samples of a subject help to predict each other. Leaving out whole subjects removes this bias. Under a Gaussian model, we derive the number of labeled subjects required for the selected weight to be never worse than training without distillation. We then propose to combine the students trained with different weights, including the student trained without distillation, by their predictions for left-out subjects. We also show when this combination can differ from the selection of a single weight. Experimental results on six datasets of sensor signals, speech, video, and medical data demonstrate that the proposed method reduces the squared error on unseen subjects. It also reduces the Brier score of neural networks trained with various distillation objectives.

## Keywords
Knowledge distillation; Cross-modal learning; Multimodal learning; Semi-supervised learning; Cross-validation

## Authors
1. Dae Ung Jo, School of Electronics Engineering, Kyungpook National University, Daegu 41566, South Korea, daeung.jo@knu.ac.kr, ORCID 0000-0002-8883-8400
2. Daeho Um (corresponding), School of Electrical and Computer Engineering, University of Seoul, Seoul 02504, South Korea, daehoum@uos.ac.kr, ORCID 0009-0004-0223-2400

## CRediT
- Dae Ung Jo: Conceptualization, Methodology, Software, Validation, Formal analysis, Investigation, Data curation, Writing – original draft, Writing – review & editing, Visualization, Funding acquisition
- Daeho Um: Conceptualization, Methodology, Data curation, Writing – review & editing, Supervision, Project administration, Funding acquisition

## Funding
- Ministry of Education (MOE), Glocal 30 program of Kyungpook National University
- National Research Foundation of Korea (NRF), funded by the Korea government (MSIT), RS-2026-25495369

## Competing interests
투고 화면에서 없음으로 체크 (파일 제출 불필요)

## Data statement
UCI-HAR, PAMAP2, PPG-DaLiA, RAVDESS, and Parkinsons telemonitoring are publicly available from their original providers. MIMIC-CXR is available from PhysioNet to credentialed users under a data use agreement, and the authors cannot redistribute it. The code of the proposed method and the main experiments is available at https://github.com/dwjo/cmkd-few-subject-distillation.
