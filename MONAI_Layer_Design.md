# Layer design

*This page is a work in progress. For now, please look at the [layer design](MONAI_Layer_Design_Discussion) and [layer factory design](MONAI_Layer_Factory_Design_Discussion) discussion pages for this topic.*

# Introduction

MONAI's layer design is essentially identical to pytorch, so if you are used to writing layers for pytorch you know how to write layers for MONAI. MONAI adds a single additional aspect to layer writing; the idea of layer factories so that dimension-agnostic networks can be built.

## Pytorch conventions for dimensions

Pytorch appears to only have soft conventions on when a layer is dimension agnostic or not. As much as possible, MONAI adheres to these conventions:

 * Activation functions are not dimension-specific, unless they don't flatten the output
   * See [Softmax](https://pytorch.org/docs/stable/nn.html#softmax) and [Softmax2d](https://pytorch.org/docs/stable/nn.html#softmax2d)
 * Convolutions are always dimension-specific
   * [Fold](https://pytorch.org/docs/stable/nn.html#fold) and [unfold](https://pytorch.org/docs/stable/nn.html#unfold) are not
 * Pooling layers are always dimension-specific
 * Padding layers are always dimension-specific
 * Normalisation layers may be dimension-specific or dimension-agnostic
 * Recurrent layers are dimension-agnostic
