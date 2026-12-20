---
layout: about
title: about
permalink: /
subtitle: 

profile:
  align: right
  image: prof_pic.jpg
  image_circular: true # crops the image to make it circular
  address: >
    <p>290 Jane Stanford Way</p>
    <p>Stanford University, Neurosciences Building</p>
    <p>Stanford, CA 94305</p>

news: false  # includes a list of news items
latest_posts: false  # includes a list of the newest posts
selected_papers: false # includes a list of papers marked as "selected={true}"
social: false  # includes social icons at the bottom of the page

# Photos at the bottom of the homepage. To add one, copy a "- file" block (3 lines).
photos:
  - file: photo1.jpeg
    caption: "Knight-Hennessy Scholars graduation at Stanford, June 2026. Photo: Micaela Go / Knight-Hennessy Scholars"
    photos:
  - file: photo1.jpeg
    alt: "Large group of Knight-Hennessy Scholars in red stoles cheering outdoors in front of a wood-clad building"
    caption: "Knight-Hennessy Scholars graduation at Stanford, June 2026. Photo: Micaela Go / Knight-Hennessy Scholars"
  - file: photo2.jpeg
    caption: "Denning House, Stanford, CA. Photo: Micaela Go / Knight-Hennessy Scholars"
---

I am currently a PhD candidate in Neurosciences at Stanford University. I am a National Science Foundation (NSF) [Graduate Research Fellow](https://www.nsf.gov/funding/opportunities/grfp-nsf-graduate-research-fellowship-program), a National Academies of Sciences Engineering and Medicine [Ford Foundation Predoctoral Scholar](https://www.nationalacademies.org/our-work/ford-foundation-fellowships), an Institute of International Education (IIE) [Quad Fellow](https://www.quadfellowship.org/2025-quad-fellows), and a Stanford University [Knight-Hennessy Scholar](https://knight-hennessy.stanford.edu/scholars/2023-cohort)! 

My research interests focus on how area-level structural disadvantage (e.g., neighborhood deprivation, incarceration, and violence exposure) impacts functional brain network organization during adolescence. Additionally, I examine how methodological practices in human neuroimaging may bias inference and limit generalizability.

Prior to starting at Stanford University, I worked as a post-baccalaureate computational research assistant at the Deutsches Zentrum für Neurodegenerative Erkrankungen (DZNE) (German Center for Neurodegenerative Diseases) in Berlin, Germany, followed by a research assistant position in neuroscience at Yale University in New Haven, CT.

You can find my most recent work [here](https://scholar.google.com/citations?user=9Pp2QRsAAAAJ&hl=en&oi=ao).

<style>
  .home-photos { clear: both; display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 1rem 1.5rem; padding-top: 2rem; }
  .home-photos figure { margin: 0; }
  .home-photos img { display: block; width: 100%; height: auto; aspect-ratio: 3 / 2; object-fit: cover; }
</style>

<div class="home-photos">
{% for photo in page.photos %}
<figure>
<img class="rounded z-depth-1" src="{{ photo.file | prepend: '/assets/img/' | relative_url }}" alt="{{ photo.alt | escape }}" loading="lazy">
<figcaption class="caption">{{ photo.caption }}</figcaption>
</figure>
{% endfor %}
</div>
