This document contains the design choices for [Python Bindings for MoveTK](https://github.com/heremaps/movetk/issues/16)

- CGAL uses SWIG for [python bindings](https://github.com/CGAL/cgal-swig-bindings/wiki)
- The [python bindings](http://gudhi.gforge.inria.fr/python/latest/#) for GUDHI
- The [project](https://github.com/mrzv/dionysus) that computes persistent homology uses [PyBind11](https://github.com/mrzv/dionysus)
- [Binder](https://cppbinder.readthedocs.io/en/latest/about.html) is a tool for automatic generation of python bindings for C++11 projects using Pybind11
- Binding [template functions](https://github.com/pybind/pybind11/issues/1667)
- [Tutorial](https://ep2017.europython.eu/media/conference/slides/pybind11-seamless-operability-between-c11-and-python.pdf) on PyBind11

The possible  options are 
  - Boost.Python
  - SWIG
  - PyBind11

PyBind11 seems to be  heavily influenced by Boost.Python and seems to be targeted towards c++11, c++14 and C++17 language features with support for iterators , ranges, lambdas....

Similarly, the  advantage of PyBind11 over SWIG seems to be that bindings with PyBind11 results with much simpler and easier to debug code. Also SWIG's auto generated code seems to be not optimal  for performance . Last year a [RFC](https://github.com/av8ramit/community/blob/f51a45d921a5ba63e4cf40f27a3887026c5f994a/rfcs/20190208-pybind11.md)  was submitted to migrate the bindings in tensorflow from SWIG to PyBind11
