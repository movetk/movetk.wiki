
## Integration of Map Matching

- Discussed whether to integrate map matcher into MoveTK, consensus is to add tutorials and/or documentation on how to interface with the most common mapmatchers line grasshopper and Valhalla.
- Related to map matching, there is a need to provide a network/graph representation for some algorithms into MoveTK.
- The suggestion was to pick one algorithm as a first use case to guild development, as MoveTK would need to need a proper representation of weights/edges. The question is, how can MoveTK have such a data structure?
- Discussion around which graph library to support as there is some existing support for boost graph, suggestion to look into other libraries such as igraph.
- Aniket suggested that MoveTK could follow a similar design pattern as the existing geometric backend.
- Provide a generic specification to the graph: in terms of operators/representation as a concept
- There is a need to support a geometric representation of edges

## New Algorithms

- The algorithm list on repo wiki is current.
- Next to add: continuous [Fréchet](https://github.com/heremaps/movetk/issues/21) / Hausdorff
- Looking for a library to support an algebraic representation of curves, however, currently using polyline approximation of curves
- [Weak/Strong Fréchet](https://github.com/heremaps/movetk/issues/20)
  - Looking for a parameter search algorithm, Aniket found one, contacted the author, but did not get a response.

## [Python Bindings](https://github.com/heremaps/movetk/issues/16)

- Aniket presented details for supporting python bindings to movetk and highlight the reasoning around using pybind.
- Demoed the buffer support for shared memory access
- Talked about needing different versions of the binding for each of the backends
- Next step write a binding for probe data structure