---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
* [Placeholder: degree, field, university, year]
* [Placeholder: degree, field, university, year]

Work experience
======
* [Placeholder: start year] to present: [Placeholder: role]
  * Applied AI Institute, Deakin University, Geelong

Skills
======
* [Placeholder: skill 1]
* [Placeholder: skill 2]
* [Placeholder: skill 3]

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

See also my [Google Scholar profile]({{ site.author.googlescholar }}).
