## Design Goal
### A Geometry Backend Agnostic Library
This design goal allows  a user to choose/add their own geometry backend e.g **CGAL** or **Boost.Geometry**

![geometry agnostic backend](https://github.com/heremaps/movetk/blob/master/docs/images/geomety_agnostic_backend_main_design.png)

#### Type Definition Flow

![type definition flow](https://github.com/heremaps/movetk/blob/master/docs/images/type_definition_flow.png)

The following steps explain how to use **MoveTK geometry**
### Step 1: Define the Number Type
```cpp
typedef long double NT;
```
Some Geometry backends like CGAL provide additional number types, for example

```cpp
typedef CGAL::Gmpq NT;
```

**Please note:** Many geometric algorithms lack robustness because of precision problems. Therefore, it is important to use a multi-precision number type.

### Step 2: Define the Dimension 

```cpp
const static int dimension = 2;
```

### Step 3: Parameterize the Geometry Backend
Each Geometry backend in *MoveTK* has its own traits class that resides in the *movetk_support* namespace. 

#### CGAL
```cpp
template<class NumberType, size_t dimensions,
            typename = requires_valid_CGAL_NT<NumberType> >
    struct CGALTraits{
};
```
#### Boost.Geometry
```cpp
template<class NumberType, size_t dimensions>
    struct BoostGeometryTraits{
};
```
Since, the geometry backend traits class expects a *number type* and *dimension* as its parameters, we parameterize the corresponding geometry backend traits as follows 

#### CGAL
```cpp
typedef movetk_support::CGALTraits<NT, dimensions> CGAL_GeometryBackend;
```
#### Boost.Geometry
```cpp
typedef movetk_support::BoostGeometryTraits<long double,dimensions> Boost_Geometry_Backend;
```

### Step 4: Parameterize **movetk** Geometry Traits
The *MovetkGeometryKernel* traits class that resides in the *movetk_core* namespace, maps geometry types from a chosen geometry backend (*CGAL*, *Boost* etc..) to a *movetk* geometry_type. 

```cpp
 template<class WrapperGeometryKernel>
    struct MovetkGeometryKernel {
};
```

Therefore, it expects a **wrapper** to the geometry backend. The *wrappers* are part of *MoveTK* and reside in the *movetk_support* namespace. They have the following structure:

#### CGAL
```cpp
 template<class CGAL_Kernel>
    struct Wrapper_CGAL_Kernel {
};
``` 
#### Boost.Geometry
```cpp
template<class Boost_Kernel>
    struct Wrapper_Boost_Kernel {
};
```
These wrappers get parameterized, in *Step 3*, since they are part of the geometry backend traits class.

Therefor we parameterize *MovetkGeometryKernel* as follows:

#### CGAL
```cpp
typedef movetk_core::MovetkGeometryKernel<typename CGAL_GeometryBackend::Wrapper_CGAL_Geometry> MovetkGeometryKernel;
```

#### Boost.Geometry  
```cpp
typedef movetk_core::MovetkGeometryKernel<typename Boost_Geometry_Backend::Wrapper_Boost_Geometry> MovetkGeometryKernel;
```
#### GeometryBackendTraits.h
```cpp
//
// Created by Mitra, Aniket on 29/01/2019.
//
#ifndef MOVETK_MOVETKGEOMETRY_BOOSTBACKEND_H
#define MOVETK_MOVETKGEOMETRY_BOOSTBACKEND_H

#include "movetk/logging.h"
#if CGAL_BACKEND_ENABLED
#include "movetk/geom/CGALTraits.h"
#else
#include "movetk/geom/BoostGeometryTraits.h"
#endif
#include "movetk/geom/Interface.h"



struct GeometryKernel {

    #if CGAL_BACKEND_ENABLED
            //==============================
            // Define the Number Type
            // For the CGAL backend,
            // One can choose from the
            // following number types
            typedef long double NT;
            //typedef CGAL::Mpzf NT;
            //typedef CGAL::Gmpfr NT;
            //typedef CGAL::Gmpq NT;
            //==============================

            //==============================
            // Define the Dimensions
            // It is possible to choose
            // a higher dimension
            const static  size_t dimensions = 2;
            //const size_t dimensions = 7;
            //==============================

            //==============================
            // Define the Geometry Backend
            typedef movetk_support::CGALTraits<NT, dimensions> CGAL_GeometryBackend;
            //Using the Geometry Backend define the Movetk Geometry Kernel
            typedef movetk_core::MovetkGeometryKernel<
                    typename CGAL_GeometryBackend::Wrapper_CGAL_Geometry> MovetkGeometryKernel;
    #else
        //==============================
        // Define the Number Type
        // For the Boost Backend
        typedef long double NT;
        //==============================

        //==============================
        // Define the Dimensions
        // It is possible to choose
        // a higher dimension
        // Note: Boost Geometry Adapter supports geometry in two
        // dimensions only
        const static size_t dimensions = 2;
        //==============================

        //==============================
        // Define the Geometry Backend
        typedef movetk_support::BoostGeometryTraits<long double,dimensions> Boost_Geometry_Backend;
        //Using the Geometry Backend define the Movetk Geometry Kernel
        typedef movetk_core::MovetkGeometryKernel<typename Boost_Geometry_Backend::Wrapper_Boost_Geometry> MovetkGeometryKernel;
        //==============================
    #endif
};

#endif //MOVETK_MOVETKGEOMETRY_BOOSTBACKEND_H

``` 
### Step 5: Instantiate the functor from the **movetk** Geometry Interface   
Once the *movetk* geometry kernel has been parameterized and we have the *movetk* geometry types, we can use these types for construction of geometric objects

*movetk* provides a set of geometric constructions (**limited to what is required by trajectory algorithms**) through the **geometry interface**

The *geometry interface* is a collection of the following functors that reside in the *movetk_core* namespace

#### Interface to Create a MoveTK Point
```cpp
 template<class GeometryTraits>
    struct MakePoint {
};
```
#### Interface to Create a MoveTK Line 
```cpp
  template<class GeometryTraits>
    struct MakeLine {
};
```

#### Interface to Create a MoveTK Segment
```cpp
 template<class GeometryTraits>
    struct MakeSegment{
};
```

#### Interface to Compute Length of a MoveTK Segment
```cpp
 template<class GeometryTraits>
    struct ComputeLength {
};
```

#### Interface to Create a MoveTK Polygon
```cpp
 template<class GeometryTraits>
    struct MakePolygon {
};
```

#### Interface to Create a MoveTK Minimum Enclosing Ball 
```cpp
template<class GeometryTraits>
    struct MakeMinSphere {
};
```

Each of these functors, expects a MoveTK geometry traits class similar to the one we have defines in **Step 4** 

#### Construct a Point 
```cpp
movetk_core::MakePoint<GeometryKernel::MovetkGeometryKernel> make_point;
GeometryKernel::MOVETKGeometryKernel::MovetkPoint pt = make_point({1,1});
std::cout<<"Point\n";
std::cout << pt;
```


#### Point Example
```cpp
//
// Created by Mitra, Aniket on 08/01/2019.
//

#include "GeometryBackendTraits.h"

int main(int argc, char **argv) {
#if CGAL_BACKEND_ENABLED
    std::cerr<<"Using CGAL Backend for Geometry\n";
#else
    std::cerr<<"Using Boost Backend for Geometry\n";
#endif

    //==============================

    //==============================
    // Declare the data structure that  contains a point.
    // This is a temporary store. Can be overwritten
    // every time a new point needs to be created
    // One can use any stl container that supports a random access
    // iterator
    std::array<typename GeometryKernel::MOVETKGeometryKernel::NT, GeometryKernel::dimensions> p;
    p = {1, 1};
    //p = {1,1,1,1,1,1,1};

    //===================================
    // Create a  Movetk point and print it
    movetk_core::MakePoint<GeometryKernel::MovetkGeometryKernel> make_point;
    GeometryKernel::MovetkGeometryKernel::MovetkPoint pt = make_point(std::cbegin(p),
                                                     std::cend(p));
    std::cout<<"Point\n";
    std::cout << pt;
    //====================================
    std::cout<<"\n";
    return 0;
}

```

#### Segment Example
```cpp
//
// Created by Mitra, Aniket on 30/01/2019.
//
#include "GeometryBackendTraits.h"



int main(int argc, char **argv){
#if CGAL_BACKEND_ENABLED
    std::cerr<<"Using CGAL Backend for Geometry\n";
#else
    std::cerr<<"Using Boost Backend for Geometry\n";
#endif

    movetk_core::MakePoint<GeometryKernel::MovetkGeometryKernel> make_point;
    GeometryKernel::MovetkGeometryKernel::MovetkPoint pt1 = make_point({1,1});
    GeometryKernel::MovetkGeometryKernel::MovetkPoint pt2 = make_point({2,2});
    movetk_core::MakeSegment<GeometryKernel::MovetkGeometryKernel> make_segment;
    GeometryKernel::MovetkGeometryKernel::MovetkSegment seg =  make_segment(pt1,pt2);

    movetk_core::ComputeLength<GeometryKernel::MovetkGeometryKernel> compute_length;
    std::cout<<"Length of the Segment: "<<compute_length(seg)<<std::endl;
    return 0;
}

```

#### Polygon Example
```cpp
//
// Created by Mitra, Aniket on 08/01/2019.
//
#include "GeometryBackendTraits.h"

int main(int argc, char **argv) {
#if CGAL_BACKEND_ENABLED
    std::cerr<<"Using CGAL Backend for Geometry\n";
#else
    std::cerr<<"Using Boost Backend for Geometry\n";
#endif


    //==============================
    // Declare the data structure that will hold a set of points
    // One can use any stl container that supports a random access
    // iterator
    std::vector<typename GeometryKernel::MovetkGeometryKernel::MovetkPoint> points;

    //===================================
    // Create a  Movetk polygon and print its vertices
    movetk_core::MakePoint<GeometryKernel::MovetkGeometryKernel> make_point;

    points.push_back(make_point({1,1}));

    std::cout<<"Point 1:"<<std::endl;
    std::cout << points.back();
    std::cout << std::endl;

    points.push_back(make_point({2,2}));

    std::cout<<"Point 2:"<<std::endl;
    std::cout << points.back();
    std::cout << std::endl;

    points.push_back(make_point({3,3}));

    std::cout<<"Point 3: "<<std::endl;
    std::cout << points.back();
    std::cout << std::endl;

    movetk_core::MakePolygon<GeometryKernel::MovetkGeometryKernel> make_polygon;

    GeometryKernel::MovetkGeometryKernel::MovetkPolygon polygon = make_polygon(std::cbegin(points),
                                                              std::cend(points));

    std::cout<<"Polygon: "<<std::endl;
    std::cout<<polygon;
    std::cout<<"\n";
    //====================================

    return 0;
}

```


#### MEB Example
```cpp
//
// Created by Mitra, Aniket on 08/01/2019.
//
#include "GeometryBackendTraits.h"
#include "movetk/utils/Iterators.h"

int main(int argc, char **argv) {
#if CGAL_BACKEND_ENABLED
    std::cerr<<"Using CGAL Backend for Geometry\n";
#else
    std::cerr<<"Using Boost Backend for Geometry\n";
#endif

    std::cout.setf(std::ios::fixed);

    //==============================
    // Declare the data structure that will hold a set of points
    // One can use any stl container that supports a random access
    // iterator
    std::vector<typename GeometryKernel::MovetkGeometryKernel::MovetkPoint> points;
    std::vector<typename GeometryKernel::MovetkGeometryKernel::NT> CenterMinSphere;
    //===================================
    // Create a  Movetk min sphere and print it's center and radius
    movetk_core::MakePoint<GeometryKernel::MovetkGeometryKernel> make_point;


    points.push_back(make_point({1, 1}));

    std::cout<<"Point 1:"<<std::endl;
    std::cout << points.back();
    std::cout << std::endl;

    points.push_back(make_point({2, 2}));

    std::cout<<"Point 2:"<<std::endl;
    std::cout << points.back();
    std::cout << std::endl;

    points.push_back(make_point({3, 3}));

    std::cout<<"Point 3: "<<std::endl;
    std::cout << points.back();
    std::cout << std::endl;

    movetk_core::MakeMinSphere<GeometryKernel::MovetkGeometryKernel> min_sphere;

    GeometryKernel::MovetkGeometryKernel::NT radius = min_sphere( std::cbegin(points), std::cend(points),
             movetk_core::movetk_back_insert_iterator(CenterMinSphere) );

    std::cout<<"Radius: "<<std::endl;
    std::cout<<radius<<std::endl;

    std::cout<<"Center: "<<std::endl;
    auto it = std::cbegin(CenterMinSphere);
    while ( it != std::cend(CenterMinSphere) ){
        std::cout<<*it;
        std::cout<<" ";
        it++;
    }
    //====================================
    std::cout<<"\n";
    return 0;
}

```
**Please Note** the use of ```movetk_core::movetk_back_insert_iterator``` in the above example instead of ```std::back_insert_iterator```. This is because movetk checks the value type of an iterator at compile time. For example

```cpp
template<class PointIterator, class CenterIterator,
                typename = movetk_core::requires_random_access_iterator<PointIterator>,
                typename = movetk_core::requires_movetk_point<GeometryTraits,
                        typename PointIterator::value_type>,
                typename = movetk_core::requires_output_iterator<CenterIterator>,
                typename = movetk_core::requires_NT<GeometryTraits,
                        typename CenterIterator::value_type > >
        typename GeometryTraits::NT operator()(PointIterator first,
                                                PointIterator beyond, CenterIterator iter) {
}
```
However, ```std::back_insert_iterator```  does not have a `value_type`

Therefore, *movetk* provides it's custom iterators in ```Iterators.h ``` that can be used in such cases
