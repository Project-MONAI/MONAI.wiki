## Preprocessor Design

The functionality for preprocessors / transforms is spread across multiple parts of ```pytorch``` and related libraries. ```torchvision``` does a lot of the heavy lifting for data augmentation and ```torch.utils.data``` handles sampling approaches:
 * Torchvision doesn't have a fancy underlying base class for image manipulation and only requires that ```__call__``` is implemented
 * ```Sampler```, the base class for all of the torch.utils.data sampler layers similarly descends directly from object and simply requires that ```__iter__``` and ```__len__``` are implemented.

This unsophisticated approach allows us to potentially build some very useful functionality on top of the vanilla torch/torchvision functionality.