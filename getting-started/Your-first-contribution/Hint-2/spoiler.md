Find the [`Profile` model](https://gitlab.science.ru.nl/thalia/concrexit/blob/master/website/members/models.py) (it lives in `concrexit/website/members/models.py`) and add an `IntegerField`. It should closely resemble this piece of code:

```
    .......etc

class Profile(models.Model):
    """This class holds extra information about a member"""

    .......etc

    # ---- Personal information ------

    programme = models.CharField(
        max_length=20,
        choices=PROGRAMME_CHOICES,
        verbose_name=_('Study programme'),
        blank=True,
        null=True,
    )

    new_field = models.IntegerField()
    
    .......etc
```