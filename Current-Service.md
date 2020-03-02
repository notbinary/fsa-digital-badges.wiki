## Current Service Experience Map
This map illustrates the current end-to-end experience of the FHRS service. It highlights the range of users involved, what happens at each stage, the channels used and the timeframes associated to each stage.

![Uploaded file](uploads/Currrent_Service.jpg)

To enlarge either right click and open in a new tab or you can open this PDF

[Current Service Map](uploads/Current_Service.pdf)

## Digital Badges
The FSA already provide a service which allows businesses to take a snippet of code and display it online. This API creates a link back to the relevant page on the FSA FHRS site.

The database can be searched and filtered:

![Uploaded file](uploads/Screen_Shot_2020-03-02_at_20.43.29.png)

Ratings viewed (including details of why they achieved that score):

![Uploaded file](uploads/Screen_Shot_2020-03-02_at_20.45.00.png)

Code snippets can be taken:

![Uploaded file](uploads/Screen_Shot_2020-03-02_at_20.45.18.png)

And an Digital Badge is generated which links back to the page:

![Uploaded file](uploads/Screen_Shot_2020-03-02_at_20.45.25.png)

This solution does give businesses the basic tools to implement displaying a digital badge. 

## Existing Services

We have also discovered a number of Google Chrome Add Ons which layer the data and images pulled from the FSA across aggregator sites:

![Uploaded file](uploads/Screen_Shot_2020-03-02_at_20.54.50.png)

* https://chrome.google.com/webstore/detail/takeaway-scores-on-the-do/cgfblelihkaeaeliedhajkmjllcehbdp?hl=en-GB
* https://chrome.google.com/webstore/detail/takeaway-hygiene-ratings/bkmnhmkibfcgcddfkgmgnecchilhbgmi?hl=en-GB
* https://chrome.google.com/webstore/detail/nomorvom/dlddncninpbgmlehociemoojbhhhnmph?hl=en-GB

## Tracking for enforcement
Tom Hartley informed the team of a four week project to build a prototype for online detection of FHRS ratings. They developed a couple of solutions: 
1. Semi automated: A web crawler which pulls out pictures but requires manual checking of rating (Questions over who would do this? - LA or FSA)
2. A fully automatic image recognition - refers back to FHRS database

Prototype is simple because of the simplified and consistent design of the FHRS image. THe original prototype used snapshot, but easy to make this to take from database. The issues with an image based search is that it is still possible for a business to steal another's image and use it on their website. There are also challenges with 'do not crawl' settings on websites blocking the tracker and it hasn't been tested on apps or social media.
