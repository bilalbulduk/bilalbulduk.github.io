---
layout: about
title: about
permalink: /
description: Bilal Bulduk — theoretical cosmologist working on sign-switching dark energy (ΛsCDM) and modified gravity. PhD candidate at Istanbul Technical University.
subtitle: >
  <span class="eyebrow">Theoretical cosmology · Dark energy · Modified gravity</span>
  PhD candidate, <a href="https://www.itu.edu.tr/en">Istanbul Technical University</a> ·
  Research Assistant, <a href="https://www.gtu.edu.tr/en">Gebze Technical University</a>

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false
  more_info: >
    <p>Dept. of Physics Engineering<br>Istanbul Technical University</p>
    <p style="margin-top: 0.75rem">Dept. of Physics<br>Gebze Technical University</p>

selected_papers: true # papers marked selected={true} in _bibliography/papers.bib
social: true

announcements:
  enabled: false

latest_posts:
  enabled: false
---

I am a theoretical cosmologist and a PhD candidate in Physics Engineering at Istanbul Technical University, working with
[Prof. Dr. Özgür Akarsu](https://research.itu.edu.tr/en/persons/%C3%B6zg%C3%BCr-akarsu/). I am also a research assistant
in the Department of Physics at Gebze Technical University.

My research is about the late universe: what drives the accelerated expansion, and whether the data allow it to change
over time. Much of my work concerns **dynamical and sign-switching dark energy (ΛsCDM)** and how such behaviour can be
realised in **modified gravity**: type-II minimally modified gravity (VCDM), cuscuton gravity, energy–momentum squared
gravity and teleparallel $f(T)$ gravity.

<h2>research interests</h2>

<ol class="numbered">
  <li>Late-time cosmology and cosmological tensions</li>
  <li>Dynamical and sign-switching dark energy (ΛsCDM)</li>
  <li>Minimally modified gravity, VCDM and cuscuton gravity</li>
  <li>Energy–momentum squared gravity and \(f(T)\) gravity</li>
  <li>Thermodynamics of gravity and horizons</li>
</ol>

<!-- Contact. To show a university logo instead of the generic icon, add assets/img/logos/itu.png and/or gtu.png
     (small square images, ~64 px); they are picked up automatically. -->
{% assign itu_logo = site.static_files | where: "path", "/assets/img/logos/itu.png" | first %}
{% assign gtu_logo = site.static_files | where: "path", "/assets/img/logos/gtu.png" | first %}
<div class="contact-emails">
  <div class="email-row">
    {% if itu_logo %}<img class="uni-logo" src="{{ '/assets/img/logos/itu.png' | relative_url }}" alt="Istanbul Technical University">{% else %}<i class="fa-solid fa-building-columns uni-icon" aria-hidden="true"></i>{% endif %}
    <span class="email-label">ITU · main</span>
    <span class="email-address">{% al_email_protect_link site.contact_email %}</span>
  </div>
  <div class="email-row">
    {% if gtu_logo %}<img class="uni-logo" src="{{ '/assets/img/logos/gtu.png' | relative_url }}" alt="Gebze Technical University">{% else %}<i class="fa-solid fa-building-columns uni-icon" aria-hidden="true"></i>{% endif %}
    <span class="email-label">GTU</span>
    <span class="email-address">{% al_email_protect_link site.contact_email_gtu %}</span>
  </div>
</div>

More on the [research page]({{ '/research/' | relative_url }}); the full list is on the
[publications page]({{ '/publications/' | relative_url }}).
