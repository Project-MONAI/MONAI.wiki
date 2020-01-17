Pytorch is very much unopinionated in how networks are defined. It provides ```nn.Module``` as a base class from which to create a network, and a few methods that must be implemented, but there is no prescribed pattern for initialising networks. As such, network design is something that we should agree on for MONAI based on what we view as best practice, and which doesn't break the MONAI design philosophy without good reason.

It is also an excellent opportunity to provide a set of conventions and helper technologies that work around the difficulties of defining flexible and powerful network implementations. Although trivial, inflexible network implementations are easy enough, we can give users a toolset that makes it much easier to build well-engineered, flexible networks.

### Sub-topics

 * Defining layered networks
 * Iterative to recursive layer mappers
 * Layer factories

## Networks

### Overview

Networks are a place in the design where a number of design decisions converge. They represent a choke point in the design where any issues around the design of layers and layer factories will manifest in issues when trying to find reusable elements to networks. There are a number of design areas to consider
Networks represent a major design opportunity; pytorch just provides Module, which must be overridden and its undemanding API implemented. This leaves a lot of room for defining some useful 'best practice' patterns for constructing new networks in MONAI:
* Network API conventions & configurability
* Network structural abstractions
  * Sequential
  * Nested
  * Customisation points
  
### Discussion
 * Structural abstractions
   * **BenM**:
     * One area that we might consider is whether there are useful abstractions that can make it easier for implementors to create nested networks
       * Ptproto has a very elegant way of creating unets, for example
         * We might be able to factor out the structural essence of the the nested unet design so that it is just a matter of parameterising it with blocks for diffent functions:
           * Convolutional blocks
           * Downsampling & Upsampling blocks
           * Skip connections
       * Structural customisation points
         * For structural patterns to be useful, we would need to have all of the necessary customisation points available
           * Specification of particular blocks is one thing, but there are other dimensions to this, such as adaptivity on a per-step / per-epoch basis
           * A proper list needs to be enumerated