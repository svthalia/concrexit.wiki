# Introduction

Welcome! This guide is your first step into the world that we call 'concrexit'.
'Concrexit?', yup. It's the name we gave the system that _is_ Thalia's website.
In July of 2015 we moved from the archaic Thalia-system to a [Concrete5](https://concrete5.org)-based website where a lot of work had been put into. However, roughly one year later we were discussing our reluctance to maintaining the system that we had build. We had developed an aversion against Concrete5, it's community and the horrible documentation (never mention Andrew Embler). The CMS was never meant to do the job we wanted it to do.
Thus we initiated `Project Concrexit` ([Brexit](https://wikipedia.org/wiki/Brexit) was in the news at that time) to make things 'makkelijk en leuk' (easy and fun) again. The name eventually sticked.

Now let's go back to the present. What's 'concrexit' exactly?
We based our system on the [Django framework](https://www.djangoproject.com/), which means that everything is written in Python. This choice was made because it's easy to learn and maintain.

## Important apps

Django has some kind of modules that they call 'apps'. Concrexit has multiple apps that you can find inside the [`website` directory in the repo](https://gitlab.science.ru.nl/thalia/concrexit/tree/master/website). At the time of writing we have 15 of them, but this may change based on the needs of the association.

There are three apps that form the foundation:
- `thaliawebsite`
  This is the entry point of the system, it holds everything together.
- `members`
  Basically everything related to the association member administration.
- `activemembers`
  Holds the code to manage boards, committees and their permissions.

## Issues

To manage our work we're using GitLab's built-in issues system and some templates. This list contains the bugs, new features and changes that we are planning on doing some time. We can use tags to differentiate types of issues, some may have a higher priority than others for example. You can find our current issue list [here](https://gitlab.science.ru.nl/thalia/concrexit/issues).

Working on your own issue basically goes like this:
1. Assign the issue to yourself.
2. Create a branch with the issue name/number.
3. Make changes in the code.
4. Create a [Merge Request (MR)](https://gitlab.science.ru.nl/thalia/concrexit/merge_requests).
5. Solve potential discussions.
6. Someone else will merge your changes once they've been checked.

## Releases

Once in a while (at the time of writing: each month) we deploy a new version of Concrexit. This is basically the task of the committee chair. The chair collects all issues he or she wants to include in the release, writes release notes and makes an announcement. And done!

# Your first issue

Coming soon...