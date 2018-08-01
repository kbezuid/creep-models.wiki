The Manson-Haderd creep model is a traditional power law creep model, that uses a linear time-temperature relationship.

The Manson-Haferd model assumes that the logarithm of time varies linearly with temperature at a constant initial stress.

![Manson-Haferd Equation](https://latex.codecogs.com/gif.latex?P_{MH}&space;=&space;f(\sigma)&space;=&space;\frac{log(t)-log(t_a)}{T-T_a})

![Parameters](https://latex.codecogs.com/gif.latex?P_{MH}&space;,&space;t_a,&space;T_a) are the Manson-Haferd paramter, time and temperature contants , respectively. ![T](https://latex.codecogs.com/gif.latex?t) refers to either the time to fracture or to a predefined strain level.

The parameters ![MHParameters](https://latex.codecogs.com/gif.latex?log(t_a),&space;T_a) are obtained by determining the least square point of intersection of the extrapolated iso-stress lines ![logt](https://latex.codecogs.com/gif.latex?log(t)) vs ![T](https://latex.codecogs.com/gif.latex?T). The iso-stress lines used are fitted to the data by linear regression in the form ![fit](https://latex.codecogs.com/gif.latex?log%28t%29%20%3D%20mT%20&plus;%20c)

After the Manson-Haferd parameters are obtained, a mastercurve in the form :  
![mc](https://latex.codecogs.com/gif.latex?f%28%5Csigma%29%20%3D%20A%20&plus;%20Blog%28%5Csigma%29%20&plus;%20Clog%5E2%28%5Csigma%29%20&plus;%20Dlog%5E3%28%5Csigma%29%20&plus;%20Elog%5E4%28%5Csigma%29)  
is fitted to either only the iso-stress data or all the creep data, depending on the user choice.







