# FHIR API
This page gives an overview of our partial implementation of the Hl7 FHIR interface. More details can be found at the [HL7 FHIR website](http://www.hl7.org/FHIR/). Particularily useful is the pages about [search](http://www.hl7.org/FHIR/search.html), [REST](http://www.hl7.org/FHIR/http.html) and the different [resources](http://www.hl7.org/fhir/2015May/resourcelist.html). Below, we list which FHIR-resources are implemented and which features (particularly search parameters) are supported.

## Authentication
If enabled on the specific server instance, authentication is performed by [Basic access authentication](http://en.wikipedia.org/wiki/Basic_access_authentication) on each request where the username is _"user"_ (without quotes) and the password is an API key.

## Observation resource

### Get patients summary
Gives a summary of patients for which there are observations of any kind for the given date/time range.
#### Query
    GET http://[hostname:port]/fhir/Patient?date=[date range]&_format=[json or xml]&_summary=true

#### Example reply
    {
	    "resourceType":"Bundle",
	    "id":"1e3cf4ef-fe33-43a6-ae13-57d755772087",
	    "published":"2015-03-26T16:34:37.953+00:00",
	    "link":[
	        {
	            "rel":"self",
	            "href":"http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir/Patient?date=%3E=2015-03-26T16:32:37.244Z&_format=json&_summary=true"
	        },
	        {
	            "rel":"fhir-base",
	            "href":"http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir"
	        }
	    ],
	    "totalResults":"1",
	    "author":[
	        {
	            "name":"HAPI FHIR Server"
	        }
	    ],
	    "entry":[
	        {
	            "title":"Patient 010101-2425",
	            "id":"http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir/Patient/010101-2425",
	            "link":[
	                {
	                    "rel":"self",
	                    "href":"http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir/Patient/010101-2425"
	                }
	            ],
	            "published":"2015-03-26T16:34:37+00:00",
	            "content":{
	                "resourceType":"Patient",
	                "identifier":[
	                    {
	                        "value":"010101-2425"
	                    }
	                ]
	            }
	        }
	    ]
	}

## Get observations summary
Gives a list of partial Observation resource entries for a given patient and optional date range [date range](http://www.hl7.org/FHIR/search.html#date). Each entry only contains the observation type (e. g heart rate) along with code system name and human readable description. Each observation type is only listed once. 

#### Query
    http://[hostname:port]/fhir/Observation?subject=[patient id]&date=[date range]&_format=[json or xml]&_summary=true

#### Example reply
     {
	    "resourceType":"Bundle",
	    "id":"1a67ab69-eeea-46d5-8d27-98d7e7775ecb",
	    "published":"2015-03-26T16:34:37.353+00:00",
	    "link":[
	        {
	            "rel":"self",
	            "href":"http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir/Observation?subject=010101-2425&date=%3E=2015-03-26T16:32:37.246Z&_format=json&_summary=true"
	        },
	        {
	            "rel":"fhir-base",
	            "href":"http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir"
	        }
	    ],
	    "totalResults":"7",
	    "author":[
	        {
	            "name":"HAPI FHIR Server"
	        }
	    ],
	    "entry": {
	        {
	            "title":"Observation d9c3ae23-8006-4b3c-a40b-2be457148615",
	            "id":"http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir/Observation/d9c3ae23-8006-4b3c-a40b-2be457148615",
	            "link":[
	                {
	                    "rel":"self",
	                    "href":"http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir/Observation/d9c3ae23-8006-4b3c-a40b-2be457148615"
	                }
	            ],
	            "published":"2015-03-26T16:34:37+00:00",
	            "content":{
	                "resourceType":"Observation",
	                "name":{
	                    "coding":[
	                        {
	                            "system":"MDC",
	                            "code":"MDC_PRESS_BLD_NONINV_SYS"
	                        }
	                    ],
	                    "text":"Non-invasive blood pressure (systolic) {Philips} Systolic {WelchAllyn} Non-invasive blood pressure (systolic) {Spacelabs} Noninvasive BP Systolic {GE} Noninvasive BP Interface Systolic  {GE}"
	                }
	            }
	        },
	        ...
	    ]
	}

### Get observations
This query returns a list of Observation resource entries for a given patient, observation type (e. g heart rate) and optional date range. Each entry contains a measured value and a timestamp for when the measurement was taken.
 
#### Query
    GET http://[hostname:port]/fhir/Observation?subject=[patient id]&date=[date range]&_format=[json or xml]

#### Example reply
    {
	    "resourceType":"Bundle",
	    "id":"78aff228-c263-4111-9935-15e329e17e78",
	    "published":"2015-03-26T16:34:39.317+00:00",
	    "link":[
	        {
	            "rel":"self",
	            "href":"http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir/Observation?subject=010101-2425&name=MDC_ECG_CARD_BEAT_RATE&date=%3E=2015-03-26T16:32:39.248Z&_format=json"
	        },
	        {
	            "rel":"fhir-base",
	            "href":"http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir"
	        }
	    ],
	    "totalResults":"40",
	    "author":[
	        {
	            "name":"HAPI FHIR Server"
	        }
	    ],
	    "entry":[
	        {
	            "title":"Observation 93c9478c-ee8e-4434-b08d-622c9e889c87",
	            "id":"http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir/Observation/93c9478c-ee8e-4434-b08d-622c9e889c87",
	            "link":[
	                {
	                    "rel":"self",
	                    "href":"http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir/Observation/93c9478c-ee8e-4434-b08d-622c9e889c87"
	                }
	            ],
	            "published":"2015-03-26T16:34:39+00:00",
	            "content":{
	                "resourceType":"Observation",
	                "name":{
	                    "coding":[
	                        {
	                            "system":"MDC",
	                            "code":"MDC_ECG_CARD_BEAT_RATE"
	                        }
	                    ],
	                    "text":"Heart Rate {Philips} Heart Rate {Spacelabs} Heart Rate {Draeger} Heart Rate {GE}"
	                },
	                "valueQuantity":{
	                    "value":-32768.000000,
	                    "units":"/min 1/min {beat}/min {beats}/min"
	                },
	                "appliesDateTime":"2015-03-26T16:32:40.000",
	                "subject":{
	                    "reference":"010101-2425"
	                }
	            }
	        },
	        {
	            "title":"Observation 3287d61e-cdac-46da-847a-40c30b75a85d",
	            "id":"http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir/Observation/3287d61e-cdac-46da-847a-40c30b75a85d",
	            "link":[
	                {
	                    "rel":"self",
	                    "href":"http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir/Observation/3287d61e-cdac-46da-847a-40c30b75a85d"
	                }
	            ],
	            "published":"2015-03-26T16:34:39+00:00",
	            "content":{
	                "resourceType":"Observation",
	                "name":{
	                    "coding":[
	                        {
	                            "system":"MDC",
	                            "code":"MDC_ECG_CARD_BEAT_RATE"
	                        }
	                    ],
	                    "text":"Heart Rate {Philips} Heart Rate {Spacelabs} Heart Rate {Draeger} Heart Rate {GE}"
	                },
	                "valueQuantity":{
	                    "value":-32768.000000,
	                    "units":"/min 1/min {beat}/min {beats}/min"
	                },
	                "appliesDateTime":"2015-03-26T16:32:43.000",
	                "subject":{
	                    "reference":"010101-2425"
	                }
	            }
	        },
	        ...
	    ]
	}

#### Curl example
    curl -X GET "http://fhir.ihelab.com/fhir/Observation?api_key=[API key]&subject=010101-2425&name=MDC_ECG_CARD_BEAT_RATE&_format=json&date=2015-03-28T11:59:00.000Z" -i

### Create Observation
This query saves an Observation object on the server.
#### Query

    POST http://[hostname:port]/fhir/Observation
    Content-Type: application/json+fhir

    {
        "resourceType":"Observation",
        "name":{
            "coding":[
                {
                    "system":"MDC",
                    "code":"MDC_ECG_CARD_BEAT_RATE"
                }
            ]
        },
        "valueQuantity":{
            "value":89.000000,
            "code":"MDC_BEATS_MIN",
            "system":"MDC"
        },
        "appliesDateTime":"2015-03-28T11:59:00.000Z",
        "subject":{
            "reference":"010101-2425"
        }
    }
Significant fields here are
* `name.coding.code` - A code representing the value type (e g. blood pressure, heart rate or oxygen saturation).
* `valueQuantity.value` - The measured value itself.
* `valueQuantity.code` - A code representing the unit of this value (e. g. pressure in kilo pascal).
* `appliesDateTime` - When the observation was made.
* `subject.reference` - An identifier for the person for whom this value was taken (e.g. personal identification number).

#### Reply
This request returns a 201 Created HTTP status upon success with a location header pointing to the newly created observation.

#### Curl example
    curl -X POST "http://fhir.ihelab.com/fhir/Observation?api_key=[API key]" --data @observation.json -H "Content-Type: application/json+fhir" -i

## Patient resource

### Read
Reading works in accordance with the FHIR specification. Note that Swedish personal identity number is used for both resource id and in the identifier field.

#### Query
    GET http://[hostname:port]/fhir/Patient/[resource id]

#### Curl example
    curl "http://fhir.ihelab.com/fhir/Patient/19151515-1516?_format=json"

### Create
Creation works in accordance with the FHIR specification.

#### Query
    POST http://[hostname:port]/fhir/Patient

#### Curl example
    curl -X POST "http://fhir.ihelab.com/fhir/Patient" --data @patient.json -H "Content-Type: application/json+fhir" -i

### Search
Supported search parameters are:
* name
* identifier

Wildcard (*) is supported for both of these parameters.

#### Query
    GET http://[hostname:port]/fhir/Patient?[parameter]=[value]

#### Curl example
    curl "http://fhir.ihelab.com/fhir/Patient?_format=json&name=*ilsson&identifier=19*"

## Device resource

### Read
Reading works in accordance with the FHIR specification. Inventory-id is used as resource id and unique device identifier is stored in the identifier-field.

#### Query
    GET http://[hostname:port]/fhir/Device/[resource id]

#### Curl example
    curl "http://fhir.ihelab.com/fhir/Device/644567465487?_format=json"

### Create
Creation works in accordance with the FHIR specification.

#### Query
    POST http://[hostname:port]/fhir/Device

#### Curl example
    curl -X POST "http://fhir.ihelab.com/fhir/Device" --data @device.json -H "Content-Type: application/json+fhir" -i

Where `device.json` is

       {
      "resourceType": "Device",
      "id": "677984354",
      "identifier": [
        {
          "system": "http://ihelab.com/devices/monitors/somemonitor/serial",
          "value": "1234-5678-90AB-CDEF"
        }
      ],
      "type": {
        "coding": [
          {
            "system": "http://ihelab.com/devices",
            "code": "supermonitor99",
            "display": "A very good patient monitor."
          }
        ]
      },
      "manufacturer": "IHELAB Devices, AB",
      "model": "Super Monitor 2015"
    }

### Search
Currently, no search parameters are supported for this resource.

#### Query
    GET http://[hostname:port]/fhir/Device

#### Curl example
    curl "http://fhir.ihelab.com/fhir/Device?_format=json"

## Encounter resource

### Read
Reading works in accordance with the FHIR specification.

#### Query
    GET http://[hostname:port]/fhir/Encounter/[resource id]

#### Curl example
    curl "http://fhir.ihelab.com/fhir/Encounter/erh4rh4ew5487456?_format=json"

### Create
Creation works in accordance with the FHIR specification.

#### Query
    POST http://[hostname:port]/fhir/Encounter

#### Curl example
    curl -X POST "http://fhir.ihelab.com/fhir/Encounter" --data @encounter.json -H "Content-Type: application/json+fhir" -i

### Update
Updating works in accordance with the FHIR specification.

#### Query
    PUT http://[hostname:port]/fhir/Encounter/[resource id]

#### Curl example
    curl -X PUT "http://fhir.ihelab.com/fhir/Encounter/ag73e6ge8g48" --data @encounter.json -H "Content-Type: application/json+fhir" -i

### Search
Any of these parameters are allowed:
* patient.identifier
* status

#### Query
    GET http://[hostname:port]/fhir/Encounter?[parameter]=value

#### Curl example
    curl "http://fhir.ihelab.com/fhir/Encounter?status=in-progress"

## Practitioner resource

### Read
Reading works in accordance with the FHIR specification.

#### Query
    GET http://[hostname:port]/fhir/Practitioner/[resource id]

#### Curl example
    curl "http://fhir.ihelab.com/fhir/Practitioner/19121212-1212?_format=json"

### Search
Currently, no search parameters are supported for this resource.

#### Query
    GET http://[hostname:port]/fhir/Practitioner?[parameter]=value

#### Curl example
    curl "http://fhir.ihelab.com/fhir/Practitioner"

### Create
Creation works in accordance with the FHIR specification.

#### Query
    POST http://[hostname:port]/fhir/Practitioner

#### Curl example
    curl -X POST "http://fhir.ihelab.com/fhir/Practitioner" --data @practitioner.json -H "Content-Type: application/json+fhir" -i

Where `practitioner.json` contains


    {
      "resourceType": "Practitioner",
      "id": "19121212-1212",
      "identifier": [
        {
          "value": "19121212-1212"
        }
      ],
      "name": {
        "use": "usual",
        "text": "Adam Bertilsson"
      },
      "gender": "male",
      "birthDate": "1912-12-12",
      "practitionerRole": [
        {
          "role": {
            "coding": [
              {
                "system": "http://snomed.info/sct",
                "code": "224565004",
                "display": "Renal nurse"
              }
            ]
          }
        }
      ]
    }

### Update
Updating works in accordance with the FHIR specification.

#### Query
    PUT http://[hostname:port]/fhir/Practitioner/[resource id]

#### Curl example
    curl -X PUT "http://fhir.ihelab.com/fhir/Practitioner/19121212-1212" --data @practitioner.json -H "Content-Type: application/json+fhir" -i

Where practitioner.json is the same as in the example for creation.