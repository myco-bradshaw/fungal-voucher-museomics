---
title: Lessons
icon: fas fa-flask
order: 2
---

Work through these in order. Each lesson uses the files made in the one before it.

| | Lesson | What you'll do | Time |
|---|---|---|---|
{% assign lessons = site.posts | reverse %}{% for l in lessons %}| {{ l.lesson }} | [{{ l.title }}]({{ l.url | relative_url }}) | {{ l.summary }} | {{ l.time }} |
{% endfor %}

Times are for the hands-on part. Assemblies (lesson 3) are best left running over a break or overnight.
