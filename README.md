# Muthukrishnan Anand - personal website

Source of my portfolio: **https://mk-learning-python07.github.io/muthukrishnan.github.com/**

Chemical engineer turned carbon-capture researcher: five years of upstream oil & gas process
engineering at ExxonMobil, now an M.Sc. at the University of Alberta working on pressure vacuum
swing adsorption (PVSA) with CALF-20 structured contactors.

## What's on the site

- **About Me, Professional Journey, Research** - background, roles and current work.
- **Apps & Tools** - small tools that run in the browser, nothing to install:
  - [Dynamic Column Breakthrough Simulator](https://mk-learning-python07.github.io/dynamic-column-breakthrough/) -
    two-component, non-isothermal adsorption breakthrough simulator
    ([source](https://github.com/Mk-learning-python07/dynamic-column-breakthrough))
  - Isotherm & IAST Explorer - isotherm models and competitive adsorption
  - Vector Acceleration - an interactive summary of a paper on reaching cyclic steady state faster
  - NSGA-II Optimization Reference - notes on multi-objective optimization with pymoo
- **Contact** - email and LinkedIn.

## How it's built

Jekyll on GitHub Pages, with a hand-built theme (light/dark mode, cards, timelines), Font Awesome
icons loaded with integrity hashes (`add-sri.sh`), and Claude as a design and coding assistant.

Google Analytics counts visits to improve the site. It is not loaded when your browser sends Do Not
Track or Global Privacy Control; details are in the
[privacy policy](https://mk-learning-python07.github.io/muthukrishnan.github.com/privacy-policy/).

To preview locally: `bundle install && bundle exec jekyll serve` (the `github-pages` gem matches
GitHub's own build).

## Feedback

Spotted a broken link or have a suggestion? Open an issue here or use the
[Contact page](https://mk-learning-python07.github.io/muthukrishnan.github.com/contact/).

## Licence

- **Code** (layouts, styles, scripts, the tools under `apps/`): MIT, see [LICENSE](LICENSE).
- **Content and logos**: the text, photographs and personal documents are mine, all rights reserved.
  Company and university logos in `Files/` are trademarks of their owners and are shown only to
  identify where I worked or studied.
