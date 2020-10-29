Welcome to the BeamProfiler wiki!

This application is used to measure the intensity distribution (such as a laser beam profile) by scanning a photodetector (with a small pin-hole in front of it) along 2 orthogonal axis (X and Y) in a given plane along the propagation axis Z. The "scanning" function (along the 3 orthogonal axis X-Y-Z) is performed by 3 linear stages with standard step-motors controlled thru an Arduino controller loaded with Grbl. The application then simply synchronizes the movement of the stages with a DataSpider data-acquisition board, and performs a few basic processing functions such subtracting a background value, and calculating both the centroid and the width (4-Sigma) of the distribution.

The application has 3 major components written in Python:

MainBeamProfiler:
This is the main application window, it includes entries for all parameters, and a display of the graph of the data.

BeamProfiler:
This module has the definition of all the variables (including hardware settings such as COM ports and BDR)) used for the application.

DataProcessing:
This module has some specific functions used by the application. Basic processing functions include subtracting a background value, calculating the centroid and the second-moment width (4-Sigma) of the intensity distribution.

