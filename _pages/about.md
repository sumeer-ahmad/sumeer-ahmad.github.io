---
layout: about
title: about
permalink: /
subtitle: PhD student, <a href='https://www.cs.ubc.ca/'>Computer Science</a>, <a href='https://www.ubc.ca/'>University of British Columbia</a>

profile:
  align: right
  image: sumeer_ahmad_cutout.png
  image_circular: true # crops the image to make it circular
  more_info: >
    <p>Department of Computer Science</p>
    <p>University of British Columbia</p>
    <p>Vancouver, BC, Canada</p>

selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # news section turned off

latest_posts:
  enabled: false
---

<style>
  /* Smaller round profile photo; photo and address aligned to one side, not centered */
  .profile img { max-width: 190px; display: block; margin: 0 0 0 auto; box-shadow: none !important; }
  .profile .more-info { text-align: right; font-size: 0.78rem; margin-bottom: 1rem; }
  @media (min-width: 576px) { .profile { width: 28%; } }
  @media (max-width: 575.98px) {
    .profile img { margin: 0; }
    .profile .more-info { text-align: left; }
  }
  /* Pull the bio up toward the navbar (home page only) */
  /* .mt-5 is an !important rule inside a CSS cascade layer, which beats unlayered !important, so offset .post instead */
  .post { margin-top: -1.75rem; }
  .post-header { margin: 0; }
  .post .desc { margin-bottom: 0.75rem; }
  /* Support section */
  .support-section { margin-bottom: 2rem; }
  .support-intro { color: var(--global-text-color-light); }
  .support-logos { display: flex; flex-wrap: wrap; gap: 1rem; }
  .support-card {
    display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 0.4rem;
    width: 220px; min-height: 110px; padding: 1rem 1.25rem; border: 1px solid var(--global-divider-color);
    border-radius: 0.6rem; background: var(--global-card-bg-color); color: #0c1c2c;
    transition: box-shadow 0.15s ease, transform 0.15s ease;
  }
  .support-card:hover { text-decoration: none; transform: translateY(-2px); box-shadow: 0 6px 18px rgba(0, 0, 0, 0.12); }
  html[data-theme="dark"] .support-card { color: #ffffff; }
  .support-logo svg { width: 170px; height: auto; display: block; }
  .support-note { font-size: 0.75rem; color: var(--global-text-color-light); text-align: center; }
</style>

I am a PhD student in Computer Science at UBC, advised by [Nguyen Phong Hoang](https://homepage.np-tokumei.net/). I study Internet censorship and privacy through network measurements.

Before UBC, I did my masters at Stony Brook University with [Michalis Polychronakis](https://www3.cs.stonybrook.edu/~mikepo/), where we measured practical privacy of domain name encryption protocols.
