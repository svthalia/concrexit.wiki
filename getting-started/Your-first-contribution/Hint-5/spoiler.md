We're still editing the [`Profile` model](https://gitlab.science.ru.nl/thalia/concrexit/blob/master/website/members/models.py). Go to your `shoe_size` field and add the following options:
- `null=True`
- `blank=True`

Now if you clicked on the link to the documentation you should've seen that these were the first two in the list ;)

```
.......

class Profile(models.Model):
    """This class holds extra information about a member"""

.......

    # ---- Personal information ------

    programme = models.CharField(
        max_length=20,
        choices=PROGRAMME_CHOICES,
        verbose_name=_('Study programme'),
        blank=True,
        null=True,
    )

    shoe_size = models.IntegerField(
        verbose_name=_('Shoe size'),
        validators=[MinValueValidator(39), MaxValueValidator(47)],
        blank=True,
        null=True,
    )
    
.......
```

Now that the field is done we should generate and execute a new migration:
1. Open a terminal.
2. Execute `cd website/members`.
3. Use `../manage.py makemigrations`.
4. This creates a new migration in the `migrations` folder.
5. Update your local database by running `../manage.py migrate`.


