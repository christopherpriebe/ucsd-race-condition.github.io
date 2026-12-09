---
layout: page
title: Workouts
permalink: /workouts/
---

Speedwork the club has run. Paces are [VDOT](https://vdot.blanco.io) paces:
E (easy), M (marathon), T (threshold), I (interval) and R (repetition).

## Speedwork

{% for wkt in site.data.workouts.speedwork %}

```
{{wkt.workout}}
```

{% endfor %}
