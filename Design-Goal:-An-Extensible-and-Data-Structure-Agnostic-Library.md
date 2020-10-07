# Types

A type is a representation of abstract ideas (_concepts_) in their essential features and relations. For example
* Probe : a collection of attributes
* Trajectory : a collection of probes
* Node of a tree : a (value, link) pair
* A point in n-dimensions : an collection of n numbers
* 𝐿<sub>p</sub> Norm  : a function that assigns length to a vector
* Planar Wedge : intersection of two half-planes
* Free space diagram : intersection of a square and an ellipse in 𝐿<sub>2</sub> whereas intersection of a square and a parallelogram in 𝐿<sub>1</sub> or 𝐿<sub>∞</sub>

# Algebra of Types

* Define a concept as a set of abstract requirements. For example,
  1. a trajectory is constructible, sortable, iterable, mergable etc.
  1. a point is constructible, iterable, sortable, additive etc.
* Model a type to satisfy those requirements
  1. A type that defines the ≤ operator is a model of the sortable concept
  2. A type that defines the + operator is a model of the additive concept
* Use C++ features like
  1. Templates to create abstract types
  1. Operator Overloading to define operations on types
  1. Type Checks to check whether a type models a concept

# Concept of a Probe

![](https://github.com/heremaps/movetk/blob/master/docs/images/probe_as_a_concept.png)

* A collection of attributes of heterogenous types
* Different data sources may have 
   1. Different set of attributes
   1. Different attribute types
* Processing pipeline may require only a subset of attributes
* Need for 
   1. Decoupling of the probe data structure from the probe format 
   1. A probe format template that is easily adaptable/extensible  

# Concept of a Trajectory
![](https://github.com/heremaps/movetk/blob/master/docs/images/trajectory_as_a_concept.png)

* A collection of probes
* Can be grouped/split by attribute value
* Can be sorted by attribute value
* Each group/split should be iterable
  1. column-wise (i.e by attribute)
  1. row-wise (i.e by probe)
* Facilitates addition/deletion of attributes

