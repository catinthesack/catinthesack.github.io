---
title: Cat in the Sack
---

## "Cat in the sack"

An idiom for buying something without inspecting it first, or discovering a hidden problem after the fact. It originates from medieval market scams where sellers swapped valuable piglets for worthless cats in tied-up bags.

| Language | Idiom |
|---|---|
| German | Die Katze im Sack kaufen |
| Dutch | Een kat in de zak kopen |
| English | To buy a pig in a poke |

In Italian, the cat in the sack takes a different turn: *"Non dire gatto se non ce l'hai nel sacco"* -- don't say cat if you don't have it in the sack. Closer to "don't count your chickens before they hatch", it warns against boasting about or relying on something that isn't yet in hand.

---

## Posts

<ul class="post-list">
{% for post in site.posts %}
  <li>
    <span class="date">{{ post.date | date: "%Y-%m-%d" }}</span> --
    <a href="{{ post.url | prepend: site.baseurl }}">{{ post.title }}</a>
  </li>
{% endfor %}
</ul>
