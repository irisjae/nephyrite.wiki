Nephyrite reimagines what UI programming is supposed to be like.

To do this, we need:
- Seamlessly:
  - Transform UI design into high-quality, functional code
  - Remake code into UI design format
- Render efficiently
  - Record all possible transformations/permutations of components
  - Produce optimal image caching
- (Hopefully) Be extensible

Consequently, we need:
- An interface for the design format
- A mechanism to identify the independent basis and the dependent vectors in the design
