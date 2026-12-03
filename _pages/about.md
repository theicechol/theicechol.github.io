---
permalink: /
title: "How can we make genetic tools work across bacteria?"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

I study why a genetic tool that works in one bacterium can behave differently in another, and what makes plasmids persist as bacteria grow. At MIT, I bring those questions to living therapeutics, where a microbe needs to keep doing its job inside a community.

## Selected research

- **Portable CRISPR activation** · *Metabolic Engineering* (2021). We showed that a gene activation system developed in *E. coli* could regulate two metabolic pathways in *Pseudomonas putida*. [Read the paper (DOI)](https://doi.org/10.1016/j.ymben.2021.04.002)
- **How many plasmids can bacteria carry?** · *Open Biology* (2025), perspective. I examined why the number of plasmids a bacterium can maintain depends on how those plasmids coexist and what they cost their host. [Read the perspective (DOI)](https://doi.org/10.1098/rsob.240378)
- **cSAGE for non-model bacteria** · *bioRxiv* (2026), preprint. We report a way to compare how engineered pathways perform across bacterial hosts that have been difficult to study. [Read the preprint (DOI)](https://doi.org/10.64898/2026.04.17.717921)

## About me

<figure style="margin: 1.5rem 0;">
  <img src="/images/260901_Ice_Thailand_v1.png" alt="Ice's academic and research journey from Thailand to Seattle and Boston" style="display: block; width: 100%; height: auto; margin: 0 auto;">
</figure>

I grew up in Thailand, studied organic chemistry at Mahidol University, and worked on enzyme biocatalysis at VISTEC. I moved to Seattle for my Ph.D. at the University of Washington and then to Boston for my postdoctoral work with James Collins at MIT. Outside the lab, I enjoy hiking, Muay Thai, and cooking Thai food. [Read my CV](/cv/)

## Recent Updates

{% assign posts = site.blog | where_exp: "post", "post.published != false" %}
{% assign updates = site.publications | concat: site.talks | concat: site.teaching | concat: posts | where_exp: "item", "item.date" | sort: "date" | reverse %}

<div class="recent-updates">
{% for item in updates limit: 6 %}
  {% if item.collection == "publications" %}
    {% assign update_type = "Publication" %}
  {% elsif item.collection == "talks" %}
    {% assign update_type = item.type | default: "Talk" %}
  {% elsif item.collection == "teaching" %}
    {% assign update_type = "Teaching" %}
  {% else %}
    {% assign update_type = "Blog" %}
  {% endif %}
  <div class="recent-update">
    <div class="recent-update__meta">{% include event-date.html entry=item %} · {{ update_type }}</div>
    <a class="recent-update__title" href="{{ item.url | relative_url }}">{{ item.title }}</a>
    {% if item.excerpt %}<div class="recent-update__excerpt">{{ item.excerpt | strip_html | strip_newlines }}</div>{% endif %}
  </div>
{% endfor %}
</div>

## Teaching & Outreach

- I helped co-found **SynBio4ALL** to expand access to synthetic biology education for African students. [Introductory lecture](/teaching/2023_SynBio4ALL-Intro)
- My **HOM Screw** lectures connect synthetic biology with chemistry. [SynBioChem lecture](/teaching/2026_HOM-Screw-SynBioChem-Lecture)
- I contributed to **UNESCO's engineering biology curriculum guidelines** for higher education. [Read the curriculum framework](/publication/20_Chaiyen-Fahmi-Khomfoi-Kiattisewee-2026)

<img src="/images/logo-SynBio4ALL.png" alt="SynBio4ALL" width="140" loading="lazy">
