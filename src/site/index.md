---
title: hello everyone
description: This is the website homepage
layout: default
---

In this website I'm showing you pokemon that I made that I want to show you the region is called rora.

<ul>
{%- for pokemon in collections.pokemon %}
    <li>
        <a href="{{ pokemon.url }}">
            {{ pokemon.data.title }}
        </a>
    </li>
{%- endfor %}
</ul>
