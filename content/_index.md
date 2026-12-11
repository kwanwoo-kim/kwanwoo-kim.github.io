---
# Leave the homepage title empty to use the site title
title: ''
summary: ''
date: 2022-10-24
type: landing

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

  - block: markdown
    id: research
    content:
      title: '🔬 Research Overview'
      subtitle: ''
      # Write your research overview here (Markdown). The "Research" menu link points to this section.
      text: ''
    design:
      columns: '1'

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

  - block: collection
    id: projects
    content:
      title: '🛠️ Projects'
      text: ''
      count: 0
      filters:
        folders:
          - projects
    design:
      view: date-title-summary
---
