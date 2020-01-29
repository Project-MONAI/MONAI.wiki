## Preprocessor Design

**Note: the authors of this page understand that 'preprocessor' is a term that some people consider relates primarily to offline preparation of data. This page uses the term preprocessor as a general term for a step of activity that is being carried out on data, either offline or during the execution of a model in any capacity.**

The functionality for preprocessors / transforms is spread across multiple parts of ```pytorch``` and related libraries. ```torchvision``` does a lot of the heavy lifting for data augmentation in the non-medical imaging world, and ```torch.utils.data``` handles sampling approaches:
 * Torchvision doesn't have a fancy underlying base class for image manipulation and only requires that ```__call__``` is implemented
 * Torchvision's preprocessing layers are designed primarily around non-medical computer vision applications
 * ```Sampler```, the base class for all of the torch.utils.data sampler layers similarly descends directly from object and simply requires that ```__iter__``` and ```__len__``` are implemented.

Our design choices are therefore as follows:
 1. Implement preprocessing layers on the core of torchvision
 2. Implement torchvision like functionality
 3. Determine that there is a better way to handle preprocessing that is better suited to medical data

## Design questions

## Key functionality

1. Pre-processing / augmentation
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


### What is 'vanilla' in terms of preprocessors?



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

If preprocessor transforms are called as vanilla function calls, the most natural syntax is achieved when we use vanilla python style functions and return multiple values a tuples. The reason that we don't necessarily wish to do this is that a number of frameworks, such as torchvision, tend to provide compositional functionality whereby a list of transforms is put together and passed to a transform compositor, as follows:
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



