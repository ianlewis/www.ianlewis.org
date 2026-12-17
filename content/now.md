---
layout: page
title: "What I'm Doing Now"
permalink: /now
---

This page is meant to be a simple view into what is going on in my life right
now. Here are some things that I'm doing:

{% if site.data.now.work %}

## Working

I currently work at [{{ site.data.now.work.company.name }}]({{
site.data.now.work.company.url }}) as a {{ site.data.now.work.role.title }}.

{{ site.data.now.work.role.description }}

{% endif %}

## Feeling

- I'm mourning our dog Jin who [passed away
  recently](https://bsky.app/profile/ianlewis.org/post/3mwapepv6wk2b).
- Like many others, I feel a deep sense of uncertainty about the future.
- I'm getting older so I feel a sense of urgency to make the most of my time and
  to focus on what is important to me.

{% if site.data.now.books and site.data.now.books.size > 0 %}

## Reading

<!-- prettier-ignore-start -->

- I'm currently reading [{{ site.data.now.books[0].title }}]({{ site.data.now.books[0].url }})

{%- if site.data.now.books[0].authors.size > 0 -%}
    {{ " by " }}
    {%- if site.data.now.books[0].authors[0].url -%}
        [{{ site.data.now.books[0].authors[0].name }}]({{ site.data.now.books[0].authors[0].url }})
    {%- else -%}
        {{ site.data.now.books[0].authors[0].name }}
    {%- endif -%}
    {% for author in site.data.now.books[0].authors offset:1 %}
        {%- if forloop.last and site.data.now.books[0].authors.size > 2 -%}
            {{ ", and " }}
        {%- elsif forloop.last -%}
            {{ " and " }}
        {%- else -%}
            {{ ", " }}
        {%- endif -%}
        {%- if author.url -%}
            [{{ author.name }}]({{ author.url }})
        {%- else -%}
            {{ author.name }}
        {%- endif -%}
    {% endfor %}
{%- endif %}.

{% if site.data.now.books.size > 1 %}

- I'm also reading [{{ site.data.now.books[1].title }}]({{ site.data.now.books[1].url }})

{%- if site.data.now.books[1].authors.size > 0 -%}
    {{ " by " }}
    {%- if site.data.now.books[1].authors[0].url -%}
        [{{ site.data.now.books[1].authors[0].name }}]({{ site.data.now.books[1].authors[0].url }})
    {%- else -%}
        {{ site.data.now.books[1].authors[0].name }}
    {%- endif -%}
    {% for author in site.data.now.books[1].authors offset:1 %}
        {%- if forloop.last and site.data.now.books[1].authors.size > 2 -%}
            {{ ", and " }}
        {%- elsif forloop.last -%}
            {{ " and " }}
        {%- else -%}
            {{ ", " }}
        {%- endif -%}
        {%- if author.url -%}
            [{{ author.name }}]({{ author.url }})
        {%- else -%}
            {{ author.name }}
        {%- endif -%}
    {% endfor %}
{%- endif %}.

{% endif %}

{% endif %}

<!-- prettier-ignore-end -->

## Coding

- I'm working a lot on my home lab. I hope to write more about it soon!
- I'm experimenting with [self-contained project
  repositories](https://www.ianlewis.org/en/self-contained-project-repositories)
  and [templates](https://github.com/ianlewis/repo-template).
- I'm spending way too much time on my
  [dotfiles](https://github.com/ianlewis/dotfiles).

{% if site.data.now.games and site.data.now.games.size > 0 %}

## Playing

- I'm currently playing a lot of {% if site.data.now.games[0].url %}[{{ site.data.now.games[0].name }}]({{ site.data.now.games[0].url }}){% else %}{{ site.data.now.games[0].name }}{% endif %}.

{% endif %}

{% if site.data.now.shows and site.data.now.shows.size > 0 %}

## Watching

- I'm watching {% if site.data.now.shows[0].season %}season {{ site.data.now.shows[0].season }} of {% endif %}{% if site.data.now.shows[0].url %}[{{ site.data.now.shows[0].name }}]({{ site.data.now.shows[0].url }}){% else %}{{ site.data.now.shows[0].name }}{% endif %}.

{% endif %}

> Inspired by [@NowNowNow](https://nownownow.com/about) and [Derek
> Sivers](https://sive.rs/).
