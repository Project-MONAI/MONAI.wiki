origin: https://github.com/Project-MONAI/MONAI/commit/23384046f53ada90282723bb32b42d91c49db7e3

# What's new -- `MetaTensor`

- New class `MetaTensor`. Stores meta data, image affine, and stack of transforms that have been applied to an image.
- Meta data will now be stored in `MetaTensor`, as opposed to using a dictionary in an adjacent key of the dictionary. This keeps the meta data more closely associated with the principal data, and allows array transforms to be aware (and update) meta data, not just our dictionary transforms.
- Previously, MONAI was fairly agnostic to the use of NumPy arrays and PyTorch tensors in its transforms. With the addition of `MetaTensor`,
Transforms largely use `torch.Tensor`. Input will be converted to `MetaTensor` by default.

## Manipulating `MetaTensor`

A `MetaTensor` can be created with e.g., `img=MetaTensor(torch.ones((1,4,5,6))`, which will use the default meta data (empty), and default affine transformation matrix (identity). These can be altered with input arguments.

With the `MetaTensor` created, the extra information can be accessed as follows:

- Meta data: `img.meta`,
- Affine: `img.affine`, and
- Applied operations (normally the traced/invertible transforms): `img.applied_operations`.

## Inverse array transforms

Previously, only dictionary transforms were invertible. Now, array transforms are, too!

```python
tr = Compose([LoadImage(), AddChannel(), Orientation(), Spacing()])
im = MetaTensor(...)
im_fwd = tr(im)
im_fwd_inv = tr.inverse(im_fwd)
print(im_fwd.applied_operations)  # prints list of invertible transforms
print(im_fwd_inv.applied_operations)  # should be back to 0
```

## Converting to and from `MetaTensor`

Users may, for example, want to use their own transforms which they developed prior to these changes. In a chain of transforms, you may have previously had something like this:

```python
transforms = Compose([
    LoadImaged(), AddChanneld(), MyOwnTransformd(), Spacingd(),
])
```

If `MyOwnTransformd` expects the old type of data structure, then the transform stack can be modified to this:

```python
transforms = Compose([
    LoadImaged(), AddChanneld(), FromMetaTensord(),
    MyOwnTransformd(), ToMetaTensord(), Spacingd(),
])
```

That is to say, you can use `FromMetaTensord` to convert from e.g., `{"img": MetaTensor(...)}` to `{"img": torch.Tensor(...), "img_meta_dict: {...}` and `ToMetaTensord` will do the opposite.

## Batches of `MetaTensor`

The end user should not really need to modify this logic, it is here for interest.

We use a flag inside of the meta data to determine whether a `MetaTensor` is in fact a batch of multiple images. This logic is contained in our `default_collate`:

```python
im1, im2 = MetaTensor(...), MetaTensor(...)
print(im1.meta.is_batch)  # False
batch = default_collate([im1, im2])
print(batch.meta.is_batch)  # True
```

Similar functionality can be seen with the `DataLoader`:
```python
ds = Dataset([im1, im2])
print(ds[0].meta.is_batch)  # False
dl = DataLoader(ds, batch_size=2)
batch = next(iter(dl))
print(batch.meta.is_batch)  # True
```

**We recommend using MONAI's Dataset where possible, as this will use the correct collation method and ensure that MONAI is made aware of when a batch of data is being used or just a single image.**

## Disabling `MetaTensor`

This should ideally be a last resort, but if you are experiencing problems due to `MetaTensor`, `set_track_meta(False)` can be used.

Output will be returned as `torch.Tensor` instead of `MetaTensor`. This won't necessarily match prevoius functionality, as the meta data will no longer be present and so won't be used or stored. Further, more data will be converted from `numpy.ndarray` to `torch.Tensor`.




## Use cases for the migration

### LoadImage

```py
loader = LoadImage(dtype=np.float32, image_only=True)
image, metadata = loader(train_data_dicts[0]["image"])
print(f"image shape: {image.shape}")
print(f"image affine:\n{metadata['affine']}")
print(f"image pixdim:\n{metadata['pixdim']}")
```

`LoadImage` transform's `image_only` parameter should be `True`, because `image` has a meta dictionary. The above example will give:
```
---------------------------------------------------------------------------
ValueError                                Traceback (most recent call last)
Input In [17], in <cell line: 1>()
----> 1 image, metadata = loader(train_data_dicts[0]["image"])
      2 # print(f"input: {train_data_dicts[0]['image']}")
      3 print(f"image shape: {image.shape}")

ValueError: too many values to unpack (expected 2)
```

To fix this, either set `image_only=False` or remove `metadata`: `image, metadata = loader(train_data_dicts[0]["image"])`.

### Reading the metadict

`data_dict['image_meta_dict']['pixdim']`

This field after `LoadImaged` doesn't exist. The updated command is: `data_dict['image'].pixdim`, or set `LoadImageD(..., image_only=True`.

### EnsureTyped
This transform will by default remove the metadata (by converting MetaTensors into tensors).
To fix this, simply remove `EnsureTyped` from the preprocessing transforms.

```
---------------------------------------------------------------------------
KeyError                                  Traceback (most recent call last)
File ~/Documents/MONAI/monai/transforms/transform.py:89, in apply_transform(transform, data, map_items, unpack_items, log_stats)
     88         return [_apply_transform(transform, item, unpack_items) for item in data]
---> 89     return _apply_transform(transform, data, unpack_items)
     90 except Exception as e:

File ~/Documents/MONAI/monai/transforms/transform.py:53, in _apply_transform(transform, parameters, unpack_parameters)
     51     return transform(*parameters)
---> 53 return transform(parameters)

File ~/Documents/MONAI/monai/transforms/post/dictionary.py:641, in Invertd.__call__(self, data)
    640 else:
--> 641     transform_info = d[InvertibleTransform.trace_key(orig_key)]
    642     meta_info = d.get(orig_meta_key or f"{orig_key}_{meta_key_postfix}", {})

KeyError: 'img_transforms'

The above exception was the direct cause of the following exception:

RuntimeError                              Traceback (most recent call last)
Input In [8], in <cell line: 11>()
     18 data["seg"] = labels
     20 # decollate the batch data into list of dictionaries, every dictionary maps to an input data
---> 21 data = [postprocessing(i) for i in decollate_batch(data)]
     22 # extract a list of `prections` and a list of `labels` with the `from_engine` utility
     23 pred, y = from_engine(["pred", "seg"])(data)

Input In [8], in <listcomp>(.0)
     18 data["seg"] = labels
     20 # decollate the batch data into list of dictionaries, every dictionary maps to an input data
---> 21 data = [postprocessing(i) for i in decollate_batch(data)]
     22 # extract a list of `prections` and a list of `labels` with the `from_engine` utility
     23 pred, y = from_engine(["pred", "seg"])(data)

File ~/Documents/MONAI/monai/transforms/compose.py:173, in Compose.__call__(self, input_)
    171 def __call__(self, input_):
    172     for _transform in self.transforms:
--> 173         input_ = apply_transform(_transform, input_, self.map_items, self.unpack_items, self.log_stats)
    174     return input_

File ~/Documents/MONAI/monai/transforms/transform.py:113, in apply_transform(transform, data, map_items, unpack_items, log_stats)
    111     else:
    112         _log_stats(data=data)
--> 113 raise RuntimeError(f"applying transform {transform}") from e

RuntimeError: applying transform <monai.transforms.post.dictionary.Invertd object at 0x7f30ad114310>
```

### Converting types

```
---------------------------------------------------------------------------
AttributeError                            Traceback (most recent call last)
Input In [16], in <cell line: 7>()
      5 plt.subplot(1, 2, 2)
      6 plt.title("label")
----> 7 plt.imshow(new_seg[0].astype(int))
      8 plt.show()

AttributeError: 'MetaTensor' object has no attribute 'astype'
```

To fix this, add `new_seg[0].numpy().astype(int)`