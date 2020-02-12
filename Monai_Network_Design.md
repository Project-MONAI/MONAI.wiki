# Networks

## Overview

Networks are a place in the design where a number of design decisions converge. They represent a choke point in the design where any issues around the design of layers and layer factories will manifest in issues when trying to find reusable elements to networks.

Network functionality represents a major design opportunity for MONAI. Pytorch is very much unopinionated in how networks are defined. It provides `Module` as a base class from which to create a network, and a few methods that must be implemented, but there is no prescribed pattern nor much helper functionality for initialising networks. This leaves a lot of room for defining some useful 'best practice' patterns for constructing new networks in MONAI. Although trivial, inflexible network implementations are easy enough, we can give users a toolset that makes it much easier to build well-engineered, flexible networks, and demonstrate their value by committing to use them in the networks that we build

### Sub-topics

* Network API conventions & configurability
  * Defining 'dimension-agnostic' networks
* Network architecture
 * Handling pytorch complexities
   * Use of `Sequential`
   * Use of `__setattr__`
 * Structural composition
   * Conventions for defining layered networks
   * Iterative definition fed to recursive layer definition
   * Use of factories to specify interchangable components
 * Shape helpers
  
## Discussion
 * Structural abstractions
   * **BenM**:
     * One area that we might consider is whether there are useful abstractions that can make it easier for implementors to create nested networks
       * Ptproto has a very elegant way of creating unets, for example
         * We might be able to factor out the structural essence of the the nested unet design so that it is just a matter of parameterising it with blocks for different functions:
           * Convolutional blocks
           * Downsampling & Upsampling blocks
           * Skip connections
       * Structural customisation points
         * For structural patterns to be useful, we would need to have all of the necessary customisation points available
           * Specification of particular blocks is one thing, but there are other dimensions to this, such as adaptivity on a per-step / per-epoch basis
           * A proper list needs to be enumerated