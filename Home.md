
##Introduction: 
This site is devoted to development of a FHIR based laboratory test catalog using the v2 EDOS and IHE LTC IGs as source material for the use cases.  This work is sponsorred by the Orders and Observations Workgroup and is a part of a larger effort to create master files or catalogs of things and services in FHIR.


[Draft Logical Model and EDOS,LCSD Mappings and initial FHIR mappings here](http://ig.fhir.me/Healthedata1/fhirlabtestcatalog)

(A CSV source file is available if you want to review and update)

[Zulip Chat](https://chat.fhir.org/#narrow/stream/Catalogs) to discuss

##Approach and Overview:
 -   Overall Approach based on Grahame's [Explanation for creating and IG starting with a logical model]
 -   Started with Francois Macaray's Summary of [Mappings to EDOS and IHE LTC]
 -   Align with Jose's pending PSS for Generic catalogs, the Order Service's work and CDS ( CQF-on-FHIR ?)
     -   Discussed Appropriateness of [DataElement](http://hl7-fhir.github.io/dataelement.html) vs [ActivityDefinition](http://hl7-fhir.github.io/dataelement.html) for the non specofic catalog entries
            -   Leaning towards ActivityDefinition although both, neither or something else may be needed in the final analysis

##High levels Diagrams of expected outcomes is a set of FHIR profiles:

 - Generic high level overview

![overview](https://github.com/Healthedata1/fhirlabtestcatalog/blob/master/MyOverviewCatalog.png)
- Lab test catalog overview (todo add profile for Q/QA)

![lab overview](https://github.com/Healthedata1/fhirlabtestcatalog/blob/master/MyOverviewLabCatalog.png)
**Milestone**  -  to have the Logical model completed several examples catalog entries and the target structures identified ( profiles, new resources ) by end of Baltimore meeting.


