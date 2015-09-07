## Design objectives of T5 XML schema
[T5 XML schema](https://github.com/ihelab/t5/blob/master/src/main/resources/t5_xml.xsd) is designed to reprsenent the HL7 messasges from patient care devices (PCD) as XML documents. These documents are are then persisted in a XML database providing that PCD data can be queried accross all messages using JQuery and XPath. 
There is 1-1 mapping between HL7 v.2 segment based serialization and XML serialization. However in case of PCD messages important information is encoded in individual fields of the segments and thus not querible directly using the means of XML. The objective of T5 XML is make this information explicit for data clients. The PCD messages are defined in [IHE technical framework PCD profile](http://ihe.net/uploadedFiles/Documents/PCD/IHE_PCD_TF_Vol3.pdf).
The core part of the semantic specification consists of Device Containment Tree representation, so that each observation is mappable in appropriate level to the device.  

## Overview 

## Detailed description