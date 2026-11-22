---
title: Reel Links
icon: fas fa-link
order: 5
---

Apps and websites I mention in my Instagram reels.

<!-- Links live in _data/reel_links.yml -->
<input id="reel-search" class="form-control mb-4" type="search" placeholder="Search apps and sites..." aria-label="Search links">
<div class="row g-3" id="reel-links">
{% for link in site.data.reel_links %}
<div class="col-12 col-md-6 reel-card" data-search="{{ link.name | append: ' ' | append: link.description | append: ' ' | append: link.reel | downcase | escape }}">
<a class="card h-100 text-decoration-none" href="{{ link.url }}" target="_blank" rel="noopener">
<div class="card-body">
<h5 class="card-title mb-2">{{ link.name }} <i class="fas fa-external-link-alt fa-xs ms-1"></i></h5>
<p class="card-text mb-2">{{ link.description }}</p>
{% if link.reel %}<small class="text-muted"><i class="fab fa-instagram me-1"></i>{{ link.reel }}</small>{% endif %}
</div>
</a>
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
