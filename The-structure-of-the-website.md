# Introduction

[carbondesignsystem.com](http://www.carbondesignsystem.com) is created with [React](https://reactjs.org/) and is using a combination of tools and packages in order to render its content. This page explains how the website is set up and how to update certain parts of the website.

Before getting started, make sure you have [a local version of the website](https://github.com/carbon-design-system/design-system-website/wiki/Updating-content-on-carbondesignsystem.com#step-1-get-a-local-version-of-the-github-repo-on-your-computer) and that you are working from a fork and a branch.

## Overall structure

The main structure of the website is the following:
```
build
config
├── env.js
├── paths.js
├── polyfills.js
├── webpack.config.dev.js
├── webpack.config.prod.js
public
scripts
├── build.js
├── crawler.js
├── frontmatter.js
├── start.js
src
├── app
│   └── components
│       └── custom
│       └── internal
│   └── pages
│       └── add-ons
│       └── component-status
│       └── components
│       └── data-vis
│       └── getting-started
│       └── guidelines
│       └── overview
│       └── resources
│       └── style
│       └── themes
│       └── whats-new
│       ├── 404.js
│   └── scss
│       └── global
│       ├── main.scss
├──assets
│   └── downloads
│   └── fonts
│   └── images
│   └── syntax
├── content
│   └── add-ons
│   └── components
│   └── getting-started
│   └── guidelines
│   └── overview
│   └── resources
│   └── style
│   └── themes
│   └── whats-new
│   ├── main.scss
├── data
│   └── add-ons
│   └── components
│   └── guidelines
│   ├── colors.json
│   ├── component-status.json
│   ├── data-vis-colors.json
│   ├── site-nav-structure.json
│   ├── sitecontent.js
├── polyfills
│   ├── custom-event.js
│   ├── element-closest.js
│   ├── element-matches.js
│   ├── index.js
│   ├── toggle-class.js
├── carbon-components.js
├── index.js
├── routes.js
index.js
manifest.yml
```