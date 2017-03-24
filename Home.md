# myToolbox Template: #

Matlab is the workhorse for algorithm development, and much of the Authors algorithms begins as a Matlab implementation which subsequently is migrated to C. As part of this flow, a Matlab Mex wrapper is used to develop a Matlab executable version of the c implementation. 

This approach accelerates the Matlab runtime and provides a test-bench to the same C code that is eventually cross-compiled for the target platform. These C-Reference becomes the 'Gold-Standard' for the algorithms and will form the based for subsequent embedded implementations.

