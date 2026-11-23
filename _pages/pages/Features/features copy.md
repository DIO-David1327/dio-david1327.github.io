---
lang: fr
layout: page
title: "Fonctionnalités - DIO-Tools ok"
permalink: /fr/thtbtbg/test
published: false
---

<!-- CSS de Fancyapps Carousel -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fancyapps/ui@5.0/dist/fancybox/fancybox.css" />
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fancyapps/ui@5.0/dist/carousel/carousel.css" />
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fancyapps/ui@5.0/dist/carousel/carousel.thumbs.css" />


<!-- Banner -->
<!-- Note: The "styleN" class below should match that of the header element. -->
<section id="banner" class="style2">
	<div class="inner" style="width: auto;">
		<span class="image">
			<img src="/img/site/pic07.jpg" alt="" />
		</span>
		<header class="major">
			<h1>Fonctionnalités de DIO-TOOLS-David1327</h1>
		</header>
		<div class="content">
			<p>Vous trouverez ici la description détaillée des fonctions du DIO-TOOLS-David1327.</p>
		</div>
	</div>
</section>

<!-- Main -->
<div id="main">
	<!-- One -->
	<section id="one">
		<div class="inner">
			<p>Dio-tools est une petite extension pour le jeu par navigateur grepolis. Il propose, entre autres,
				quelques affichages (compteur de Birèmes, force d'unité...), une boîte de sélection de smileys pour les
				champs de saisie de texte, des options d'échange et quelques modifications de mise en page. Presque
				chaque fonctionnalité peut être désactivée dans les paramètres.</p>
			<p> En ouvrant la page de paramètres "DIO-TOOLS-David1327", cela se fait avec le bouton de paramètres <img
					alt="Bouton dio parametres" style="vertical-align: middle;"
					src="/img/site/btn-dio-settings.png">
				sur la barre latérale droite de la page principale du jeu, nous pouvons voir l'existence de 9 onglets
				différents, chacun fournissant plusieurs modules qui peuvent être activés ou désactivé. selon votre
				besoin.
			</p>
		</div>
	</section>
<div class="f-carousel" id="myCarousel" style="margin-bottom: 2rem;">
    <div class="f-carousel__slide" data-thumb-src="{{ site.baseurl }}/img/site/Features/carousel/fr/1-unites.png">
        <img src="{{ site.baseurl }}/img/site/Features/carousel/fr/1-unites.png" width="100%" alt="Unités" />
    </div>
    <div class="f-carousel__slide" data-thumb-src="{{ site.baseurl }}/img/site/Features/carousel/fr/2-icones-de-la-ville.png">
        <img src="{{ site.baseurl }}/img/site/Features/carousel/fr/2-icones-de-la-ville.png" width="100%" alt="Ville" />
    </div>
    <div class="f-carousel__slide" data-thumb-src="{{ site.baseurl }}/img/site/Features/carousel/fr/3-forum.png">
        <img src="{{ site.baseurl }}/img/site/Features/carousel/fr/3-forum.png" width="100%" alt="Forum" />
    </div>
    <div class="f-carousel__slide" data-thumb-src="{{ site.baseurl }}/img/site/Features/carousel/fr/4-commerce.png">
        <img src="{{ site.baseurl }}/img/site/Features/carousel/fr/4-commerce.png" width="100%" alt="Commerce" />
    </div>
    <div class="f-carousel__slide" data-thumb-src="{{ site.baseurl }}/img/site/Features/carousel/fr/5-disposition.png">
        <img src="{{ site.baseurl }}/img/site/Features/carousel/fr/5-disposition.png" width="100%" alt="Disposition" />
    </div>
    <div class="f-carousel__slide" data-thumb-src="{{ site.baseurl }}/img/site/Features/carousel/fr/6-attaque.png">
        <img src="{{ site.baseurl }}/img/site/Features/carousel/fr/6-attaque.png" width="100%" alt="Attaque" />
    </div>
    <div class="f-carousel__slide" data-thumb-src="{{ site.baseurl }}/img/site/Features/carousel/fr/7-divers.png">
        <img src="{{ site.baseurl }}/img/site/Features/carousel/fr/7-divers.png" width="100%" alt="Divers" />
    </div>
    <div class="f-carousel__slide" data-thumb-src="{{ site.baseurl }}/img/site/Features/carousel/fr/8-premium.png">
        <img src="{{ site.baseurl }}/img/site/Features/carousel/fr/8-premium.png" width="100%" alt="Premium" />
    </div>
    <div class="f-carousel__slide" data-thumb-src="{{ site.baseurl }}/img/site/Features/carousel/fr/9-quack.png">
        <img src="{{ site.baseurl }}/img/site/Features/carousel/fr/9-quack.png" width="100%" alt="Quack" />
    </div>
</div>


<div class="faq-container" style="margin: 0 20px 0 20px;">

  <!-- SOMMAIRE AVEC ID -->
  <div id="sommaire" style="background: rgba(0,0,0,0.03); padding: 1.5rem; border-radius: 8px; margin-bottom: 2rem; border: 1px solid #ddd; scroll-margin-top: 100px;">
    <h3 style="margin-top: 0; color: #78C000;">Sommaire des fonctionnalités</h3>
    {% assign categories = site.data.features_fr | group_by: "category" %}
    <ul>
      {% for cat in categories %}
        <li><strong>{{ cat.name }}</strong>
          <ul>
            {% for item in cat.items %}
              <li><a href="#{{ item.id }}" style="text-decoration: none; color: #8fc77c;">{{ item.title }}</a></li>
            {% endfor %}
          </ul>
        </li>
      {% endfor %}
    </ul>
  </div>

  <!-- BOUCLE DES FONCTIONNALITÉS -->
  {% for cat in categories %}
    <h2 style="border-bottom: 2px solid #78C000; padding-bottom: 5px; margin-top: 2rem; color: #78C000;">{{ cat.name }}</h2>
    
    {% for item in cat.items %}
      <details id="{{ item.id }}" style="margin-bottom: 1.5rem; padding: 1rem; border: 1px solid #ddd; border-radius: 8px; scroll-margin-top: 90px;">
        <summary style="font-weight: bold; cursor: pointer; font-size: 1.1em;">
          {{ item.title }} 
          <a href="#{{ item.id }}" style="font-size: 0.8em; margin-left: 8px; color: #7289da; text-decoration: none;" title="Lien direct">🔗</a>
        </summary>
        
        <div style="margin-top: 1rem;">
          <!-- Bloc miniature + texte -->
          <div style="display: flex; align-items: center; gap: 20px; margin-bottom: 1rem;">
            {% if item.icon %}
                <img src="{{ item.icon | relative_url }}" alt="{{ item.title }}" style="max-width: 150px; border-radius: 4px;">
            {% else %}
                <div style="max-width: 150px; border-radius: 4px;"></div>
            {% endif %}
            <div>
              <p style="margin: 0 0 8px 0; font-weight: bold; color: #78C000; font-size: 1.05em;">{{ item.title }}</p>
              <p style="margin: 0;">{{ item.description }}</p>
            </div>
          </div>

          {% if item.howto %}
            <div><strong>Description détaillée :</strong> {{ item.howto | markdownify }}</div>
          {% endif %}

          {% if item.detail_img %}
            <div style="margin-top: 1rem;">
              <img src="{{ item.detail_img | relative_url }}" alt="Détail de la fonction" style="width: 100%; border-radius: 6px;">
            </div>
          {% endif %}

          <!-- BOUTON RETOUR AU SOMMAIRE -->
          <div style="text-align: right; margin-top: 1.5rem; border-top: 1px dashed #ddd; padding-top: 10px;">
            <a href="#sommaire" style="display: inline-flex; align-items: center; gap: 5px; text-decoration: none; color: #7289da; font-weight: bold; font-size: 0.9em;">
              ⬆️ Retour au sommaire
            </a>
          </div>

        </div>
      </details>
    {% endfor %}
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

<!-- Scripts -->
<!-- Fancybox Scripts -->
<script src="https://cdn.jsdelivr.net/npm/@fancyapps/ui@5.0/dist/fancybox/fancybox.umd.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@fancyapps/ui@5.0/dist/fancybox/l10n/de.umd.js"></script>
<script>
	Fancybox.bind('[data-fancybox="gallery"]', {
		l10n: Fancybox.l10n.de
	});    
</script>
<!-- carousel Scripts -->
<script src="https://cdn.jsdelivr.net/npm/@fancyapps/ui@5.0/dist/carousel/carousel.umd.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@fancyapps/ui@5.0/dist/carousel/carousel.thumbs.umd.js"></script>
<script>
	const container = document.getElementById("myCarousel");
	const options = { Dots: false, Thumbs: { type: "classic", }, };
	new Carousel(container, options, { Thumbs });
</script>