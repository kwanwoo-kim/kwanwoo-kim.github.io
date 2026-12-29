---
# Leave the homepage title empty to use the site title
title: ''
summary: ''
date: 2022-10-24
type: landing
# Browser-tab and search-result title for the homepage
seo:
  title: 'Kwanwoo Kim | Ph.D. Student, Carnegie Mellon University'

sections:
  - block: resume-biography-3
    content:
      # Profile to show: data/authors/me.yaml
      username: me
      text: ''
      # To add a "Download CV" button, put your CV at static/uploads/resume.pdf
      # and uncomment the three lines below.
      # button:
      #   text: Download CV
      #   url: uploads/resume.pdf
      headings:
        about: 'About Me'
        education: ''
        interests: 'Research Interests'
    design:
      background:
        gradient_mesh:
          enable: true
      name:
        size: md # Options: xs, sm, md, lg (default), xl
      avatar:
        size: medium # Options: small (150px), medium (200px, default), large (320px), xl (400px), xxl (500px)
        shape: circle # Options: circle (default), square, rounded

  # Featured projects grid: shows projects marked `featured: true` in their index.md.
  - block: collection
    id: projects
    content:
      title: '🛠️ Featured Projects'
      text: ''
      count: 6
      filters:
        folders:
          - projects
        featured_only: true
      archive:
        enable: true
        text: 'See all projects →'
        link: projects/
    design:
      view: article-grid
      columns: '3'

  - block: collection
    id: papers
    content:
      title: '📚 Publications'
      text: ''
      filters:
        folders:
          - publications
        exclude_featured: false
    design:
      view: citation

  # Add a conference or press item by adding a line in the same format.
  - block: markdown
    id: conferences-press
    content:
      title: '🎤 Conferences & Press'
      text: |-
        ### Conferences

        Kwanwoo Kim, Yeonsu Jung, Hojune Lee, Ho-Young Kim (2026). Collectobots: Emergent behavior from collectives of collectives. *FTN 2026*, poster.

        ### Press

        *Phys.org* (2025). [‘Link-bots’ can move, explore, cooperate without sensing or computation](https://phys.org/news/2025-06-link-bots-explore-cooperate.html).

        *로봇신문 (Robot Newspaper)* (2025). [복잡한 제어 없이도 개미처럼 유기적으로 움직이는 입자 군집 개발](https://www.irobotnews.com/news/articleView.html?idxno=38547) (in Korean).
    design:
      columns: '1'

  - block: contact-info
    id: contact
    content:
      title: '📍 Contact'
      visit_title: Office
      connect_title: Get in Touch
      address:
        lines:
          - Scaife Hall, 4805 Frew Street
          - Carnegie Mellon University
          - Pittsburgh, PA 15213
      email: kwanwook@andrew.cmu.edu
      map_url: https://www.google.com/maps/search/?api=1&query=Scaife+Hall,+Carnegie+Mellon+University,+Pittsburgh,+PA
      map_embed: >-
        <iframe src="https://maps.google.com/maps?q=Scaife%20Hall%2C%20Carnegie%20Mellon%20University%2C%20Pittsburgh%2C%20PA&z=16&output=embed"
        width="100%" height="420" style="border:0; display:block" loading="lazy"
        referrerpolicy="no-referrer-when-downgrade" allowfullscreen
        title="Map of Scaife Hall, Carnegie Mellon University"></iframe>
---
