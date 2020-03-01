## Management

### New business registration
* Requirement of minimum data capture when registering a new food business to include current capture in addition to: 
  * Contact details for dedicated digital assets management role within business
  * Mobile number for SMS based 2 Factor Authentication
  * Backup email/phone number for 2 Factor Authentication
  * All online presence addresses
  * Capture of business type (eg Virtual Brand / Manufacturer)
  * Addition of a unique identifier field which correlates to referrer used in header - automatically assigned a numerical value from a centralised FSA managed database and added to business name (referrer) 
* Digital registration linked to Local Authority notification / MIS systems for data-flow reconciliation
* Missing or incomplete data alerts for follow up
* Use this information to create something more akin to an account or profile page which is open data and consumer visible - promote as an additional 'shop window' for businesses so they are motivated to maintain it inline with their digital presence 
* Potentially allow businesses to add more information to the page such as management or photography to drive engagement


### Legacy database migration and reconciliation
* Outreach and communications to businesses that they must add more information to their account
* Account generation for legacy entries (create password / add more info etc)
* Automated scanning of database to recognise outstanding legacy entries which do not reconcile against new framework
* Automated communications to businesses who fail to update information 
* Automated list export and notification of businesses who do not respond after a set period (90 days) for FSA to follow up with Local Authorities for face-to-face contact with such businesses to verify if still trading  

### Unique identifiers
* Unique identifiers (UIDs) being added to FSA database is key to tracking and managing the use of digital FHRS badges
* UIDs allow the FSA to add tracking code to badges and also allow tamper-proofing of the badges for businesses seeking to participate
* A simple numerical value being associated with a registered food business is recommended, potentially using both a serial number, business type code and parameter in addition to a location and authority code. For example:
  * A takeaway service as part of a chain operating in London could be as follows: 
    **[Takeaway code] + [Nandos registration number] + [Local authority identifier] + [Country code]**

### Authentication

### Governance

### Automation

## Asset delivery
* Creation of online guides for implementation, using video and interactive screen graphics
* Allow businesses to logon, to retrieve their digital assets (see above authentication)
* Supply a set of parent badge designs, with multiple options for implementation within each:
  * English / Welsh / Bilingual options
  * Design choices based on business preference
* Request format and size with basic, standard image URLs, with the server side interpreting and processing the request - for example, inspecting the requested file extension and returning the appropriate format
* Initially, server caching should likely be avoided and traffic monitored as uptake increases
* Once traffic levels, and therefore resource demand, can be observed and forecasted for ongoing use, this will inform the need for any additional server features and measures
* Recommended solution is to use a CDN to cache server requests for the badges, this is further enabled by a clean URL design 
* A serverless design would be the recommended architecture here:
![Uploaded file](uploads/1_x_v5NRC3TTMt1MaYl1gMUg.jpeg)

**Service map for asset delivery:**
![Uploaded file](uploads/Service_blueprints_-_Copy_of_Technical_39concept39.jpg)



