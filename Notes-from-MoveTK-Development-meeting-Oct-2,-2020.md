
## [Integration of Map Matching](https://github.com/heremaps/movetk/issues/25)

- Discussed whether to integrate map matcher into MoveTK, consensus is to add tutorials and/or documentation on how to interface with the most common mapmatchers like grasshopper and Valhalla.
- Related to map matching, there is a need to provide a network/graph representation for some algorithms into MoveTK.
- The suggestion was to pick one algorithm as a first use case to guide development, as MoveTK would need to need a proper representation of a network (wherein the graph has a corresponding geometric representation as well). The question is, how can MoveTK have such a data structure?
  - It was suggested that MoveTK could follow a similar design pattern as the existing geometric backend. Provide a generic specification to the graph: in terms of operators/representation as a concept
- Discussion around which graph library to support as there is some existing support for boost graph, suggestion to look into other libraries such as igraph.

## New Algorithms

- The algorithm list on repo wiki is current.
- Fréchet & Hausdorff Metric
  - Continuous [Fréchet](https://github.com/heremaps/movetk/issues/21) / Hausdorff 
  - Algebraic representation of curves: Continuous  Fréchet Metric assumes piecewise linearity and continuous Hausdorff metric can be calculated with polygonal chain approximation
   - [Weak Fréchet](https://github.com/heremaps/movetk/issues/20)
   - Continuous  Fréchet Metric requires a parametric search algorithm, found one [here](https://github.com/rwvo/parametric_search) , contacted the author, but did not get a response.
   - Current implementations of Fréchet will use binary search

## [Python Bindings](https://github.com/heremaps/movetk/issues/16)

- Presentation of plan for supporting python bindings to movetk and highlight the reasoning around using pybind. [See](https://github.com/heremaps/movetk/wiki/RFC1:-Python-Bindings-for-MoveTK)
- Demo for creating a ```MovetkPoint``` in  python wherein the binding uses buffer protocol for shared memory access. [See](https://github.com/heremaps/movetk/issues/16#issuecomment-701604482)
- Discussion about needing different versions of the binding for each of the backends. [See](https://github.com/heremaps/movetk/issues/26)  
- Next step write a binding for probe data structure. [See](https://github.com/heremaps/movetk/issues/27)