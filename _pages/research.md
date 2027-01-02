---
layout: page
title: Research
permalink: /research/
nav: true
nav_order: 2.5

research_areas:
  - title: U.S.–Russian Relations
    description: >-
      My research examines the long history of relations between Russia and the United States, encompassing diplomacy, political imagination, mutual perceptions, cultural contacts, and intellectual exchanges. A central theme is the role that images of the other country play in domestic political debates and the construction of national identities.
    publications:
      - foglesong2025distant
      - kurilla2018zaklyatye
      - kurilla2016russian
      - kurilla2005zaokeanskie
      - kurilla2022mirrors
      - kurilla2016celebrations
      - kurilla2010teaching
  - title: The American Civil War in Global History
    description: >-
      My work on the American Civil War explores its international dimensions, with particular attention to Russia. I examine how debates over slavery, emancipation, federalism, democracy, and national unity crossed national borders and intersected with political and intellectual developments elsewhere, as well as how the war has been remembered and interpreted in different historical contexts.
    publications:
      - kurilla2026echoes
      - kurilla2026distantwar
      - kurilla2016abolition
      - kurilla2016rabstvo
  - title: American Foreign Policy and National Identity
    description: >-
      This research explores the relationship between American foreign policy and national self-understanding. It considers how encounters with other societies, debates about the international order, and competing visions of America's place in the world have shaped both foreign policy and domestic political discourse from the nineteenth century to the present.
    publications:
      - kurilla2026americans
      - kurilla1997voyti
      - kurilla2021debates
      - kurilla2019trump
      - kurilla2002spory
  - title: Historical Memory and the Politics of History
    description: >-
      My research on historical memory examines how interpretations of the past become resources for political mobilization, social movements, and the construction of collective identities. I am particularly interested in the political uses of history in contemporary Russia, conflicts over historical narratives, and the changing role of professional historians in public life.
    publications:
      - kurilla2025battle
      - kurilla2017istoriya
      - kurilla2025political
      - kurilla2023immortal
      - kurilla2021presentism
      - kurilla2020reusing

research_projects:
  - title: Russia and the American Civil War
    status: Book project
    description: >-
      This project examines the American Civil War from a Russian perspective, exploring diplomatic relations, intellectual exchanges, debates over slavery and emancipation, individual experiences, and the subsequent memory of the conflict. It situates the Russian encounter with the American Civil War within the broader history of nineteenth-century global transformations.
  - title: "Defining Russia: The Past, the Outside World, and National Identity from Perestroika to the Present"
    status: Book project
    description: >-
      This project explores the relationship between evolving interpretations of the past, changing perceptions of the outside world, and the construction of Russian national identity from the late Soviet period to the present. It examines how historical narratives and foreign-policy debates have interacted in successive attempts to define Russia's place in the world.
  - title: Routledge Handbook of Contemporary Russian History
    status: Co-editor of a forthcoming volume
    description: >-
      An international collaborative project bringing together scholars to examine the political, social, economic, and cultural transformations of post-Soviet Russia. The volume explores the development of contemporary Russia across multiple fields, with particular attention to the historical trajectories leading to the watershed of 2022.

# Research-specific links and wording for existing records, without changing their Publications display.
research_metadata:
  kurilla2016russian:
    publisher: Lexington Books
  kurilla2005zaokeanskie:
    publisher: Volgograd State University Press
  kurilla2022mirrors:
    url: https://www.arei-journal.pl/articles/display/32
  kurilla2026distantwar:
    url: https://www.bloomsbury.com/us/echoes-of-the-american-civil-war-abroad-9781666920307/
  kurilla2016abolition:
    include_editors: true
  kurilla1997voyti:
    translation: "“Enter the Circle of the Great Powers…”: Daniel Webster and U.S. Foreign Policy in the Mid-Nineteenth Century"
    publisher: Volgograd State University Press
  kurilla2021debates:
    url: https://doi.org/10.15688/jvolsu4.2021.5.18
  kurilla2019trump:
    url: https://doi.org/10.5040/9781978735651.ch-006
  kurilla2017istoriya:
    translation: History, or the Past in the Present
    publisher: European University at St. Petersburg Press
    url: https://eupress.ru/uploads/files/NP-172_card.pdf
  kurilla2025political:
    url: https://doi.org/10.4324/9781003505822-13
  kurilla2023immortal:
    url: https://doi.org/10.1080/09668136.2023.2197179
  kurilla2021presentism:
    url: https://iupress.org/9780253057594/the-future-of-the-soviet-past/
  kurilla2020reusing:
    url: https://doi.org/10.1080/13518046.2020.1845079
---

<div class="research-page">
  <p>My research explores the relationship between international relations, national identity, and historical consciousness. I am particularly interested in how societies construct images of other nations, how these images shape their understanding of themselves and their place in the world, and how interpretations of the past become part of contemporary political conflicts. My work brings together diplomatic and international history, transnational history, and the study of historical memory, with a particular emphasis on Russia and the United States.</p>

  <section aria-labelledby="research-areas">
    <h2 id="research-areas">Research Areas</h2>
    {% for area in page.research_areas %}
      <section class="research-topic" aria-labelledby="{{ area.title | slugify }}">
        <h3 id="{{ area.title | slugify }}">{{ area.title }}</h3>
        <p>{{ area.description }}</p>
        <h4>Selected Publications</h4>
        {% comment %}Register citations in the approved order, then render and clear this area's list.{% endcomment %}
        {% capture citations %}{% for publication_key in area.publications %}{% cite publication_key %}{% endfor %}{% endcapture %}
        {% bibliography --cited_in_order --clear --bibliography_list_tag ul --template research_publication %}
      </section>
    {% endfor %}
  </section>

  <section class="research-projects" aria-labelledby="current-research-projects">
    <h2 id="current-research-projects">Current Research Projects</h2>
    {% for project in page.research_projects %}
      <section class="research-project" aria-labelledby="{{ project.title | slugify }}">
        <h3 id="{{ project.title | slugify }}">{{ project.title }}</h3>
        <p class="research-project-status"><em>{{ project.status }}</em></p>
        <p>{{ project.description }}</p>
      </section>
    {% endfor %}
  </section>

  <p class="research-publications-link"><a href="{{ '/publications/' | relative_url }}">View publications</a></p>
</div>
