---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

## Publications

### Peer Reviewed
**Saxena, M.**, Garg, V., Ray, B., Mishra, A., & Singh, M. (2025, May). Understanding Narratives of Trauma on Social Media. In *Proceedings of the 17th ACM Web Science Conference 2025* (pp. 338-347). [Paper](https://dl.acm.org/doi/full/10.1145/3717867.3717892) [Code](https://github.com/saxenamansi/TraumaNarratives)


### In Preparation

**Saxena, M.**, Garg, V., Mishra, A., \& Singh, M. (2027). ``She was Asking for It'': Do LLMs Reproduce Sexual Violence Myths?
Haque, A., Singh, M., & **Saxena, M.** (2027). Moral Foundations in War News: An Entity-Centric Cross-Publisher Analysis. International AAAI Conference on Web and Social Media (revise and resubmit)

### Under Review

Koyama, Y., Chen, G., & **Saxena, M.** (2026) The Infrastructure Divide: Analyzing Community Stance on Data Center Development via Reddit. Journal of Urban Planning and Development

{% if site.author.googlescholar %}
  <div class="wordwrap">You can also find my articles on <a href="{{site.author.googlescholar}}">my Google Scholar profile</a>.</div>
{% endif %}

{% include base_path %}

<!-- New style rendering if publication categories are defined -->
{% if site.publication_category %}
  {% for category in site.publication_category  %}
    {% assign title_shown = false %}
    {% for post in site.publications reversed %}
      {% if post.category != category[0] %}
        {% continue %}
      {% endif %}
      {% unless title_shown %}
        <h2>{{ category[1].title }}</h2><hr />
        {% assign title_shown = true %}
      {% endunless %}
      {% include archive-single.html %}
    {% endfor %}
  {% endfor %}
{% else %}
  {% for post in site.publications reversed %}
    {% include archive-single.html %}
  {% endfor %}
{% endif %}



