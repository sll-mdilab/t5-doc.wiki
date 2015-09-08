## Design objectives of T5 XML schema
[T5 XML schema](https://github.com/ihelab/t5/blob/master/src/main/resources/t5_xml.xsd) is designed to reprsenent the HL7 messasges from patient care devices (PCD) as XML documents. These documents are are then persisted in a XML database providing that PCD data can be queried accross all messages using JQuery and XPath. 
There is 1-1 mapping between HL7 v.2 segment based serialization and XML serialization. However in case of PCD messages important information is encoded in individual fields of the segments and thus not querible directly using the means of XML. The objective of T5 XML is to make this information straigthforward for data clients. The semantics in HL7 v2 XML is totally implicit, and the client must do the decoding to figure out that - for example an XML element

    <OBX.6>
        <CE.1>MDC_DIM_MILLI_M</CE.1>
    </OBX.6>

represent the unit of the observation measurement (need to dig deep into HL7 specification), whereas the same data element according to T5 XML is

    <Observation>
        <Unit codingSystemName="MDC" id="263442">MDC_DIM_MILLI_M</Unit>
    </Observation>

Beside of the semantic objective, there is a technical one. While the messages are arriving based on timestamps of the multiple observations, the client most often need to issue a query that fetches trend data of one single observation type. Thus the query need to join across multiple messages in an efficient manner, without specific database schema design to facilitate this need. 

## Overview 
The PCD messages are defined in [IHE technical framework PCD profile](http://ihe.net/uploadedFiles/Documents/PCD/IHE_PCD_TF_Vol3.pdf).
The core part of the semantic specification consists of Device Containment Tree representation, so that each observation is mappable in an appropriate level to the device.  
![ISO/IEEE containment tree](https://github.com/ihelab/t5/blob/master/src/main/resources/img/ContainmentTree.png)

The T5 XML schema defines tree structure that follows the containment and maps observations at their intended context woith regards to Metric, Channel, Virtual Device or Medical System. 
This allows to address observations at exact context

    let $obs := doc()/PCD_01_Message/Patient_Result[//Patient/Identifier= $pid]/Order_Observations/MDS/VMD/CHAN/Metric/Observation[Timestamp >= $timeFrom and Timestamp <= $timeUntil][ObsIdentifier = $obs_type]

or at any context - up to the client

    let $obs := doc()/PCD_01_Message/Patient_Result[//Patient/Identifier = $pid]/Order_Observations/../Observation[Timestamp >= $timeFrom and Timestamp <= $timeUntil][ObsIdentifier = $obs_type]

The schema defines explicit XML elements for semnatic concepts that the HL7 message defines, such as _Patient, Visit, Order, Equipment, Observation, Value, Unit, Sending Application, Sending Facility, Timestamp, Body Site, Status_ (see details for completeness). 
Timestamps that originally might have been given at higher level are derived and explicitly set for each observation. So that the clients can directly filter observations by they timestamps.

**Note!** T5 XML schema is not complete  and does not contain entire HL7 v2 XML nor PCD semantic profile. It has the elements and attributes that were required for functionality of T5. 

## Detailed description
This is provided as an hyperlinked [PDF document](https://github.com/ihelab/t5/raw/05ae627a6df73cedd2537adc5f0da1feef9f57c6/src/main/resources/t5_xml.pdf)