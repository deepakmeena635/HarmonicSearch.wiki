Welcome to the HarmonicSearch wiki!

This repository contains serial and parallel implementation of HarmonySearchAlgorithm.
You can Set parameters inside the file parallel.cu for cuda version and for serial version edit serial.cpp.

what's not working:
* Population cant be set over 1024, it's a limitation of curand api, in most practial scenarios this population size is decent.
* Upper and lower bounds are useless.
