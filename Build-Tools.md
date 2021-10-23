We built our site utilizing many tools. The following is an outline of what technologies we are currently using, why, and any others that we're looking into in order to update the site.

# Jekyll

Jekyll is the static site generator that we're using to build our site. It allows for easy hosting via GitHub Pages and it's written in Ruby—what more could you ask for!?

Here are some links that will help you get started with Jekyll:

- [Jekyll Homepage](https://jekyllrb.com/): Jekyll is written in [Ruby](https://jekyllrb.com/docs/ruby-101/). It takes Markdown, Liquid, HTML, & CSS and transforms it into static web pages ready for deployment.
- [Documentation](https://jekyllrb.com/docs/): Quickstart on how to spin up a basic Jekyll site.
- [Jekyll Talk](https://talk.jekyllrb.com/): If you can’t find what you’re looking for in the docs, this is the next best place to look. Utilize their search functionality located in their navbar.
- [Installation Guide](https://jekyllrb.com/docs/installation/): Make sure you check all requirements before beginning installation.
- [Step by Step Tutorial](https://jekyllrb.com/docs/step-by-step/01-setup/): This is a good, comprehensive guide that takes you through building out a simple site.

## YAML

[YAML](https://yaml.org/) Ain’t Markup Language – what a fun acronym! This is what Jekyll’s front matter, data, and collections are written in.

# Liquid

Jekyll uses the Liquid templating language to process templates.

- [Liquid Homepage](https://shopify.github.io/liquid/): Liquid was created by Shopify and written in Ruby.
- [Documentation](https://rubydoc.info/gems/liquid): Ruby gems documentation.
- GitHub Wiki: [Liquid for Programmers](https://github.com/Shopify/liquid/wiki/Liquid-for-Programmers) and [Liquid for Designers](https://github.com/Shopify/liquid/wiki/Liquid-for-Designers)

# GitHub Pages

The site is being hosted on GitHub through GitHub Pages.

- [Setting up a GitHub Pages site with Jekyll](https://docs.github.com/en/github/working-with-github-pages/setting-up-a-github-pages-site-with-jekyll): This is GitHub’s documentation on everything we need to know about hosting a Jekyll site via GitHub Pages.

## Kramdown & Markdown

- [Kramdown Homepage](https://kramdown.gettalong.org/index.html): Kramdown is the Markdown converter that GitHub Pages relies on when hosting a Jekyll site.
- GitHub Flavored Markdown: Here’s a [GFM Spec guide](https://github.github.com/gfm/) and a simpler [cheatsheet](https://guides.github.com/pdfs/markdown-cheatsheet-online.pdf).

# Third-party Plugins

## CSS

- [Bootstrap](https://getbootstrap.com/) (v4.0.0): Quickly design and customize responsive mobile-first sites with Bootstrap, the world’s most popular front-end open source toolkit, featuring Sass variables and mixins, responsive grid system, extensive prebuilt components, and powerful JavaScript plugins.
- [Font Awesome](https://fontawesome.com/) (v5.2.0): Get vector icons and social logos on your website with Font Awesome, the web's most popular icon set and toolkit.
- [IcoFont](https://icofont.com/) (v1.0.1): 2100+ free icons to spice up your creative designs.
- [Linearicons](https://linearicons.com/) (v1.0.0): Ultra crisp line icons with integrity.
- [Slick](https://github.com/kenwheeler/slick/) (v1.8.0): The last carousel you'll ever need. No longer maintained. _Alternatives:_
  - [Splide](https://github.com/Splidejs/splide): A lightweight, powerful and flexible slider and carousel, written in pure JavaScript without any dependencies.
  - [Embla Carousel](https://github.com/davidcetinkaya/embla-carousel): The most fluid carousel library with unmatched swipe precision.
  - [Tiny Slider](https://github.com/ganlanyuan/tiny-slider): A Vanilla JavaScript slider for all purposes.
  - [Swiper](https://github.com/nolimits4web/swiper): The modern mobile touch slider with hardware accelerated transitions.
- [Owl Carousel](https://github.com/OwlCarousel2/OwlCarousel2) (v2.3.4): Deprecated. _Alternatives:_
  - [Splide](https://github.com/Splidejs/splide): A lightweight, powerful and flexible slider and carousel, written in pure JavaScript without any dependencies.
  - [Embla Carousel](https://github.com/davidcetinkaya/embla-carousel): The most fluid carousel library with unmatched swipe precision.
  - [Tiny Slider](https://github.com/ganlanyuan/tiny-slider): A Vanilla JavaScript slider for all purposes.
  - [Swiper](https://github.com/nolimits4web/swiper): The modern mobile touch slider with hardware accelerated transitions.
- [Animate.css](https://github.com/animate-css/animate.css) (v3.7.x): A cross-browser library of CSS animations. As easy to use as an easy thing.
- [Meanmenu](https://www.meanthemes.com/plugins/meanmenu/) (v2.0.7): A responsive menu plugin. No longer maintained.
- [Magnific Popup](https://github.com/dimsemenov/magnific-popup) (v1.1.0): A light-weight lightbox script. No longer maintained. Is this still needed?

## JavaScripts

- [Bootstrap](https://getbootstrap.com/) (v4.0.0): Quickly design and customize responsive mobile-first sites with Bootstrap, the world’s most popular front-end open source toolkit, featuring Sass variables and mixins, responsive grid system, extensive prebuilt components, and powerful JavaScript plugins.
- [Slick](https://github.com/kenwheeler/slick/) (v1.8.0): The last carousel you'll ever need. No longer maintained. _Alternatives:_
  - [Splide](https://github.com/Splidejs/splide): A lightweight, powerful and flexible slider and carousel, written in pure JavaScript without any dependencies.
  - [Embla Carousel](https://github.com/davidcetinkaya/embla-carousel): The most fluid carousel library with unmatched swipe precision.
  - [Tiny Slider](https://github.com/ganlanyuan/tiny-slider): A Vanilla JavaScript slider for all purposes.
  - [Swiper](https://github.com/nolimits4web/swiper): The modern mobile touch slider with hardware accelerated transitions.
- [Isotope](https://github.com/metafizzy/isotope) (v3.0.6): Filters & sorts magical layouts.
- [imagesLoaded](https://github.com/desandro/imagesloaded) (v4.1.4): Detects when images have been loaded. No longer maintained.
- [Waypoints](https://github.com/imakewebthings/waypoints) (v2.0.3): Triggers a function when you scroll to an element. No longer maintained. _Alternatives:_
  - [ScrollMagic](https://github.com/janpaepke/ScrollMagic): The javascript library for magical scroll interactions.
- [Counter-Up2](https://github.com/bfintal/Counter-Up2) (v1.0.x): A lightweight module that counts up to a targeted number when the number becomes visible. _Alternatives:_
  - [countUp.js](https://github.com/inorganik/countUp.js/): Animates a numerical value by counting to it.
- [Owl Carousel](https://github.com/OwlCarousel2/OwlCarousel2) (v2.3.4): Deprecated. _Alternatives:_
  - [Splide](https://github.com/Splidejs/splide): A lightweight, powerful and flexible slider and carousel, written in pure JavaScript without any dependencies.
  - [Embla Carousel](https://github.com/davidcetinkaya/embla-carousel): The most fluid carousel library with unmatched swipe precision.
  - [Tiny Slider](https://github.com/ganlanyuan/tiny-slider): A Vanilla JavaScript slider for all purposes.
  - [Swiper](https://github.com/nolimits4web/swiper): The modern mobile touch slider with hardware accelerated transitions.
- [Meanmenu](https://www.meanthemes.com/plugins/meanmenu/) (v2.0.7): A responsive menu plugin. No longer maintained.
- [Magnific Popup](https://github.com/dimsemenov/magnific-popup) (v1.1.0): A light-weight lightbox script. No longer maintained. Is this still needed?
- [Simple Jekyll Search](https://github.com/christian-fei/Simple-Jekyll-Search) (v1.7.2)
- [WOW](https://github.com/matthieua/WOW) (v1.1.3): Reveals CSS animation as you scroll down a page. No longer maintained.
<!-- - [scrollUp](https://markgoodyear.com/labs/scrollup/) (v2.4.1): Scroll to top button. No longer maintained. -->
- [ESLint](https://eslint.org/): Find and fix problems in your JavaScript code. We used the [`eslint-plugin-unicorn`](https://github.com/sindresorhus/eslint-plugin-unicorn) and [`eslint-plugin-prettier`](https://github.com/prettier/eslint-plugin-prettier) config extensions. It specifies a few ignorefiles in the `package.json` file.
- [Stylelint](https://stylelint.io/): A mighty, modern linter that helps you avoid errors and enforce conventions in your styles. We used the [`stylelint-config-sass-guidelines`](https://github.com/bjankord/stylelint-config-sass-guidelines) (based on the [Sass Guidelines styleguide](https://sass-guidelin.es/)) and [`stylelint-config-prettier`](https://github.com/prettier/stylelint-config-prettier) config extensions.
- [Prettier](https://prettier.io/): An opinionated code formatter. Prettier is run after ESLint and Stylelint. It has an ignorefile specified at `.prettierignore`.
- [Husky](https://typicode.github.io/husky/#/): Modern native git hooks made easy. We can use it to lint your commit messages, run tests, lint code, etc... when you commit or push. Husky supports all Git hooks. Read this blog post about [why husky has dropped conventional JS config](https://blog.typicode.com/husky-git-hooks-javascript-config/) to learn more about how it works under the hood.
- [lint-staged](https://github.com/okonet/lint-staged): Run linters on git staged files. We use this in conjunction with Husky to let it know which files to lint.