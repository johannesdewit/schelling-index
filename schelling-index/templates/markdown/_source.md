{% load fullurl %}Source:
André van Delft and Johannes de Wit, '{% if type == 'work' %}{{ work.title }}', in _schelling index_ (n.d.) \<<{% fullurl 'work-detail' work.slug %}>\>,
{% elif type == 'lemma' %}{{ lemma }}', in _schelling index_ (n.d.), \<<{% fullurl 'lemma-detail' lemma.slug %}>\>{% endif %} [accessed {% now "j F Y" %}].