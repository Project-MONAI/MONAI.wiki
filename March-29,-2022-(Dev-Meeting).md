## Agenda:

| # | Owner | Title | Time (min) |
| --- | --- | --- | --- |
| 1 | David | Update on  DSA (prototype) plugin for MONAI Label | 10 |
| 2 | Johnny | Results of the digital pathology [survey](https://docs.google.com/forms/d/18tvpp3yDXdeVXPThFr3oSjbZQbFsKZq5pk9dBTBCIjs/edit#responses) | 10 |
| 3 | Behrooz | [MONAI Pathology Overall Structure #4005](/Project-MONAI/MONAI/issues/4005) | 10 |
| 4 | All | Discussion on specification and requirements of components in [#4005](/Project-MONAI/MONAI/issues/4005)  (e.g. [#3930](/Project-MONAI/MONAI/issues/3930), [#4006](/Project-MONAI/MONAI/issues/4006)) | 30 |

## Notes
- Philips iSyntax, Shan mentioned that they have asked Philips to release their new SDK but it is not available yet.
- CZI can be loaded via multiple layers but there is a need for a simple single layer data loader.
- HoverNet: implementation in MONAI
- What are the criteria on the performance for sharing a pre-trained model
- Most of the needs around whole slides, tiling and result visualization
- Stain augmentation is an interesting component to have
- Reza: the minimal sets of components can be `WSIReader` and `PatchWSIDataset`


## Action items:

| PIC | Item |
| --- | --- |
| Behrooz, Shan | Sync on how to contribute a model to MONAI |
| Behrooz, Shan | Sync on PatchWSIDataset |
| Johnny | Share the survey results |
