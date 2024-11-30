The backend provides a REST API for easy communication between back- and frontend.

# Endpoints

* GET: `/api/stations/`: Returns all stations:

```json
[
    {
        "id": 1,
        "name": "AB",
        "patientCount": 0
    }
]
```

* GET: `/api/stations/<int:station_id>/`: Returns the patients for a station:
```json
[
   {
      "id":"int",
      "name":"string",
      "lastClassification":"Date",
      "currentBed": "string"
   }
]
```
* GET `/api/questions/<int:station_id>/<int:patient_id>/<str:date>/` Returns the current classification state

(**KEYS ARE DIFFERENT**)
```json
{
   "id":"int",
   "isDayOfAdmission":"bool",
   "isDayOfDischarge":"bool",
   "isInIsolation":"bool"
   "fields":[
      {
         "id":"int",
         "name":"string",
         "short":"string",
         "categories":[
            {
               "id":"int",
               "name":"string",
               "short":"string", // Empty string possible for now
               "severities":[
                  {
                     "severity":"int",
                     "options":[
                        {
                           "id":"int",
                           "index":"int",
                           "short":"string", // Empty string possible for now
                           "description":"string"
                        }
                     ]
                  }
               ]
            }
         ]
      }
   ]
}
```
* PUT `/api/questions/<int:station_id>/<int:patient_id>/<str:date>/`: Update a selection for a question
Body:
```json
{
   "id":"int",
   "selcted":"bool"
}
```

* GET `/api/calculate/<int:station_id>/<int:patient_id>/<str:date>/`: Returns the current results
```json
{
   "category1":"string",
   "category2":"string",
   "minutes":"int",
}
```
