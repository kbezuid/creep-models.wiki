The Larson-Miller method is one of the most widely used creep models. 

Derived from the basic power law and assuming a constant stress over a variable temperature range. The Larson-Miller model is given by :


![lmeq](https://latex.codecogs.com/gif.latex?P_%7BLM%7D%3Df%28%5Csigma%29%3D%20T%28C_%7BLM%7D&plus;log%28t%29%29)

![plm](https://latex.codecogs.com/gif.latex?P_%7BLM%7D) and ![clm](https://latex.codecogs.com/gif.latex?C_%7BLM%7D) are the Larson-Miller parameter and constant respectively.

![clm](https://latex.codecogs.com/gif.latex?C_%7BLM%7D) is obtained by fitting lines in the form ![isoLines](https://latex.codecogs.com/gif.latex?log%28t%29%20%3D%20%5Cfrac%7Bm%7D%7BT%7D%20&plus;%20c) to iso-stress data. ![clm](https://latex.codecogs.com/gif.latex?C_%7BLM%7D) is calculated as the average ![c](https://latex.codecogs.com/gif.latex?c) of the fitted iso-stress lines. 

After ![clm](https://latex.codecogs.com/gif.latex?C_%7BLM%7D)  is obtained, a mastercurve in the form:  
![mc](https://latex.codecogs.com/gif.latex?f%28%5Csigma%29%20%3D%20A%20&plus;%20Blog%28%5Csigma%29%20&plus;%20Clog%5E2%28%5Csigma%29%20&plus;%20Dlog%5E3%28%5Csigma%29%20&plus;%20Elog%5E4%28%5Csigma%29)  
is fitted to either only the iso-stress data or all the creep data, depending on the user choice.