---
layout: default
title: Расписание
---

{% assign upcoming_events = site.posts
                          | where_exp: "event", "event.date >= site.time"
                          | sort: "date" %}

# Расписание

{% if upcoming_events.size == 0 %}
  <img src="/assets/images/ded-moroz.svg" alt="Дед Мороз" width="100" style="float: left; margin: 0 1em 1em 0;">
  <p>Ушли на новогодние каникулы. Вернёмся в середине января.</p>
  <p>Не переживайте, следите за нашим расписанием в нашем <a href="tg://resolve?domain=devpraktika_channel">Telegram-канале</a> или на <a href="https://networkly.app/community/devpraktika">networkly</a>.</p>
{% else %}
  {% include events.html events=upcoming_events %}
{% endif %}
