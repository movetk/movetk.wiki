|Test ID|Algorithm| Test Description | Interface |Test Case|Input | Expected Output|
|---------|---------|---------|---------|---------|---------|---------|
|[is_valid_dist_point_seg](https://github.com/heremaps/movetk/blob/master/tests/test_squared_distance.cpp)|[Squared Distance](https://github.com/heremaps/movetk/blob/master/src/include/movetk/metric/DistanceInterface.h)|Calculate distance between a point and a segment| ```ComputeSquaredDistance<GeometryTraits,Norm >```|Distance when point lies to the right of the segment |[tc_input_1](https://github.com/heremaps/movetk/blob/test-suite/docs/images/test_suite/squared_distance/squared_distance_tc1.png)|3.86|
|||||Distance when point lies above the segment|[tc_input_2](https://github.com/heremaps/movetk/blob/test-suite/docs/images/test_suite/squared_distance/squared_distance_tc2.png)|3.32|
|||||Distance when point lies to the left of the segment|[tc_input_3](https://github.com/heremaps/movetk/blob/test-suite/docs/images/test_suite/squared_distance/squared_distance_tc3.png)|4.546|

