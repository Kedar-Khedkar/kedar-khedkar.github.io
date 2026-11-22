---
title: Reel Links
icon: fas fa-link
order: 5
---

Apps and websites I mention in my Instagram reels.

<!-- Links live in _data/reel_links.yml -->
<input id="reel-search" class="form-control mb-4" type="search" placeholder="Search apps and sites..." aria-label="Search links">
<div class="row" id="reel-links">
{% for link in site.data.reel_links %}
<div style="margin-bottom: 1.5rem" class="col-12 col-md-6 reel-card" data-search="{{ link.name | append: ' ' | append: link.description | append: ' ' | append: link.reel | downcase | escape }}">
<div class="card h-100">
<div class="card-body d-flex flex-column">
<h5 class="card-title mb-2">{{ link.name }}</h5>
<p class="card-text mb-2">{{ link.description }}</p>
{% if link.reel %}<small class="text-muted mb-3"><i class="fab fa-instagram me-1"></i>{{ link.reel }}</small>{% endif %}
<div class="mt-auto d-flex flex-wrap" style="gap: 0.5rem">
{% if link.website %}<a class="btn btn-sm btn-outline-secondary" href="{{ link.website }}" target="_blank" rel="noopener"><i class="fas fa-globe me-1"></i>Website</a>{% endif %}
{% if link.github %}<a class="btn btn-sm btn-outline-secondary" href="{{ link.github }}" target="_blank" rel="noopener"><i class="fab fa-github me-1"></i>GitHub</a>{% endif %}
{% if link.playstore %}<a class="btn btn-sm btn-outline-secondary" href="{{ link.playstore }}" target="_blank" rel="noopener"><i class="fab fa-google-play me-1"></i>Play Store</a>{% endif %}
</div>
</div>
</div>
</div>
{% endfor %}
</div>
<p id="reel-empty" class="text-muted mt-3" hidden>No links match your search.</p>

<script>
  document.getElementById('reel-search').addEventListener('input', function () {
    const q = this.value.trim().toLowerCase();
    let shown = 0;
    document.querySelectorAll('.reel-card').forEach(function (card) {
      const match = card.dataset.search.includes(q);
      card.hidden = !match;
      if (match) shown++;
    });
    document.getElementById('reel-empty').hidden = shown > 0;
  });
</script>
