<div class="publications">

<h4 class="pub-subhead">Conference Papers</h4>
<ol class="bibliography">

{% for link in site.data.publications.conference %}

<li class="pub-item">
  <div class="pub-header">
    {% if link.conference_short %}
    <span class="pub-venue-badge">{{ link.conference_short }}</span>
    {% endif %}
    <span class="title">{% if link.pdf %}<a href="{{ link.pdf }}">{{ link.title }}</a>{% else %}{{ link.title }}{% endif %}</span>
  </div>
  <div class="author">{{ link.authors }}</div>
  <div class="periodical"><em>{{ link.conference }}</em></div>
  <div class="links">
    {% if link.pdf %}
    <a href="{{ link.pdf }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener">PDF</a>
    {% endif %}
    {% if link.code %}
    <a href="{{ link.code }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener">Code</a>
    {% endif %}
    {% if link.page %}
    <a href="{{ link.page }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener">Project Page</a>
    {% endif %}
    {% if link.bibtex %}
    <a href="{{ link.bibtex }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener">BibTex</a>
    {% endif %}
    {% if link.notes %}
    <strong><i class="notes">{{ link.notes }}</i></strong>
    {% endif %}
    {% if link.others %}
    {{ link.others }}
    {% endif %}
  </div>
  {% if link.image %}
  <div class="pub-figure">
    {% if link.pdf %}<a href="{{ link.pdf }}" target="_blank" rel="noopener">{% endif %}
    <img src="{{ link.image }}" class="pub-large-fig{% if link.image_tall %} pub-tall-fig{% endif %}" alt="{{ link.title | strip_html | escape }}" loading="lazy">
    {% if link.pdf %}</a>{% endif %}
  </div>
  {% endif %}
</li>

{% endfor %}

</ol>

<h4 class="pub-subhead">Preprints</h4>
<ol class="bibliography">

{% for link in site.data.publications.preprints %}

<li class="pub-item">
  <div class="pub-header">
    {% if link.conference_short %}
    <span class="pub-venue-badge">{{ link.conference_short }}</span>
    {% endif %}
    <span class="title">{% if link.pdf %}<a href="{{ link.pdf }}">{{ link.title }}</a>{% else %}{{ link.title }}{% endif %}</span>
  </div>
  <div class="author">{{ link.authors }}</div>
  <div class="periodical"><em>{{ link.conference }}</em></div>
  <div class="links">
    {% if link.pdf %}
    <a href="{{ link.pdf }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener">PDF</a>
    {% endif %}
    {% if link.code %}
    <a href="{{ link.code }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener">Code</a>
    {% endif %}
    {% if link.page %}
    <a href="{{ link.page }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener">Project Page</a>
    {% endif %}
    {% if link.bibtex %}
    <a href="{{ link.bibtex }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener">BibTex</a>
    {% endif %}
    {% if link.notes %}
    <strong><i class="notes">{{ link.notes }}</i></strong>
    {% endif %}
    {% if link.others %}
    {{ link.others }}
    {% endif %}
  </div>
  {% if link.image %}
  <div class="pub-figure">
    {% if link.pdf %}<a href="{{ link.pdf }}" target="_blank" rel="noopener">{% endif %}
    <img src="{{ link.image }}" class="pub-large-fig{% if link.image_tall %} pub-tall-fig{% endif %}" alt="{{ link.title | strip_html | escape }}" loading="lazy">
    {% if link.pdf %}</a>{% endif %}
  </div>
  {% endif %}
</li>

{% endfor %}

</ol>
</div>
