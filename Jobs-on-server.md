### Task scheduler
[More about the task scheduler](https://docs.microsoft.com/en-us/windows/win32/taskschd/task-scheduler-start-page)

| Task name | runtime |  purpose |
|--|--|--|
| `db_backup`  | every Sunday at 23:59  | Backing up content of database   |

![Task scheduler](https://github.com/frksteenhoff/ClimApp/blob/master/img/snap_task_scheduler.PNG)

----
### Prediction model logic
API call: `getIndoorPrediction`
Retrieved parameters:

*input by users*
* `wo` - windows open (0/1)
* `trv` - thermostat level (-1-6) (close to fully open, currently in app from 1-5)
* `cy` - construction year (1920-2010)
* `fa` - floor area (5-200m^2)
* `no` - number of occupants (1-5 people)

*from weather service*
* `tao` - air temperature outside (degrees celcius) optimally 3 temperature values now and two current
* `rho` - relative humidity outside (%)
* `sr` - solar radiation (W/m^2)
 
Starting job: `_extractParamsFromApp.bat`, location: Desktop

#### Information flow
![Task scheduler](https://github.com/frksteenhoff/ClimApp/blob/master/img/snap_prediction_flow.PNG)
