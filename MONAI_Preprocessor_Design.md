# Introduction

This page discusses the design of the preprocessing capabilities of MONAI. As of this revision of the page, this is entirely under discussion at this point in time and people are encouraged to contribute to / debate the current design thinking.

# Key functionality

1. Preprocessing / augmentation
    1. Normalisation techniques
    1. Spatial augmentation
        1. Affine deformations
        1. Non-affine deformations
    1. Intensity augmentation
1. Patches
    1. Patch sampling
    1. Grid sampling
1. Data formats
    1. First-class nifti support
    1. First-class npz support
1. Multiple workers

# Preprocessor Design Background

The functionality for preprocessing is spread across multiple parts of `pytorch` and related libraries.

### Pytorch

`DataLoader` is the pytorch-provided class that combines dataset and sampler functionality, and which provides iteration over the dataset. MONAI functionality should be compatible with DataLoader, although we are potentially free to subclass from it if there is additional functionality that we consider key which cannot be realised with the standard `DataLoader` class.

`DataSet` and its subclasses `IterableDataset` and `MapDataSet` are similarly core pytorch functionality that all preprocessors should be compatible with. It is quite normal to further subclass these classes for specific applications.

### Torchvision
`torchvision` does a lot of the heavy lifting for data augmentation *in the non-medical imaging world*, and torch.utils.data handles sampling approaches:
 * Torchvision doesn't have a fancy underlying base class for image manipulation and only requires that `__call__` is implemented
 * Sampler`, the base class for all of the torch.utils.data sampler layers similarly descends directly from object and simply requires that `__iter__` and __len__` are implemented.
Torchvision preprocessors are designed for use for generic images rather than medical data, and so we don't propose that the library should be part of the prerequisites for MONAI, but our layers should be compatible unless there is a show-stopping reason uncovered in the design process as to why they shouldn't be. It is likely that people with existing codebases who want to adopt MONAI will be doing so for medical-data-specific preprocessors. Making our preprocessors compatible with torchvision helpers such as `Compose` is therefore desirable.

Our design choices are therefore as follows:
 1. Implement preprocessing layers on the core of torchvision
 2. Implement torchvision like functionality
 3. Determine that there is a better way to handle preprocessing that is better suited to medical data

## Design questions

### What is 'vanilla' in terms of preprocessors?

A vanilla pytorch preprocessor pipeline looks like the following:
 * A subclass of `torch.Dataset` is created to contain the necessary state for the set of transforms to be performed
   * Standard subclasses of `torch.Dataset`, `torch.IterableDataset` and `torch.MapDataset` can be subclassed instead of the base `Dataset` class
 * This is passed to an instance of `torch.Dataloader` to be executed
 * `torchvision.Compose` is typically used to create a pipeline of preprocessor stages; this is typically what is passed to the `transform` argument of the `Dataset` derived subclass
   * For more complex pipelines, `torchvision.transforms.functional` can be used (TODO: example here)

`torchvision` transforms are all implemented so that `__call__` takes a single argument and returns a single argument. `Compose` is implemented with this assumption in mind.

```
def __call__(self, img):
    for t in self.transforms:
        img = t(img)
    return img
```
Other libraries do not restrict themselves to this convention, and indeed, it isn't necessarily desirable to do so.

Within the medical deep learning space [MIC-DKFZ/batchgenerators](https://github.com/MIC-DKFZ/batchgenerators) takes an approach where each transform takes a dictionary and returns a dictionary. It therefore has to provide its own `Compose` function, that passes `**kwargs` to the `__call__` methods of the transforms being composed.

```
def __call__(self, **data_dict):
    for t in self.transforms:
        data_dict = t(**data_dict)
    return data_dict
```

### Returning tuples
```
# 1. load returns tuple; normalise takes single arg; deform takes image and matrix
t = load(f)
i = normalise(t[0])
t = deform(i, t[1])

# 2. load returns tuple; normalise takes *args, deform takes *args
t = load(f)
t = normalise(*t)
t = deform(t)

# 3. load returns tuple; normalise takes single arg; deform takes image and matrix
i, m = load(f)
i = normalise(i)
i, m = deform(i, m)
```

### Return dicts

```
# 4. load returns dict, normalise takes single arg; deform takes image and matrix and returns dict
d = load(f)
d['image'] = normalise(d['image'])
d = deform(d)

# 5. load returns dict, normalise takes **kwargs, deform takes **kwargs and returns dict#
d = load(f)
d = normalise(d)
d = deform(d)
```

If preprocessor transforms are called as vanilla function calls, the most natural syntax is achieved when we use vanilla python style functions and return multiple values as tuples. The reason that we don't necessarily wish to do this is that a number of frameworks, such as torchvision, tend to provide compositional functionality whereby a list of transforms is put together and passed to a transform compositor, as follows:
```
tx = transforms.Compose([Load(), Normalise(), Deform()])
```
In torchvision this works because all transforms take a single argument at call time (the tensor) and return a single argument after being called. If this cannot be relied upon, then, we need to make clever use of tuples or dictionaries.

```
def normalize(img, **kunused):

  # do work on 'img'

  kunused['img'] = img
  return kunused
```

### Canonical preprocessor formats

Given a dictionary approach, a canonical form for preprocessor functions that pass
through other arguments unaltered will look something like the following:

```
def pre(image, tx, *oargs, **okwargs):
    image = #work on image
    tx = #work on tx

    return {**{'image': a, 'tx': b}, **okwargs}
```


