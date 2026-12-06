---
layout: page
permalink: /publications/
title: publications
description: Publications of Bilal Bulduk in cosmology and gravitation — journal articles, conference proceedings and theses, with INSPIRE citation counts.
nav: true
nav_order: 2
---

<!-- _pages/publications.md — entries come from _bibliography/papers.bib -->

<p class="text-muted"><small>Author lists are alphabetical, following the convention in theoretical physics.
Complete and up-to-date lists: <a href="https://inspirehep.net/authors/2844627">INSPIRE-HEP</a> ·
<a href="https://scholar.google.com/citations?user=kQuUXYsAAAAJ&hl=en">Google Scholar</a> ·
<a href="https://orcid.org/0000-0002-7446-9640">ORCID</a>.</small></p>

{% include bib_search.liquid %}

<div class="publications">

<h2 class="bibliography">Journal articles</h2>
{% bibliography --query @article %}

<h2 class="bibliography">Conference proceedings</h2>
{% bibliography --query @inproceedings %}

<h2 class="bibliography">Theses</h2>
{% bibliography --query @mastersthesis %}

</div>
