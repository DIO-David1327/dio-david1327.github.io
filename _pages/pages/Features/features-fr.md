---
lang: fr
layout: page
sous-role: Pages
role: Features
title: "Fonctionnalités"
description: "Vous trouverez les description détaillée des fonctions du script DIO-TOOLS-David1327."
permalink: /fr/pages/features/
redirect_from: /fr/pages/Features/
---

<!-- Banner -->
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

  <!-- FENÊTRE INTERACTIVE (Intégrée proprement via une iframe étanche) -->
  <div style="max-width: 870px; margin: auto;">
      <iframe src="{{ '/fr/settings-widget.html' | relative_url }}" style="width: 100%; height: 550px; border: none; overflow: hidden;" scrolling="no"></iframe>
  </div>

  <div class="faq-container" style="margin: 40px 20px 0 20px;">

  <!-- SOMMAIRE AVEC ID (Modifié en grille multi-colonnes responsive) -->
  <div id="sommaire" style="background: rgba(0,0,0,0.05); padding: 1.5rem; border-radius: 8px; margin-bottom: 2rem; border: 1px solid #ddd; scroll-margin-top: 100px;">
    <h3 style="margin-top: 0; color: #78C000; margin-bottom: 1.2rem;">Sommaire des fonctionnalités</h3>
    
    {% assign categories = site.data.features_fr %}
    
    <!-- Création d'une liste globale à plat pour gérer Précédent / Suivant entre les catégories -->
    {% assign all_items = "" | split: "" %}
    {% for cat in categories %}
      {% for item in cat.items %}
        {% assign all_items = all_items | push: item %}
      {% endfor %}
    {% endfor %}
    
    <!-- Conteneur Grid -->
    <div style="display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 1.5rem;">
      {% for cat in categories %}
        <div style="background: rgba(255,255,255,0.03); padding: 1rem; border-radius: 6px; border: 1px solid rgba(255,255,255,0.1);">
          <strong style="color: #78C000; font-size: 1.1em; display: block; margin-bottom: 0.5rem; border-bottom: 1px solid rgba(120,192,0,0.3); padding-bottom: 4px;">
            {{ cat.category }}
          </strong>
          <ul style="margin: 0; padding-left: 1.2rem; list-style-type: disc;">
  {% for item in cat.items %}
    <li style="margin-bottom: 0.3rem;">
      <a href="#{{ item.id }}"
         class="feature-nav-link sommaire-tooltip-trigger"
         data-title="{{ item.title | escape }}{% if item.title2 %} &amp; {{ item.title2 | escape }}{% endif %}"
         data-desc="{{ item.description | strip_html | strip_newlines | escape }}"
         data-icon="{% if item.icon %}{{ item.icon | relative_url }}{% endif %}"
         style="text-decoration: none; color: #8fc77c; font-size: 0.95em;">
        {{ item.title }}
        {% if item.title2 %}
          & {{ item.title2 }}
          {% endif %} 
      </a>
    </li>
  {% endfor %}
</ul>
        </div>
      {% endfor %}
    </div>
  </div>

  <!-- BOUCLE DES FONCTIONNALITÉS -->
  {% assign global_index = 0 %}
  {% for cat in categories %}
    <h2 style="border-bottom: 2px solid #78C000; padding-bottom: 5px; margin-top: 2rem; color: #78C000;">{{ cat.category }}</h2>
    
    {% for item in cat.items %}
      {% assign prev_index = global_index | minus: 1 %}
      {% assign next_index = global_index | plus: 1 %}

      <details id="{{ item.id }}" style="margin-bottom: 1.5rem; padding: 1rem; border: 1px solid #ddd; border-radius: 8px; scroll-margin-top: 90px;">
        <summary style="font-weight: bold; cursor: pointer; font-size: 1.1em;" class="sommaire-tooltip-trigger"
         data-title="{{ item.title | escape }}{% if item.title2 %} &amp; {{ item.title2 | escape }}{% endif %}"
         data-desc="{{ item.description | strip_html | strip_newlines | escape }}"
         data-icon="{% if item.icon %}{{ item.icon | relative_url }}{% endif %}">
          {{ item.title }} 
          {% if item.title2 %}
          & {{ item.title2 }}
          {% endif %} 
          <a href="#{{ item.id }}" style="font-size: 0.8em; margin-left: 8px; color: #7289da; text-decoration: none;" title="Lien direct">🔗</a>
        </summary>
        
        <div style="margin-top: 1rem;">
          <div style="display: flex; align-items: center; gap: 20px; margin-bottom: 1rem;">
            {% if item.icon %}
                <img src="{{ item.icon | relative_url }}" alt="{{ item.title }}" style="max-width: 250px; border-radius: 4px; margin-bottom: auto;">
            {% endif %}
            <div>
              <p style="margin: 0 0 8px 0; font-weight: bold; color: #78C000; font-size: 1.05em;">{{ item.title }}</p>
                {% if item.title2 %}
                <p style="margin: 0 0 8px 0; font-weight: bold; color: #78C000; font-size: 1.05em;">{{ item.title2 }}</p>
                {% endif %}                
              <p style="margin: 0;">{{ item.description }}</p>
            </div>
          </div>

          {% if item.howto %}
            <div><strong>Description détaillée :</strong> {{ item.howto | markdownify }}</div>
          {% endif %}
          {% if item.Fonction %}
            <div><strong>Fonctionnalités principales :</strong> {{ item.Fonction | markdownify }}</div>
          {% endif %}

          {% if item.detail_img %}
            <div style="margin-top: 1rem;">
              <img src="{{ item.detail_img | relative_url }}" alt="Détail de la fonction" style="width: 100%; border-radius: 6px;">
            </div>
          {% endif %}

          <!-- NAVIGATION PRÉCÉDENT / SOMMAIRE / SUIVANT -->
          <div class="dio-item-nav">

            <!-- Précédent -->
            <div class="dio-nav-prev">
              {% if prev_index >= 0 %}
                {% assign prev_item = all_items[prev_index] %}
                <a href="#{{ prev_item.id }}" class="feature-nav-link dio-nav-link sommaire-tooltip-trigger"
                data-title="{{ prev_item.title | escape }}{% if prev_item.title2 %} &amp; {{ prev_item.title2 | escape }}{% endif %}"
                data-desc="{{ prev_item.description | strip_html | strip_newlines | escape }}"
                data-icon="{% if prev_item.icon %}{{ prev_item.icon | relative_url }}{% endif %}" style="color: #7289da;">
                  <span>⬅️</span>
                  <span>{{ prev_item.title }}{% if prev_item.title2 %} & {{ prev_item.title2 }}{% endif %}</span>
                </a>
              {% endif %}
            </div>

            <!-- Retour au sommaire -->
            <div class="dio-nav-center">
              <a href="#sommaire" class="dio-nav-link" style="color: #78C000;">
                ⬆️ Retour au sommaire
              </a>
            </div>

            <!-- Suivant -->
            <div class="dio-nav-next">
              {% if next_index < all_items.size %}
                {% assign next_item = all_items[next_index] %}
                <a href="#{{ next_item.id }}" class="feature-nav-link dio-nav-link sommaire-tooltip-trigger"
                data-title="{{ next_item.title | escape }}{% if next_item.title2 %} &amp; {{ next_item.title2 | escape }}{% endif %}"
                data-desc="{{ next_item.description | strip_html | strip_newlines | escape }}"
                data-icon="{% if next_item.icon %}{{ next_item.icon | relative_url }}{% endif %}" style="color: #7289da;">
                  <span>{{ next_item.title }}{% if next_item.title2 %} & {{ next_item.title2 }}{% endif %}</span>
                  <span>➡️</span>
                </a>
              {% endif %}
            </div>

          </div>

        </div>
      </details>
      {% assign global_index = global_index | plus: 1 %}
    {% endfor %}
  {% endfor %}

</div>

</div> <!-- Fin de #main -->

<script>
  // Gestion des ancres et de l'ouverture des accordéons en bas
  function openTargetSection() {
    if (window.location.hash) {
      const target = document.querySelector(window.location.hash);
      if (target && target.tagName === 'DETAILS') {
        document.querySelectorAll('.faq-container details').forEach(detail => {
          if (detail !== target) {
            detail.open = false;
          }
        });

        target.open = true;
        target.scrollIntoView({ behavior: 'smooth' });
      }
    }
  }

  window.addEventListener('DOMContentLoaded', openTargetSection);
  window.addEventListener('hashchange', openTargetSection);

  document.querySelectorAll('.faq-container a[href^="#"]').forEach(link => {
    link.addEventListener('click', () => {
      setTimeout(openTargetSection, 10);
    });
  });
</script>

 <script>
        const TownIcons = {
            types: {
                // Automatic Icons
                lo: 0,
                ld: 3,
                so: 6,
                sd: 7,
                fo: 10,
                fd: 9,
                bu: 14,
                po: 22,
                no: 12,

                // Manual Icons
                fa: 20,
                re: 15,
                di: 2,
                sh: 1,
                lu: 13,
                dp: 11,
                ha: 15,
                si: 18,
                ra: 17,
                ch: 19,
                ti: 23,
                un: 5,
                wd: 16,
                wo: 24,
                bo: 13,
                gr: 21,
                st: 17,
                is: 26,
                he: 4,
                ko: 8,
                O1: 58,
                O2: 59,
                O3: 60,
                O4: 61,
                O5: 62,
                O6: 63,
                OO: 25,

                SL: 26,
                CB: 27,
                SW: 28,
                CE: 29,
                CY: 30,
                DS: 31,
                FS: 32,
                BI: 33,
                TR: 34,
                GF: 35,
                MN: 36,
                MD: 37,
                EY: 38,
                HP: 39,
                HD: 40,
                CT: 41,
                PG: 42,
                RE: 43,
                HO: 44,
                CA: 45,
                ee: 46,
                SK: 47,
                BS: 48,
                MT: 49,
                CL: 50,
                SE: 51,
                ST: 52,
                LD: 53,
                SR: 54,
                BT: 55,
                BE: 56,
                Bo: 57,

                a1: 64,
                a2: 65,
                a3: 66,
                a4: 67,
                a5: 68,
                a6: 69,
                a7: 70,
                a8: 71,
            }
        };

        // Génération du CSS
        const style = document.createElement('style');

        style.id = 'dio-town-icons';

        style.textContent = Object.entries(TownIcons.types)
            .map(([name, value]) =>
                `.townicon_${name} {
            background: url(/img/dio/btn/town-icons.png) ${value * -25}px -26px repeat;
            float: left;
        }`
            )
            .join('\n');

        document.head.appendChild(style);
        




        document.addEventListener("DOMContentLoaded", function () {
          // Création de l'élément info-bulle unique
          const tooltip = document.createElement("div");
          tooltip.id = "dio-sommaire-tooltip";
          tooltip.innerHTML = `
            <div class="tt-title"></div>
            <div class="tt-icon-wrap"><img src="" alt=""></div>
            <p class="tt-desc"></p>
          `;
          document.body.appendChild(tooltip);

          const ttTitle = tooltip.querySelector(".tt-title");
          const ttIconWrap = tooltip.querySelector(".tt-icon-wrap");
          const ttIcon = ttIconWrap.querySelector("img");
          const ttDesc = tooltip.querySelector(".tt-desc");

          function positionTooltip(e) {
            const rect = tooltip.getBoundingClientRect();
            let left = e.clientX - rect.width / 2;
            let top = e.clientY - rect.height - 14;

            // Empêche de dépasser les bords gauche/droit de l'écran
            if (left < 10) left = 10;
            if (left + rect.width > window.innerWidth - 10) {
              left = window.innerWidth - rect.width - 10;
            }

            // Si trop haut par rapport au haut de l'écran, affiche sous le curseur
            if (top < 10) {
              top = e.clientY + 18;
            }

            tooltip.style.left = left + "px";
            tooltip.style.top = top + "px";
          }

          document.querySelectorAll(".sommaire-tooltip-trigger").forEach(link => {
            link.addEventListener("mouseenter", function (e) {
              const title = this.dataset.title;
              const desc = this.dataset.desc;
              const icon = this.dataset.icon;

              ttTitle.textContent = title;
              ttDesc.textContent = desc || "";
              ttDesc.style.display = desc ? "block" : "none";

              if (icon) {
                ttIcon.src = icon;
                ttIconWrap.style.display = "block";
              } else {
                ttIconWrap.style.display = "none";
              }

              tooltip.style.display = "block";
              positionTooltip(e);
            });

            link.addEventListener("mousemove", positionTooltip);

            link.addEventListener("mouseleave", function () {
              tooltip.style.display = "none";
            });
          });
        });
</script>