# Minutes of Meeting 47
Date: 23rd September, 2026

## Present
- Annika
- Carole
- Michela
- Nicola
- Olivier
- Lena
- Rucha

## Updates
- Olivier
  - Journal paper on the reliability of confidence intervals (Decathlon data plus classification data from Lena's group) is under revision at Medical Image Analysis.
  - Within the group, discussed how to implement the recommendations in Metrics Reloaded.
- Carole
  - Continuing work on Metrics Reloaded towards a publication: testing, coverage and tutorials; exploring some edge cases.
  - One tutorial is almost ready; the others will follow in the same branch.
  - Next step after the instance segmentation tutorial: implement confidence intervals in the final output, following the decision tree shared by Charles.
- Michela
  - Benchmark dataset selection: discussed characteristics needed for benchmark datasets; needs a refresh on where the group wants to go after missing the last meetings.

- Deploy working group collaboration
  - Post-deployment evaluation of segmentation algorithms: plan to test the group's method on a partner's data with their simple method as baseline; data transfer not yet worked out.
- Challenge bias study
  - Analysis of past challenges (under/over-representation of regions and modalities, data licences) is under revision at Nature Biomedical Engineering.
  - Bias reporting guideline for challenges is being updated; others are welcome to join.

## Benchmark dataset selection
- Reviewed the dataset characteristics collected earlier (inclusion/exclusion criteria, demographics, annotation details such as number of annotators and protocol, task description).
- Rating image and annotation quality is hard and time-consuming to do for every dataset.
- Aim: clear criteria/guidelines for including datasets in MONAI, not a rating of datasets.
- Align with existing community initiatives (data sheets, Croissant) rather than defining our own scheme.
- How benchmark data would be distributed via MONAI is not yet decided.
- Michela to check the current state of the community (including the paper shared in the chat) and report at the next meeting.

## Role of the benchmarking group (MONAI discussion at MICCAI)
- Message: validation is not keeping pace with model development (foundation models, VLMs, agentic AI), so we are joining forces, e.g. with the MICCAI SIG.
- Possible roles: making validation accessible through tooling (Metrics Reloaded, CI implementation); concepts and guidelines (mainly with the SIG); MONAI as an open network for the community.
- Tooling and data access were seen as the most valued by the community; community contributions to testing and issues in Metrics Reloaded could be encouraged.