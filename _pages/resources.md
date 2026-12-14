---
layout: page
title: other
permalink: /other/
nav: true
nav_order: 5
display_categories: [resources, fun]
horizontal: false
---

<h2 class="category">talks</h2>
<p>Slides from some of my recent talks.</p>
<table style="width: 100%;">
        <tr>
            <th>Date</th>
            <th>Title</th>
            <th>Audience</th>
        </tr>
        <tr>
            <td>Dec 14, 2026</td>
            <td><a href="{{ '/talks/hs-robotics-2026.html' | relative_url }}" target="_self">Teaching Robots to Walk<br>&hellip;and building robots that help people walk</a></td>
            <td>‘Iolani School Class</td>
        </tr>
    </table>

<h2 class="category" style="margin-top: 3rem;">other resources</h2>

<div class="justify-content-center">
    A growing collection of various non-research stuff.
<div class="justify-content-center">


<!-- pages/projects.md -->

<div class="projects">
{%- if site.enable_project_categories and page.display_categories %}
  <!-- Display categorized projects -->
  {%- for category in page.display_categories %}
  <h2 class="category">{{ category }}</h2>
  {%- assign categorized_projects = site.projects | where: "category", category -%}
  {%- assign sorted_projects = categorized_projects | sort: "date" | reverse %}
  <!-- Generate cards for each project -->
  {% if page.horizontal -%}
  
  <div class="container">
  {%- for project in sorted_projects -%}
    <article class="project">
      {% if project.img %}"
           <a class="project-thumbnail" style="background-image: src="{{ project.img | relative_url }} href="{{project.url | prepend: site.baseurl}}"></a>
      {% else %}
      {% endif %}
      <div class="project-content">
        <h2 class="project-title"><a href="{{project.url | prepend: site.baseurl}}">{{project.title}}</a></h2>
        <p>{{ project.description | strip_html | truncatewords: 15 }}</p>
        <!-- <span class="project-date">{{project.date | date: '%Y, %b %d'}}&nbsp;&nbsp;&nbsp;—&nbsp;</span> -->
        <!-- <span class="project-words">{% capture words %}{{ project.content | number_of_words }}{% endcapture %}{% unless words contains "-" %}{{ words | plus: 250 | divided_by: 250 | append: " minute read" }}{% endunless %}</span> -->
      </div>
    </article>
  {%- endfor %}
  </div>

  {%- else -%}
  <div class="grid">
    {%- for project in sorted_projects -%}
      {% include projects.html %}
    {%- endfor %}
  </div>
  {%- endif -%}
  {% endfor %}

{%- else -%}
<!-- Display projects without categories -->
  {%- assign sorted_projects = site.projects | sort: "importance" -%}
  <!-- Generate cards for each project -->
  {% if page.horizontal -%}
  <div class="container">
    <div class="row row-cols-1">
    {%- for project in sorted_projects -%}
      {% include projects_horizontal.html %}
    {%- endfor %}
    </div>
  </div>
  {%- else -%}
  <div class="grid">
    {%- for project in sorted_projects -%}
      {% include projects.html %}
    {%- endfor %}
  </div>
  {%- endif -%}
{%- endif -%}
</div>
