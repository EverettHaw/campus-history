---
# Change these five lines as soon as you copy this starter.
title: Johnson Center
author: Everett Hawthorn
category: Student Resource                 # change to a category from the student guide
header-image: johnson-center.jpg   # the filename of your own image
header-caption: UNM Facilities Design and Construction

# Fill these in later, once your research is under way.
card-description: Replace this with two sentences that summarize the story your essay tells and why it matters.
start:                                   # the year your story begins, shown on the map

# Leave this line as it is.
layout: essay
---

Throughout the buildings life span at the University of New Mexico, Johnson Center has had multiple purposes with one overarching purpose that is to unite the student body in athletics. Being founded as a home basketball court gymnasium to now being utilized as a multi-use sporting facility for students and faculty.



## Main Story

Johnson Center first known as Johnson Gymnasium was built to house the University of New Mexico lobos basketball team. As years went along, and the Lobos found their new basketball home at the Pit the outlook of the building changed immediately. The University immediately began working to see how they would be able to make the exisitng building on the heart of campus a focal point of health and wellness. The Center is now home to the original gymnasium,as well as a slew of weight training equipment for every student to utilize. 

Throughout my research on Johnson Center in the Southwest Center For Research I never found specific reasons as to why they made specific revisions to the gymnasium. Through the piles and piles of boxes I sifted through there was not much talk about why the decisions were being made. Rather I found tons and tons of building code information, building design plans, and monetary quotes for the updates to the building as a whole. 

<!-- Full-width figure. This is the default for any landscape photo wider than about 700px.
     image-path is just the filename: upload your images into this essay's folder,
     next to index.md. -->

{% include images/figure.html
  class="johnson-center-old.jpg"
  width="100%"
  caption="This is Johnson Center at its creation point on the campus of the University of New Mexico [Center for Southwest Research](https://econtent.unm.edu/), collection 22 and box number 1."
  image-path="johnson-center-old.jpg"
%}

The architectural style of Johnson Center began in a traditional style adobe when it was built in 1957. The building featured a roadway and parking lot right in front of it which are feautures we have seen leave now.

## What Changed

The building was usd to house the basketball team, but over the years of multiple renovations the building has become a hub for student life. They preserved the original building for the most part through all the renovations to ensure the buildings history stays put. The student body cannot forget what the building has been used for as there are constant reminders scattered throughout including trophy and memorobilia cases. 

As the student body has grown so has the need to provide a safe space for students to stay active in a slew of different ways. Following the addition of the olympic swimming pools, handball courts, weight room, indoor track, and cardio rooms the building became an immediate place for students to flock to. 

<!-- Carousel: use when you have three or more images that belong together but do not
     each need their own paragraph. Images are split on commas, captions on the | character.
     Carousel captions are plain text: Markdown links will NOT work here, so write out
     the collection name and box number instead of linking. -->

{% assign images =
"johnson-renovation-plans.jpg,
srenovation-plans.jpg,
floor-plans.jpg" | split: ','
%}

{% assign headers =
"Replace with a short slide title,
Replace with a short slide title,
Replace with a short slide title" | split: ','
%}

{% assign captions =
"Replace this caption. Explain what this slide shows and why it matters. Center for Southwest Research, collection name, box number.|
Replace this caption. Every slide needs one. Center for Southwest Research, collection name, box number.|
Replace this caption. Plain text only in carousels, so spell out the source instead of linking. Center for Southwest Research, collection name, box number." | split: '|'
%}

{% include images/carousel.html
  images=images
  headers=headers
  captions=captions
%}

Delete the carousel if you do not have a set of images that works this way. Three related photographs, a series of floor plans, or a run of newspaper clippings are all good candidates. Two images that need to be compared directly are usually better as a pair than as a carousel.

## Evidence

Use this section to show readers a document, not just a photograph. Scanned letters, meeting minutes, ledgers, clippings, and blueprints all reward close looking, and they prove you spent time in the boxes.

<!-- Portrait documents are the exception to the full-width rule. A tall scan at 100%
     is over 1200px tall and swallows the screen, so center it and leave it near 55%.
     Keep it centered, not floated. -->

{% include images/figure.html
  class="img-center"
  width="55%"
  caption="Replace this caption. Tell readers what to notice in the document and why it changes how they should understand your topic. Cite the collection, box, and folder."
  image-path="sample-primary-source.jpg"
%}

Explain what the document says, what it does not say, and how it fits the story. A source you actually read and explain is worth more than three you only mention.

## Why This History Matters

End by returning to the present. How should readers see this campus place, person, organization, object, or event differently after reading your essay? Point to continued use, memory, loss, gaps in the archive, or campus change rather than announcing a conclusion.

{% capture bibliography %}
- Replace this with your first source. Include enough detail that someone else could find it: collection name, box, and folder for archival material.
- Replace this with your second source.
- Replace this with your third source.
{% endcapture %}

{% include typography/bibliography.html
  title="Bibliography"
  content=bibliography
%}
