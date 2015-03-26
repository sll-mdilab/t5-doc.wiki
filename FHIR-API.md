# FHIR API

## Get patients summary

### Query
    GET http://[hostname:port]/fhir/Patient?date=[date range]&_format=[json or xml]&_summary=true
### Example reply
    {"resourceType":"Bundle","id":"1e3cf4ef-fe33-43a6-ae13-57d755772087","published":"2015-03-26T16:34:37.953+00:00","link":[{"rel":"self","href":"http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir/Patient?date=%3E=2015-03-26T16:32:37.244Z&_format=json&_summary=true"},{"rel":"fhir-base","href":"http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir"}],"totalResults":"1","author":[{"name":"HAPI FHIR Server"}],"entry":[{"title":"Patient 010101-2425","id":"http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir/Patient/010101-2425","link":[{"rel":"self","href":"http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir/Patient/010101-2425"}],"published":"2015-03-26T16:34:37+00:00","content":{"resourceType":"Patient","identifier":[{"value":"010101-2425"}]}}]}

## Get observations summary

### Query
    http://[hostname:port]/fhir/Observation?subject=[patient id]&date=[date range]&_format=[json or xml]&_summary=true

### Example reply
    {"resourceType":"Bundle","id":"1a67ab69-eeea-46d5-8d27-98d7e7775ecb","published":"2015-03-26T16:34:37.353+00:00","link":[{"rel":"self","href":"http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir/Observation?subject=010101-2425&date=%3E=2015-03-26T16:32:37.246Z&_format=json&_summary=true"},{"rel":"fhir-base","href":"http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir"}],"totalResults":"7","author":[{"name":"HAPI FHIR Server"}],"entry":[{"title":"Observation 1e4736ad-53a1-4749-8bd8-fbe7b34dcb0e","id":"http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir/Observation/1e4736ad-53a1-4749-8bd8-fbe7b34dcb0e","link":[{"rel":"self","href":"http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir/Observation/1e4736ad-53a1-4749-8bd8-fbe7b34dcb0e"}],"published":"2015-03-26T16:34:37+00:00","content":{"resourceType":"Observation","name":{"coding":[{"system":"MDC","code":"MDC_CUFF_PRESS"}]}}},{"title":"Observation d9c3ae23-8006-4b3c-a40b-2be457148615","id":"http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir/Observation/d9c3ae23-8006-4b3c-a40b-2be457148615","link":[{"rel":"self","href":"http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir/Observation/d9c3ae23-8006-4b3c-a40b-2be457148615"}],"published":"2015-03-26T16:34:37+00:00","content":{"resourceType":"Observation","name":{"coding":[{"system":"MDC","code":"MDC_PRESS_BLD_NONINV_SYS"}],"text":"Non-invasive blood pressure (systolic) {Philips} Systolic {WelchAllyn} Non-invasive blood pressure (systolic) {Spacelabs} Noninvasive BP Systolic {GE} Noninvasive BP Interface Systolic  {GE}"}}},{"title":"Observation 5bd9de45-7513-4049-9827-4b1ee0d0ad72","id":"http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir/Observation/5bd9de45-7513-4049-9827-4b1ee0d0ad72","link":[{"rel":"self","href":"http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir/Observation/5bd9de45-7513-4049-9827-4b1ee0d0ad72"}],"published":"2015-03-26T16:34:37+00:00","content":{"resourceType":"Observation","name":{"coding":[{"system":"MDC","code":"MDC_PRESS_BLD_NONINV_DIA"}],"text":"Non-invasive blood pressure (diastolic) {Philips} Diastolic {WelchAllyn} Non-invasive blood pressure (diastolic) {Spacelabs} Noninvasive BP Diastolic {GE} Noninvasive BP Interface Diastolic {GE}"}}},{"title":"Observation e8a1c3e3-8771-4991-b017-b682172472a9","id":"http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir/Observation/e8a1c3e3-8771-4991-b017-b682172472a9","link":[{"rel":"self","href":"http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir/Observation/e8a1c3e3-8771-4991-b017-b682172472a9"}],"published":"2015-03-26T16:34:37+00:00","content":{"resourceType":"Observation","name":{"coding":[{"system":"MDC","code":"MDC_PRESS_BLD_NONINV_MEAN"}],"text":"Non-invasive blood pressure (mean) {Philips} MAP {WelchAllyn} Non-invasive blood pressure (mean) {Spacelabs} Noninvasive BP Mean {GE} Noninvasive BP Interface Mean {GE}"}}},{"title":"Observation 17d4e291-3cf4-448d-901c-ca4083eccece","id":"http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir/Observation/17d4e291-3cf4-448d-901c-ca4083eccece","link":[{"rel":"self","href":"http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir/Observation/17d4e291-3cf4-448d-901c-ca4083eccece"}],"published":"2015-03-26T16:34:37+00:00","content":{"resourceType":"Observation","name":{"coding":[{"system":"MDC","code":"MDC_ECG_HEART_RATE"}],"text":"Heart Rate {GE}"}}},{"title":"Observation 895c90fa-fd6a-49d9-b3d4-8d68011dc0fd","id":"http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir/Observation/895c90fa-fd6a-49d9-b3d4-8d68011dc0fd","link":[{"rel":"self","href":"http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir/Observation/895c90fa-fd6a-49d9-b3d4-8d68011dc0fd"}],"published":"2015-03-26T16:34:37+00:00","content":{"resourceType":"Observation","name":{"coding":[{"system":"MDC","code":"MDC_ECG_CARD_BEAT_RATE"}],"text":"Heart Rate {Philips} Heart Rate {Spacelabs} Heart Rate {Draeger} Heart Rate {GE}"}}},{"title":"Observation fcd1fdd2-7136-4771-8d7d-84919368da4d","id":"http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir/Observation/fcd1fdd2-7136-4771-8d7d-84919368da4d","link":[{"rel":"self","href":"http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir/Observation/fcd1fdd2-7136-4771-8d7d-84919368da4d"}],"published":"2015-03-26T16:34:37+00:00","content":{"resourceType":"Observation","name":{"coding":[{"system":"MDC","code":"MDC_ECG_V_P_C_RATE"}],"text":"PVC rate (per minute) {Editorial-pss}"}}}]}

## Get observations
This query returns a list of Observation resource entries for a given patient, observation type (e. g heart rate) and optional date range. Each entry contains a measured value and a timestamp for when the measurement was taken. 
### Query
    GET http://[hostname:port]/fhir/Observation?subject=[patient id]&date=[date range]&_format=[json or xml]

### Example reply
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