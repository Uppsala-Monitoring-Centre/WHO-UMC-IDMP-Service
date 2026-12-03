### Scope

The scope of this Implementation Guide is to document the UMC IDMP API FHIR service, by describing the context in which the API can be used as well as the technical overview for using the API. 

### Introduction

This Implementation Guide has a target audience of system integrators to the UMC IDMP API. The API is based on the HL7 FHIR standard and this guide describes supported FHIR resources.

This Implementation Guide describes the use of the FHIR standard for exchanging data compliant with ISO IDMP, specifically global PhPIDs and GSIDs. For information about ISO IDMP, see the [Background](background.html) section in this guide. 

The main resources maintained by the service are the Pharmaceutical Product IDs, PhPIDs, (manifested through the AdministrableProductDefinition resource) and the Global Substance IDs, GSIDs, (manifested through the SubstanceDefinition resource). However, the MedicinalProductDefinition resource is also vital since it serves as input for PhPID generation. 
The Implementation Guide describes how new global PhPIDs are requested using asynchronous FHIR requests, and how they are delivered through FHIR.

#### Access to the UMC IDMP FHIR server(s)

##### Proof of Concept (in synch with this Implementation Guide)
The PoC FHIR server can be reached at [https://api-poc.umcterminologies.org/idmp](https://api-poc.umcterminologies/idmp). 
A tutorial with examples is found at [https://api-poc.umcterminologies.org/](https://api.umcterminologies.org/)

##### Production
The production FHIR server can be reached at [https://api.umcterminologies.org/idmp](https://api.umcterminologies.org/idmp). To get access to the production server, please contact asa.parnaste [at] who-umc.org.

##### Preview
The preview FHIR server can be reached at [https://api-demo.umcterminologies.org/idmp](https://api-demo.umcterminologies.org/idmp). To get access to the preview server, please contact asa.parnaste [at] who-umc.org.

### Dependencies

{% include dependency-table.xhtml %}

### Cross Version Analysis

{% include cross-version-analysis.xhtml %}

### Global Profiles

{% include globals-table.xhtml %}

### IP statements

{% include ip-statements.xhtml %}


### Authors and Contributors

<table>
<thead>
<tr class="header">
<th>Roles</th>
<th>Name</th>
<th>Organization</th>
<th>Contact</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Author</td>
<td>Magnus Wallberg</td>
<td>Uppsala Monitoring Centre</td>
<td>magnus.wallberg [at] who-umc.org</td>
</tr><tr class="even">
<td>Author</td>
<td>Giorgio Cangioli</td>
<td>HL7 Europe</td>
<td>giorgio.cangioli [at] gmail.com</td>
</tr><tr class="odd">
<td>Author</td>
<td>Åsa Pärnaste</td>
<td>Uppsala Monitoring Centre</td>
<td>asa.parnaste [at] who-umc.org</td>
</tr><tr class="even">
<td>Author</td>
<td>João Almeida</td>
<td>HL7 Europe</td>
<td>joaofilipe90 [at] gmail.com</td>
</tr><tr class="even">
<td>Author</td>
<td>Mikael Nilsson</td>
<td>Uppsala Monitoring Centre</td>
<td>mikael.nilsson [at] who-umc.org</td>
</tr><tr class="even">
<td>Author</td>
<td>Mattias Lindberg</td>
<td>Uppsala Monitoring Centre</td>
<td>mattias.lindberg [at] who-umc.org</td>
</tr></tbody>
</table>
