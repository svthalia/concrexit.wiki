## [Click here to go back to the issue](https://gitlab.science.ru.nl/thalia/concrexit/wikis/getting-started/Your-first-contribution#your-first-issue)

1. [Hint 1](./Hint-1)
2. **Hint 2** (you're here)
3. [Hint 3](./Hint-3)
4. [Hint 4](./Hint-4)
5. [Hint 5](./Hint-5)
6. [Hint 6](./Hint-6)
7. [Hint 7](./Hint-7)

# Hint 2: Adding a model field

Let's take a look at the analysis again:
- It's about users.
- We need to add a field to the profile.
- It's a field for the shoe size.
- The field should only accept values from 39 until 47.
- It can be empty.
- It should be editable on the admin member edit page.
- It should be visible on the public user profiles.

This hint is about the second bullet: *We need to add a field to the profile*.

It's important that you know that the profile is a *model*. Don't know what those are? Take a look at [the Django documentation](https://docs.djangoproject.com/en/dev/topics/db/models/) (don't forget to select the right Django version in the bottom right corner) to find out more.

Now that you know what a model is, you should also know what a field is. Note that there are multiple [types of fields](https://docs.djangoproject.com/en/dev/topics/db/models/#field-types). Select the right one and add it to the right model.

You can find a spoiler [here](./Hint-2/spoiler).