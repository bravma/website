# Dr. Marc Bravin — Personal Website

Static personal website for Dr. Marc Bravin, CTO & Co-Founder at Gopf AG, AI Researcher and Lecturer at HSLU.

## Structure

```
index.html      # About / landing page
work.html       # Work experience
research.html   # Research & talks
projects.html   # Projects
press.html      # Press & awards
contact.html    # Contact
robots.txt      # Allows all crawlers, points to the sitemap
sitemap.xml     # The six pages — add new pages here and bump lastmod
llms.txt        # Plain-text summary of the site for LLMs — keep in sync with the pages
assets/
  style.css     # Shared stylesheet
  foto_marc_bravin.jpeg
```

## Discoverability

Every page has a `<link rel="canonical">`. `index.html` carries a JSON-LD `Person` block and
`research.html` a list of `ScholarlyArticle` entries; update them when roles, profiles
(`sameAs`) or publications change.

## Development

No build step — open any `.html` file directly in a browser or serve with any static file server:

```bash
npx serve .
# or
python3 -m http.server
```
