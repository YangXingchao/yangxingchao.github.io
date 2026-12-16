---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% if author.googlescholar %}
  You can also find my articles on <u><a href="{{author.googlescholar}}">my Google Scholar profile</a>.</u>
{% endif %}

{% include base_path %}

<style>
/* Publication card spacing */
.publications-list .list__item { margin-bottom: 1.4em; }
/* Remove the theme’s top margin from publication teasers. */
.publications-list .content-image { margin-top: 0; }
.publications-list .archive__item-title { font-size: 1.1em; font-weight: normal; line-height: 1.25; margin: 0 0 0.25em; }
.publications-list .archive__item-excerpt { font-size: 0.95em; line-height: 1.35; margin: 0.3em 0; }
.publications-list .content-details > p { font-size: 0.95em; line-height: 1.35; margin: 0.3em 0; }
.publications-list .publication-meta + p { font-size: 0.875em; padding-top: 4px; }
.publications-list .publication-meta + p a { color: inherit; text-decoration: none; }
.publications-list .publication-meta + p a:visited { color: inherit; }
.publications-list .publication-meta + p a:hover { color: inherit; text-decoration: underline; }
.publications-list .publication-meta + p a:focus-visible { outline: 2px solid currentColor; outline-offset: 2px; }
.publications-list .content-wrapper { display: flex; align-items: flex-start; }
.publications-list .content-details { min-width: 0; }
.publications-list .publication-meta { display: flex; flex-wrap: wrap; gap: 0.2em 0.65em; align-items: baseline; }
.publications-list .publication-meta a:any-link { color: inherit; text-decoration: underline; opacity: 1; position: relative; }
.publications-list .publication-meta a:hover::before,
.publications-list .publication-meta a:hover::after { position: absolute; top: 0; }
.publications-list .publication-meta a:hover::before { content: "["; right: 100%; }
.publications-list .publication-meta a:hover::after { content: "]"; left: 100%; }
@media (width > 700px) {
  .publications-list .content-image + .content-details { padding-top: 4px; }
}
@media (max-width: 700px) {
  .publications-list .content-wrapper { flex-direction: column; }
  .publications-list .content-details { padding-left: 0; width: 100%; }
  .publications-list .content-image { max-width: 100%; margin-bottom: 0.5em; }
}
</style>

<div class="publications-list">
{% for post in site.publications reversed%}
  {% if post.pubtype == "publications" %}
    {% include publication-card.html %}
  {% endif %}
{% endfor %}
</div>
