## Preprocessor Design

The functionality for preprocessors / transforms is spread across multiple parts of ```pytorch``` and related libraries. ```torchvision``` does a lot of the heavy lifting for data augmentation and ```torch.utils.data``` handles sampling approaches:
 * Torchvision doesn't have a fancy underlying base class for image manipulation and only requires that ```__call__``` is implemented
 * ```Sampler```, the base class for all of the torch.utils.data sampler layers similarly descends directly from object and simply requires that ```__iter__``` and ```__len__``` are implemented.

This unsophisticated approach allows us to potentially build some very useful functionality on top of the vanilla torch/torchvision functionality.

## Design questions

### What is 'vanilla' in terms of preprocessors?

### Returning tuples
```
# load returns tuple; normalise takes single arg; deform takes image and matrix
t = load(f)
i = normalise(t[0])
t = deform(i, t[1])

# load returns tuple; normalise takes *args, deform takes *args
t = load(f)
t = normalise(*t)
t = deform(t)

# load returns tuple; normalise takes single arg; deform takes image and matrix
i, m = load(f)
i = normalise(i)
i, m = deform(i, m)
```

### Return dicts

```
# load returns dict, normalise takes single arg; deform takes image and matrix and returns dict
d = load(f)
d['image'] = normalise(d['image'])
d = deform(d)

# load returns dict, normalise takes **kwargs, deform takes **kwargs and returns dict#
d = load(f)
d = normalise(d)
d = deform(d)
```

