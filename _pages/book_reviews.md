---
layout: page
permalink: /publications/reviews/
title: Book Reviews
description: <em>Selected reviews of my books and edited volumes.</em>
nav: false
publisher_links:
  kurilla2026echoes: https://www.bloomsbury.com/us/echoes-of-the-american-civil-war-abroad-9781666920307/
---

<p><a href="{{ '/publications/' | relative_url }}">Publications</a> / Book Reviews</p>

<div class="book-reviews">
  {% for book in site.data.book_reviews %}
    <section class="review-book" id="{{ book.anchor }}" aria-labelledby="review-{{ book.books.first }}">
      <div class="review-editions">
        {% for key in book.books %}
          {% bibliography --group_by none --query @book[key={{ key }}] --template review_book %}
        {% endfor %}
      </div>
      {% if book.note %}<p><em>{{ book.note }}</em></p>{% endif %}
      {% for quote in book.quotes %}
        <blockquote>
          <p>{{ quote.text | escape }}</p>
          <footer>
            {% if quote.citation %}
              <a href="{{ quote.url }}">
                {{ quote.citation | markdownify | remove: '<p>' | remove: '</p>' | strip }}
                {% if quote.page %}Quote on p. {{ quote.page }}.{% endif %}
              </a>
            {% else %}
              {{ quote.attribution | escape }}<br>
              <a href="{{ quote.url }}">{{ quote.source | markdownify | remove: '<p>' | remove: '</p>' | strip }}</a>
            {% endif %}
          </footer>
        </blockquote>
      {% endfor %}
      {% if book.reviews.size > 0 %}
        {% if book.quotes.size > 0 %}<h3 class="other-reviews-heading">Other reviews</h3>{% endif %}
        <ul class="review-list">
          {% for review in book.reviews %}
            <li>
              {% assign review_url = review.additional_links.first.url | default: review.url %}
              {% assign citation = review.citation | markdownify | remove: '<p>' | remove: '</p>' | strip %}
              {% if review_url %}
                <a href="{{ review_url }}">{{ citation }}</a>
              {% else %}
                {{ citation }}
              {% endif %}
            </li>
          {% endfor %}
        </ul>
      {% endif %}
    </section>
  {% endfor %}
</div>
