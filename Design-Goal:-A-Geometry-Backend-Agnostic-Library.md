## Design Goal
### A Geometry Backend Agnostic Library
This design goal allows  a user to choose/add their own geometry backend e.g **CGAL** or **Boost.Geometry**

![geometry_agnostic_design_small.jpg](wiki-attachment:geometry_agnostic_design_small.jpg)

#### Type Definition Flow

![Type Definition Flow.jpg](wiki-attachment:Type%20Definition%20Flow.jpg)

The following steps explain how to use **tulib geometry**
### Step 1: Define the Number Type
```
typedef long double NT;
```
Some Geometry backends like CGAL provide additional number types, for example

```
typedef CGAL::Gmpq NT;
```

**Please note:** Many geometric algorithms lack robustness because of precision problems. Therefore, it is important to use a multi-precision number type.

### Step 2: Define the Dimension 

```
const static int dimension = 2;
```

### Step 3: Parameterize the Geometry Backend
Each Geometry backend in *tulib* has its own traits class that resides in the *tulib_support* namespace. 

#### CGAL
```
template<class NumberType, size_t dimensions,
            typename = requires_valid_CGAL_NT<NumberType> >
    struct CGALTraits{
};
```
#### Boost.Geometry
```
template<class NumberType, size_t dimensions>
    struct BoostGeometryTraits{
};
```
Since, the geometry backend traits class expects a *number type* and *dimension* as its parameters, we parameterize the corresponding geometry backend traits as follows 

#### CGAL
```
typedef tulib_support::CGALTraits<NT, dimensions> CGAL_GeometryBackend;
```
#### Boost.Geometry
```
typedef tulib_support::BoostGeometryTraits<long double,dimensions> Boost_Geometry_Backend;
```

### Step 4: Parameterize **tulib** Geometry Traits
The *TulibGeometryKernel* traits class that resides in the *tulib_core* namespace, maps geometry types from a chosen geometry backend (*CGAL*, *Boost* etc..) to a *tulib* geometry_type. 

```
 template<class WrapperGeometryKernel>
    struct TulibGeometryKernel {
};
```

Therefore, it expects a **wrapper** to the geometry backend. The *wrappers* are part of *tulib* and reside in the *tulib_support* namespace. They have the following structure:

#### CGAL
```
 template<class CGAL_Kernel>
    struct Wrapper_CGAL_Kernel {
};
``` 
#### Boost.Geometry
```
template<class Boost_Kernel>
    struct Wrapper_Boost_Kernel {
};
```
These wrappers get parameterized, in *Step 3*, since they are part of the geometry backend traits class.

Therefor we parameterize *TulibGeometryKernel* as follows:

#### CGAL
```
typedef tulib_core::TulibGeometryKernel<typename CGAL_GeometryBackend::Wrapper_CGAL_Geometry> TulibGeometryKernel;
```

#### Boost.Geometry  
```
typedef tulib_core::TulibGeometryKernel<typename Boost_Geometry_Backend::Wrapper_Boost_Geometry> TulibGeometryKernel;
```
#### GeometryBackendTraits.h
```
//
// Created by Mitra, Aniket on 29/01/2019.
//
#ifndef TULIB_TULIBGEOMETRY_BOOSTBACKEND_H
#define TULIB_TULIBGEOMETRY_BOOSTBACKEND_H

#include "tulib/logging.h"
#if CGAL_BACKEND_ENABLED
#include "tulib/geom/CGALTraits.h"
#else
#include "tulib/geom/BoostGeometryTraits.h"
#endif
#include "tulib/geom/Interface.h"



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
            typedef tulib_support::CGALTraits<NT, dimensions> CGAL_GeometryBackend;
            //Using the Geometry Backend define the Tulib Geometry Kernel
            typedef tulib_core::TulibGeometryKernel<
                    typename CGAL_GeometryBackend::Wrapper_CGAL_Geometry> TulibGeometryKernel;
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
        typedef tulib_support::BoostGeometryTraits<long double,dimensions> Boost_Geometry_Backend;
        //Using the Geometry Backend define the Tulib Geometry Kernel
        typedef tulib_core::TulibGeometryKernel<typename Boost_Geometry_Backend::Wrapper_Boost_Geometry> TulibGeometryKernel;
        //==============================
    #endif
};

#endif //TULIB_TULIBGEOMETRY_BOOSTBACKEND_H

``` 
### Step 5: Instantiate the functor from the **tulib** Geometry Interface   
Once the *tulib* geometry kernel has been parameterized and we have the *tulib* geometry types, we can use these types for construction of geometric objects

*tulib* provides a set of geometric constructions (**limited to what is required by trajectory algorithms**) through the **geometry interface**

The *geometry interface* is a collection of the following functors that reside in the *tulib_core* namespace

#### Interface to Create a tulib Point
```
 template<class GeometryTraits>
    struct MakePoint {
};
```
#### Interface to Create a tulib Line 
```
  template<class GeometryTraits>
    struct MakeLine {
};
```

#### Interface to Create a tulib Segment
```
 template<class GeometryTraits>
    struct MakeSegment{
};
```

#### Interface to Compute Length of a tulib Segment
```
 template<class GeometryTraits>
    struct ComputeLength {
};
```

#### Interface to Create a tulib Polygon
```
 template<class GeometryTraits>
    struct MakePolygon {
};
```

#### Interface to Create a tulib Minimum Enclosing Ball 
```
template<class GeometryTraits>
    struct MakeMinSphere {
};
```

Each of these functors, expects a tulib geometry traits class similar to the one we have defines in **Step 4** 

#### Construct a Point 
```
tulib_core::MakePoint<GeometryKernel::TulibGeometryKernel> make_point;
GeometryKernel::TulibGeometryKernel::Tulib_Point pt = make_point({1,1});
std::cout<<"Point\n";
std::cout << pt;
```


#### Point Example
```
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
    std::array<typename GeometryKernel::TulibGeometryKernel::NT, GeometryKernel::dimensions> p;
    p = {1, 1};
    //p = {1,1,1,1,1,1,1};

    //===================================
    // Create a  Tulib point and print it
    tulib_core::MakePoint<GeometryKernel::TulibGeometryKernel> make_point;
    GeometryKernel::TulibGeometryKernel::Tulib_Point pt = make_point(std::cbegin(p),
                                                     std::cend(p));
    std::cout<<"Point\n";
    std::cout << pt;
    //====================================
    std::cout<<"\n";
    return 0;
}

```

#### Segment Example
```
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

    tulib_core::MakePoint<GeometryKernel::TulibGeometryKernel> make_point;
    GeometryKernel::TulibGeometryKernel::Tulib_Point pt1 = make_point({1,1});
    GeometryKernel::TulibGeometryKernel::Tulib_Point pt2 = make_point({2,2});
    tulib_core::MakeSegment<GeometryKernel::TulibGeometryKernel> make_segment;
    GeometryKernel::TulibGeometryKernel::Tulib_Segment seg =  make_segment(pt1,pt2);

    tulib_core::ComputeLength<GeometryKernel::TulibGeometryKernel> compute_length;
    std::cout<<"Length of the Segment: "<<compute_length(seg)<<std::endl;
    return 0;
}

```

#### Polygon Example
```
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
    std::vector<typename GeometryKernel::TulibGeometryKernel::Tulib_Point> points;

    //===================================
    // Create a  Tulib polygon and print its vertices
    tulib_core::MakePoint<GeometryKernel::TulibGeometryKernel> make_point;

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

    tulib_core::MakePolygon<GeometryKernel::TulibGeometryKernel> make_polygon;

    GeometryKernel::TulibGeometryKernel::Tulib_Polygon polygon = make_polygon(std::cbegin(points),
                                                              std::cend(points));

    std::cout<<"Polygon: "<<std::endl;
    std::cout<<polygon;
    std::cout<<"\n";
    //====================================

    return 0;
}

```


#### MEB Example
```
//
// Created by Mitra, Aniket on 08/01/2019.
//
#include "GeometryBackendTraits.h"
#include "tulib/utils/Iterators.h"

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
    std::vector<typename GeometryKernel::TulibGeometryKernel::Tulib_Point> points;
    std::vector<typename GeometryKernel::TulibGeometryKernel::NT> CenterMinSphere;
    //===================================
    // Create a  Tulib min sphere and print it's center and radius
    tulib_core::MakePoint<GeometryKernel::TulibGeometryKernel> make_point;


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

    tulib_core::MakeMinSphere<GeometryKernel::TulibGeometryKernel> min_sphere;

    GeometryKernel::TulibGeometryKernel::NT radius = min_sphere( std::cbegin(points), std::cend(points),
             tulib_core::tulib_back_insert_iterator(CenterMinSphere) );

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
**Please Note** the use of ```tulib_core::tulib_back_insert_iterator``` in the above example instead of ```std::back_insert_iterator```. This is because tulib checks the value type of an iterator at compile time. For example

```
template<class PointIterator, class CenterIterator,
                typename = tulib_core::requires_random_access_iterator<PointIterator>,
                typename = tulib_core::requires_tulib_point<GeometryTraits,
                        typename PointIterator::value_type>,
                typename = tulib_core::requires_output_iterator<CenterIterator>,
                typename = tulib_core::requires_NT<GeometryTraits,
                        typename CenterIterator::value_type > >
        typename GeometryTraits::NT operator()(PointIterator first,
                                                PointIterator beyond, CenterIterator iter) {
}
```
However, ```std::back_insert_iterator```  does not have a `value_type`

Therefore, *tulib* provides it's custom iterators in ```Iterators.h ``` that can be used in such cases