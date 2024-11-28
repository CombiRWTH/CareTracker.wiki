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

* GET: `/api/stations/<station_id>`: Returns the patients for a station:
```json
[
   {
      "id":"int",
      "name":"string",
      "lastClassification":"Date",  // Optional, Random Values possible
      "currentBed": "string" // Optional, Random Values possible
   }
]
```


* GET: `/api/questions/1/`: Returns the questions including a 'selected' attribute (True if this option has been previously selected)

* POST: `/api/questions/<patient_id>/`: Enter an entry for the patient:
```json
{
    "is_in_isolation": "bool",
    "data_accepted": "bool",
    "station": "int",
    "room_name": "string",
    "bed_numer": "string",
    "barthel_index": "any",
    "expanded_barthel_index": "any",
    "mini_mental_status": "any",
    "selected_care_services": [
        {
            "id": "int", 
            "field_id__name": "string", 
            "field_id__short": "string", 
            "category_id__name": "string", 
            "name": "string", 
            "severity": "int", 
            "description": "string", 
            "selected": "bool"
        } 
    ]
 }
```

* POST: `/api/calculate/`: Calculates the minutes calculated for a patient based on the data provided.

```json
{
    "barthel_index": "int",
    "expanded_barthel_index": "int",
    "mini_mental_status": "int",
    "is_in_isolation": "bool",
    "selected_care_services": [
        {
            "id": "int", 
            "field_id__name": "string", 
            "field_id__short": "string", 
            "category_id__name": "string", 
            "name": "string", 
            "severity": "int", 
            "description": "string", 
            "selected": "bool"
        } 
    ]
 }
```

## Example
For answering a new question:

```python
const postData = {
    is_in_isolation: false,
    data_accepted: true,
    station: 1,
    room_name: 'Testraum',
    bed_number: 1,
    barthel_index: 20,
    expanded_barthel_index: 20,
    mini_mental_status: 20,
    selected_care_services: [
        {
            id: 1,
            field_id__name: "Allgemeine Pflege",
            field_id__short: "A",
            category_id__name: "Körperpflege",
            name: "A-koerperpflege-1-1",
            severity: 1,
            description: "Alle Patienten, die nicht A2, A3 oder A4 zugeordnet werden.",
            selected: true
        },
        {
            id: 2,
            field_id__name: "Allgemeine Pflege",
            field_id__short: "A",
            category_id__name: "Körperpflege",
            name: "A-koerperpflege-2-1",
            severity: 2,
            description: "Hilfe bei überwiegend selbständiger Körperpflege",
            selected: false
        },
    ],
}
```