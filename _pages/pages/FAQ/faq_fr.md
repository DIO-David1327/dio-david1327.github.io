---
lang: fr
layout: page
role: FAQ
sous-role: Pages
title: "FAQ"
description: "Questions fréquemment posées concernant DIO-TOOLS-David1327."
permalink: /fr/pages/faq.html
cover_image: ""
categories: menu
published: true
---
<!-- Banner -->
<!-- Note: The "styleN" class below should match that of the header element. -->
<section id="banner" class="style1">
	<div class="inner" style="width: auto;">
		<span class="image">
			<img src="/img/site/pic07.jpg" alt="" />
		</span>
		<header class="major">
			<h1>DIO-TOOLS-David1327 FAQ</h1>
		</header>
		<div class="content">
			<p>Vous trouverez ici des réponses aux questions fréquemment posées concernant DIO-TOOLS-David1327.</p>
		</div>
	</div>
</section>

<div class="faq-container" style="margin: 0 20px 0 20px;">
  <!-- SOMMAIRE AVEC ID -->
  <div id="sommaire" style="background: rgba(0,0,0,0.03); padding: 1.5rem; border-radius: 8px; margin-bottom: 2rem; border: 1px solid #ddd; scroll-margin-top: 100px;">
    <h3 style="margin-top: 0; color: #78C000;">Sommaire des questions</h3>
    <ul>
        {% for item in site.data.faq_fr %}
          <li><a href="#{{ item.id }}" class="faq-nav-link" style="text-decoration: none; color: #8fc77c;">{{ item.question }}</a></li>
        {% endfor %}
    </ul>
  </div>

  {% assign faq_list = site.data.faq_fr %}
  {% for item in faq_list %}
    {% assign prev_index = forloop.index0 | minus: 1 %}
    {% assign next_index = forloop.index0 | plus: 1 %}

    <details id="{{ item.id }}" style="margin-bottom: 1.5rem; padding: 1rem; border: 1px solid #ddd; border-radius: 8px; scroll-margin-top: 100px;">
      <summary style="font-weight: bold; cursor: pointer; font-size: 1.1em;">
        {{ item.question }} 
        <a href="#{{ item.id }}" style="font-size: 0.8em; margin-left: 8px; color: #7289da; text-decoration: none;" title="Lien direct vers cette réponse">🔗</a>
      </summary>
      
      <div style="margin-top: 1rem;">
        {{ item.answer | markdownify }}
      </div>

      <!-- NAVIGATION PRÉCÉDENT / SOMMAIRE / SUIVANT -->
      <div class="dio-item-nav">

        <!-- Précédent -->
        <div class="dio-nav-prev">
          {% unless forloop.first %}
            {% assign prev_item = faq_list[prev_index] %}
            <a href="#{{ prev_item.id }}" class="faq-nav-link dio-nav-link" style="color: #7289da;">
              <span>⬅️</span>
              <span>{{ prev_item.question }}</span>
            </a>
          {% endunless %}
        </div>

        <!-- Retour au sommaire -->
        <div class="dio-nav-center">
          <a href="#sommaire" class="dio-nav-link" style="color: #78C000;">
            ⬆️ Retour au sommaire
          </a>
        </div>

        <!-- Suivant -->
        <div class="dio-nav-next">
          {% unless forloop.last %}
            {% assign next_item = faq_list[next_index] %}
            <a href="#{{ next_item.id }}" class="faq-nav-link dio-nav-link" style="color: #7289da;">
              <span>{{ next_item.question }}</span>
              <span>➡️</span>
            </a>
          {% endunless %}
        </div>

      </div>
    </details>
  {% endfor %}
</div>

<script>
  function openTargetSection() {
    if (window.location.hash) {
      const target = document.querySelector(window.location.hash);
      if (target && target.tagName === 'DETAILS') {
        // 1. Ferme tous les autres accordéons de la page
        document.querySelectorAll('.faq-container details').forEach(detail => {
          if (detail !== target) {
            detail.open = false;
          }
        });

        // 2. Ouvre celui qui a été cliqué et défile jusqu'à lui
        target.open = true;
        target.scrollIntoView({ behavior: 'smooth' });
      }
    }
  }

  // S'exécute au chargement de la page (lien Discord)
  window.addEventListener('DOMContentLoaded', openTargetSection);
  // S'exécute à chaque clic dans le sommaire ou sur l'icône 🔗
  window.addEventListener('hashchange', openTargetSection);

  // Bonus : si on reclique sur le même lien du sommaire alors qu'il avait été refermé manuellement
  document.querySelectorAll('.faq-container a[href^="#"]').forEach(link => {
    link.addEventListener('click', () => {
      setTimeout(openTargetSection, 10);
    });
  });
</script>