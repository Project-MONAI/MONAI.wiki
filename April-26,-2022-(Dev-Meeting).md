## Agenda:

| # | Owner | Title | Time (min) |
| --- | --- | --- | --- |
| 1 | Sachi, David |  MONAI Label update  | 20 |
| 2 | All | Pathology Annotations and Inference Outputs | 20 |
| 3 | Behrooz, Jonny |  WSI Datasets  | 20 |

## Attendees
 - MONAI Pathology: Jonny, David, Shan, Lee, Fernando, Kenza, Behrooz, Andres, Gigon, Ziyue, Jeff

## Notes
 - David has proposed some changes in MONAI Label to Sachi
 - The current implementation support training and annotation
 - 
 - Usually the available tool define what research use. Supporting GeoJson would be a good idea.
 - We can use post-transforms to generate heatmaps in MONAI label, tools needed to put together inference outputs.



## Action items:
| PIC | Item |
| --- | --- |
| Sachi | Give a demo in the next meeting |
| David | Share the tools to create a single tiff file from numpy arrays of patches |
| All | Add feedbacks and feature request to https://github.com/Project-MONAI/MONAI/discussions/3608 |