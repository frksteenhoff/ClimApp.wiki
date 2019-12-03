### Prediction model logic
API call: `getIndoorPrediction`
Retrieved parameters:

*input by users*
* `wo` - windows open (0/1)
* `trv` - thermostat level (-1-6) (closed to fully open, currently in app from 1-5)
* `rho` - relative humidity outside (%) 

*from weather service*
* `tao` - air temperature outside (degrees celcius) optimally 3 temperature values now and two current
* `sr` - solar radiation (W/m^2)
 
*default values*
Agreed upon with Jørn Toftum
* `cy` - construction year (1920-2010)
* `fa` - floor area (5-200m^2)
* `no` - number of occupants (1-5 people)
