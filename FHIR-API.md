# FHIR API

## Get patients summary

    http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir/Patient?date=%3E=2015-03-26T16:32:37.244Z&_format=json&_summary=true

## Get observations summary

    http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir/Observation?subject=010101-2425&date=%3E=2015-03-26T16:32:37.246Z&_format=json&_summary=true

## Get observations
    
    http://ec2-52-16-141-18.eu-west-1.compute.amazonaws.com/fhir/Observation?subject=010101-2425&name=MDC_ECG_CARD_BEAT_RATE&date=%3E=2015-03-26T16:32:37.246Z&_format=json