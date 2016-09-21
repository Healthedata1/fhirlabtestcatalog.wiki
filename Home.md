
##Introduction: 
This site is devoted to development of a FHIR based laboratory test catalog using the v2 EDOS and IHE LTC IGs as source material for the use cases.  This work is sponsorred by the Orders and Observations Workgroup and is a part of a larger effort to create master files or catalogs of things and services in FHIR.


[Draft Logical Model and EDOS,LCSD Mappings and initial FHIR mappings here](http://ig.fhir.me/Healthedata1/fhirlabtestcatalog)

(The [CSV source file](https://github.com/Healthedata1/fhirlabtestcatalog/blob/master/outfile.csv) is here if you want to review and update -you can append column at the end but don't rearrange add or delete columns.)

[Zulip Chat] to discuss

##Approach and Overview:
 -   Overall Approach based on Grahame's [Explanation for creating and IG starting with a logical model]
 -   Started with Francois Macaray's Summary of [Mappings to EDOS and IHE LTC]
 -   Align with Jose's pending PSS for Generic catalogs, the Order Service's work and CDS ( CQF-on-FHIR ?)
     -   Discussed Appropriateness of DataElement vs ActivityDefinition for the non specofic catalog entries
            -   Leaning towards ActivityDefinition although both, neither or something else may be needed in the final analysis

##High levels Diagrams of expected outcomes is a set of FHIR profiles:

 - Generic high level overview

<img src="MyOverviewCatalog.png" title="MyOverviewCatalog.png" alt="MyOverviewCatalog.png" width="800" />

- Lab test catalog overview (todo add profile for Q/QA)

<img src="MyOverviewLabCatalog.png" title="MyOverviewLabCatalog.png" alt="MyOverviewLabCatalog.png" width="800" />

**Milestone**  -  to have the Logical model completed several examples catalog entries and the target structures identified ( profiles, new resources ) by end of Baltimore meeting.


