---
layout: page
title: Papers
description: Publications, preprints, and theses
image: /assets/images/manuscript.jpeg
---


<div class='papers'>
  <p style="text-align: center">
    <em>"Curiouser and curiouser!" Cried Alice.</em>
  </p>

  {% assign shown = site.papers 
  | sort: "date" 
  | where_exp: "item", "item.show == true" 
  | reverse 
  | uniq %}
  {% assign preprints = shown | where_exp: "item", "item.publication == 'preprint'" %}
  {% assign pubs = shown | where_exp: "item", "item.publication != 'preprint'" %}


<div class='papers-intro'>
<p>Selected papers. For a full list see my <a href="{% link assets/files/cv.pdf %}">CV</a>.</p>

<p>Like many, I'm grappling with how AI is affecting mathematical research, and I'm torn about how it should transform paper writing. Some public thoughts are <a href="https://www.stepstophaeacia.com/p/knowledge-without-labor">here</a> and <a href="https://www.stepstophaeacia.com/p/mapping-the-proof-landscape">here</a>.</p>
</div>

<h2> Preprints </h2>

<table class='papers-table'>
  {% for pub in preprints %}
  <tr>
  <td class='preprintinfo'>
   <div class="pubtitle"><a href='{{ pub.link }}'>{{ pub.title }}</a></div> 
    <div class='pubinfo'>
      {% assign author_list = pub.authors | split: ", " %}
      {% for author in author_list %} 
        {% assign name_parts = author | split: " " %}
        {% assign last_name = name_parts[-1] %}
        {% assign initials = "" %}
        {% for name_part in name_parts %}
          {% unless forloop.last %}
            {% assign initial = name_part | slice: 0 %}
            {% assign initials = initials | append: initial | append: "." %}
          {% endunless %}
        {% endfor %}
        {{ initials }} {{ last_name }}{% if forloop.last %}.{% else %}, {% endif %}
      {% endfor %} 
    </div>
  </td> 
  </tr>
  {% endfor %}
  </table> 


<h2> Publications </h2> 

  <table class='papers-table'>
  {% for pub in pubs %}
  <tr>
  <td>
   <div class="pubtitle"><a href='{{ pub.link }}'>{{ pub.title }}</a></div> 
    <div class='pubinfo'>
      {% assign author_list = pub.authors | split: ", " %}
      {% for author in author_list %} 
        {% assign name_parts = author | split: " " %}
        {% assign last_name = name_parts[-1] %}
        {% assign initials = "" %}
        {% for name_part in name_parts %}
          {% unless forloop.last %}
            {% assign initial = name_part | slice: 0 %}
            {% assign initials = initials | append: initial | append: "." %}
          {% endunless %}
        {% endfor %}
        {{ initials }} {{ last_name }}{% if forloop.last %}.{% else %}, {% endif %}
      {% endfor %}
      {% if pub.shortpub != nil %}
      <em>{{ pub.shortpub }}, </em> 
    {% elsif pub.publication != nil %}
      <em>{{ pub.publication }}, </em> 
    {% endif %}
    {{ pub.year }} 
    {% if pub.highlight != nil %} <span id='highlight'>({{ pub.highlight }})</span> {% endif %}
    </div>
  </td> 
  </tr>
  {% endfor %}
  </table> 

  <h2>Theses </h2>

 
<table class='papers-table'>
  <tr>
  <td>
   <div class="pubtitle"><a href='/assets/files/ox_thesis.pdf'>
    The Graph-Simplex Correspondence and its Algorithmic Foundations</a>
   </div> 
    <div class='pubinfo'>
    M.Sc. Thesis, Oxford University
    </div>
  </td> 
  </tr>
  </table> 

