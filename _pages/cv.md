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
* **Hanyang University**, Seoul, South Korea (Mar 2025 - Present)
  * M.S./Ph.D. integrated program in Computer Science
  * Advisor: Prof. [Sungyoon Lee](https://sites.google.com/view/sungyoon-lee/) (LRNING Lab)

* **Hanyang University**, Seoul, South Korea (Mar 2021 - Feb 2025)
  * B.S. in Computer Science


Research Interests
======
* Implicit bias of optimization
* Generalization in deep learning
* Training dynamics of neural networks
* Edge of Stability
* Flat-minima methods 

Publications
======
*[C] Conference · [J] Journal · [W] Workshop*

  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>


<!-- Skills
======
* **Programming**: Python, PyTorch, JAX
* **Research**: Empirical study of neural network training, theoretical analysis of optimization
* **Languages**: Korean (native), English (proficient) -->


<!-- 
나중에 추가할 만한 섹션들 (지금은 비워두거나 주석 처리):

Honors and Awards
======
* (수상 경력이 생기면 여기에 추가)


-->

Talks/Presentations
======
  <ul>{% for post in site.talks reversed %}
    {% include archive-single-talk-cv.html  %}
  {% endfor %}</ul>


Teaching
======
* Teaching Assistant, *AI Paper Research* (인공지능논문연구), Hanyang University (Fall 2026)


Service
======
* Volunteer, NeurIPS 2026


---

*Last updated: December 2026*
