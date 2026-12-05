{% assign date = "rmo_" | append: site.data.lnk.moyr | remove: "20" | remove: "--" | append: "_date" -%}
{% assign key = "molink_" | append: site.data.lnk.moyr | remove: "20" | remove: "--" %}
{%- if site.data.lnk[date] -%}

- Scheduled on [{{ site.data.lnk[date] }}]({{ site.data.lnk[key] }}).
{%- endif -%}
{%- assign keyh = site.data.lnk.moyr | remove: "-" -%}
{%- assign found = false -%}
{%- for item in site.data.past -%}
  {%- assign item_key = item.yr | remove: "-" -%}
  {%- if item_key == keyh and item.rmo.qn.size > 0 -%}
    {%- assign found = true %}
- The paper (
    {%- assign count = 0 -%}
    {%- for q in item.rmo.qn -%}
      {%- if q.qq and q.src -%}
        {%- if count > 0 %}, {% endif -%}
        [{{ q.src }}]({{ q.qq }})
        {%- assign count = count | plus: 1 -%}
      {%- endif -%}
    {%- endfor -%}
  ) consists of 6 questions.

  {%- endif -%}
{%- endfor -%}
{%- unless found %}
- The paper consists of 6 questions.
{%- endunless %}
- It requires writing detailed proofs.
- Relevant information and latest updates may be found at the following websites.
  - [IOQM](https://ioqm.mtai.org.in/)
  - [HBCSE]({{ site.data.lnk[key] }})
  {%- assign resultkey = "rmolink_" | append: site.data.lnk.moyr | remove: "20" | remove: "--" -%}
  {%- if site.data.lnk[resultkey] %}
- The result of RMO {{ site.data.lnk.moyr | split: "--" | first }} may be found at [this link]({{ site.data.lnk[resultkey] }}).
  {% endif %}
