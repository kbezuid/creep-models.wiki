The Goldhoff-Sherby approach is similar to the [Manson-Haferd](https://github.com/cabezuidenhout/creep-models/wiki/Manson-Haferd) method with the difference being that the constructed iso-stress lines will converge to a point ![gsparams](https://latex.codecogs.com/gif.latex?log%28t_a%29%2C%5Cfrac%7B1%7D%7BT_a%7D) instead of ![mhparams](https://latex.codecogs.com/gif.latex?log(t_a),&space;T_a). The Goldhoff-Sherby is given by:

![gseq](https://latex.codecogs.com/gif.latex?P_%7BGS%7D%20%3D%20f%28%5Csigma%29%20%3D%20%5Cfrac%7Blog%28t%29-log%28t_a%29%7D%7B%5Cfrac%7B1%7D%7BT%7D-%5Cfrac%7B1%7D%7BT_a%7D%7D)

The prodecure are similar to those in [Manson-Haferd](https://github.com/cabezuidenhout/creep-models/wiki/Manson-Haferd), however the extrapolated iso-stress lines ![logt](https://latex.codecogs.com/gif.latex?log(t)) vs ![1/T](https://latex.codecogs.com/gif.latex?%5Cfrac%7B1%7D%7BT%7D) are used.

After Goldhoff-Sherby are obtained, a mastercurve in the form :  
![mc](https://latex.codecogs.com/gif.latex?f%28%5Csigma%29%20%3D%20A%20&plus;%20Blog%28%5Csigma%29%20&plus;%20Clog%5E2%28%5Csigma%29%20&plus;%20Dlog%5E3%28%5Csigma%29%20&plus;%20Elog%5E4%28%5Csigma%29)  
is fitted to either only the iso-stress data or all the creep data, depending on the user choice