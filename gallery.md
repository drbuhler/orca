---
layout: page
title: Gallery 2026
permalink: /gallery/
description: Chronicles of the journey
featured_image: grandcanyon.jpg
---

<style>
.orcas-gallery {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
  margin-top: 20px;
}

.orcas-gallery figure {
  margin: 0;
}

.orcas-gallery a {
  display: block;
  cursor: zoom-in;
}

.orcas-gallery img {
  width: 100%;
  height: auto;
  border-radius: 4px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
  object-fit: cover;
  aspect-ratio: 4/3;
}

.orcas-gallery .caption-text {
  margin-bottom: 0;
  font-size: 15px;
}

.gallery-credit {
  margin: 0 0 8px;
  color: #aeb0b1;
  font-style: italic;
}

.orcas-lightbox {
  display: none;
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.9);
  z-index: 9999;
  align-items: center;
  justify-content: center;
  cursor: zoom-out;
}

.orcas-lightbox.is-open {
  display: flex;
}

.orcas-lightbox img {
  max-width: 95vw;
  max-height: 95vh;
  width: auto;
  height: auto;
  object-fit: contain;
  border-radius: 0;
  aspect-ratio: auto;
  box-shadow: none;
}

/* Makes the gallery responsive for mobile viewing */
@media (max-width: 768px) {
  .orcas-gallery {
    grid-template-columns: repeat(2, 1fr);
  }
}
@media (max-width: 480px) {
  .orcas-gallery {
    grid-template-columns: 1fr;
  }
}
</style>

<h2>The Finished House</h2>
<p class="gallery-credit">Photos by Matt Sansone</p>
<div class="orcas-gallery">
  <figure>
    <a href="{{ site.baseurl }}/images/gallery/glam-house-day.jpg">
      <img src="{{ site.baseurl }}/images/gallery/thumbs/glam-house-day.jpg" alt="The house." loading="lazy">
    </a>
    <figcaption class="caption-text">The house.</figcaption>
  </figure>
  <figure>
    <a href="{{ site.baseurl }}/images/gallery/glam-house-dusk.jpg">
      <img src="{{ site.baseurl }}/images/gallery/thumbs/glam-house-dusk.jpg" alt="The house at dusk." loading="lazy">
    </a>
    <figcaption class="caption-text">The house at dusk.</figcaption>
  </figure>
  <figure>
    <a href="{{ site.baseurl }}/images/gallery/glam-house-front.jpg">
      <img src="{{ site.baseurl }}/images/gallery/thumbs/glam-house-front.jpg" alt="The front of the house." loading="lazy">
    </a>
    <figcaption class="caption-text">The front of the house.</figcaption>
  </figure>
  <figure>
    <a href="{{ site.baseurl }}/images/gallery/glam-entry.jpg">
      <img src="{{ site.baseurl }}/images/gallery/thumbs/glam-entry.jpg" alt="The entry." loading="lazy">
    </a>
    <figcaption class="caption-text">The entry.</figcaption>
  </figure>
  <figure>
    <a href="{{ site.baseurl }}/images/gallery/glam-living-room.jpg">
      <img src="{{ site.baseurl }}/images/gallery/thumbs/glam-living-room.jpg" alt="The living room." loading="lazy">
    </a>
    <figcaption class="caption-text">The living room.</figcaption>
  </figure>
  <figure>
    <a href="{{ site.baseurl }}/images/gallery/glam-dining.jpg">
      <img src="{{ site.baseurl }}/images/gallery/thumbs/glam-dining.jpg" alt="The dining room." loading="lazy">
    </a>
    <figcaption class="caption-text">The dining room.</figcaption>
  </figure>
  <figure>
    <a href="{{ site.baseurl }}/images/gallery/glam-kitchen.jpg">
      <img src="{{ site.baseurl }}/images/gallery/thumbs/glam-kitchen.jpg" alt="The kitchen." loading="lazy">
    </a>
    <figcaption class="caption-text">The kitchen.</figcaption>
  </figure>
  <figure>
    <a href="{{ site.baseurl }}/images/gallery/glam-loft.jpg">
      <img src="{{ site.baseurl }}/images/gallery/thumbs/glam-loft.jpg" alt="The loft." loading="lazy">
    </a>
    <figcaption class="caption-text">The loft.</figcaption>
  </figure>
  <figure>
    <a href="{{ site.baseurl }}/images/gallery/glam-master-bedroom.jpg">
      <img src="{{ site.baseurl }}/images/gallery/thumbs/glam-master-bedroom.jpg" alt="The master bedroom." loading="lazy">
    </a>
    <figcaption class="caption-text">The master bedroom.</figcaption>
  </figure>
  <figure>
    <a href="{{ site.baseurl }}/images/gallery/glam-master-bath.jpg">
      <img src="{{ site.baseurl }}/images/gallery/thumbs/glam-master-bath.jpg" alt="The master bath." loading="lazy">
    </a>
    <figcaption class="caption-text">The master bath.</figcaption>
  </figure>
  <figure>
    <a href="{{ site.baseurl }}/images/gallery/glam-bedroom.jpg">
      <img src="{{ site.baseurl }}/images/gallery/thumbs/glam-bedroom.jpg" alt="A bedroom." loading="lazy">
    </a>
    <figcaption class="caption-text">A bedroom.</figcaption>
  </figure>
  <figure>
    <a href="{{ site.baseurl }}/images/gallery/glam-view-morro-rock.jpg">
      <img src="{{ site.baseurl }}/images/gallery/thumbs/glam-view-morro-rock.jpg" alt="The view toward Morro Rock." loading="lazy">
    </a>
    <figcaption class="caption-text">The view toward Morro Rock.</figcaption>
  </figure>
  <figure>
    <a href="{{ site.baseurl }}/images/gallery/glam-house-and-bay.jpg">
      <img src="{{ site.baseurl }}/images/gallery/thumbs/glam-house-and-bay.jpg" alt="The house and the bay." loading="lazy">
    </a>
    <figcaption class="caption-text">The house and the bay.</figcaption>
  </figure>
</div>

<h2>Before &amp; Construction</h2>
<div class="orcas-gallery">
  {% assign fall = "2026-10-orcas-rough-in.jpg,2026-10-orcas-insulation-wide.jpg,2026-10-orcas-bathroom-drywall.jpg,2026-10-orcas-drywall-corner-window.jpg,2026-10-orcas-drywall-upstairs-ocean-view.jpg,2026-10-orcas-front-scaffold.jpg,2026-10-orcas-interior-white-walls.jpg,2026-10-orcas-shower-backer-board.jpg,2026-11-orcas-kitchen-cabinets.jpg,2026-11-orcas-living-room-flooring.jpg,2026-11-orcas-purple-door-paint.jpg,2026-11-orcas-landscaping.jpg" | split: "," %}
  {% for file in fall %}
    <a href="{{ site.baseurl }}/images/posts/{{ file }}">
      <img src="{{ site.baseurl }}/images/gallery/thumbs/{{ file }}" alt="Before and construction in Morro Bay" loading="lazy">
    </a>
  {% endfor %}
  {% assign summer = "orca-exterior-36-36.jpg,orca-exterior-38-38.jpg,orca-exterior-40-40.jpg,orca-exterior-41-41.jpg,orca-exterior-42-42.jpg,orca-exterior-44-44.jpg,orca-exterior-46-46.jpg,orca-exterior-48-48.jpg,lumber-delivery.jpg,siding-scaffold.jpg,sun-scaffold.jpg,progress-street-view.jpg,interior-demo-bath-1.jpg,interior-demo-bath-2.jpg" | split: "," %}
  {% for file in summer %}
    <a href="{{ site.baseurl }}/images/07-26/{{ file }}">
      <img src="{{ site.baseurl }}/images/gallery/thumbs/{{ file }}" alt="Before and construction in Morro Bay" loading="lazy">
    </a>
  {% endfor %}
  {% assign spring = "01,02,05,07,09,10,14,19,20,21,25,30,32,35,36,37,38,39,41,42,43,44,46,48,49,50,51,52,53,54" | split: "," %}
  {% for num in spring %}
    <a href="{{ site.baseurl }}/images/04-26/{{ num }}-498-orcas-{{ num }}.jpg">
      <img src="{{ site.baseurl }}/images/gallery/thumbs/{{ num }}-498-orcas-{{ num }}.jpg" alt="Before and construction in Morro Bay" loading="lazy">
    </a>
  {% endfor %}
</div>

<script>
(function () {
  var box = document.createElement("div");
  box.className = "orcas-lightbox";
  box.setAttribute("role", "dialog");
  box.setAttribute("aria-modal", "true");
  box.innerHTML = "<img alt=\"\">";
  document.body.appendChild(box);
  var img = box.querySelector("img");
  function close() {
    box.classList.remove("is-open");
    img.removeAttribute("src");
    img.alt = "";
  }
  box.addEventListener("click", close);
  document.addEventListener("keydown", function (e) {
    if (e.key === "Escape") close();
  });
  document.querySelectorAll(".orcas-gallery a").forEach(function (a) {
    a.addEventListener("click", function (e) {
      if (e.metaKey || e.ctrlKey || e.shiftKey || e.altKey || e.button !== 0) return;
      e.preventDefault();
      var thumb = a.querySelector("img");
      img.src = a.href;
      img.alt = thumb ? thumb.alt : "";
      box.classList.add("is-open");
    });
  });
})();
</script>
