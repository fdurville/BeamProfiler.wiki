Welcome to the BeamProfiler wiki!

This application is used to measure the intensity distribution (such as a laser beam profile) by scanning a photodetector (with a small pin-hole in front of it) along 2 orthogonal axis (X and Y) in a given plane. The "scanning" function is performed by 2 linear stages with standard step-motors controlled thru an Arduino controller loaded with Grbl. The application then synchronizes the movement of the stages with a DataSpider data-acquisition board.

The application has 3 major components written in Python:

MainBeamProfiler:
This is the main application window, it includes entries for all parameters, and a display of the graph of the data.

BeamProfiler:
This module has all the variables (including hardware settings such as COM ports and BDR)) used for the application.

DataProcessing:
This module has some specific functions used by the application. Basic processing functions include subtracting a background value, calculating the centroid and the second-moment width (4-Sigma) of the intensity distribution.

