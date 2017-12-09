Find the [right template file](https://gitlab.science.ru.nl/thalia/concrexit/blob/master/website/members/templates/members/profile.html) and this under the website:

```
{% if member.profile.website %}
   <li><span>{% trans "Shoe size" %}: </span> {{ member.profile.shoe_size }}</li>
{% endif %}
```

