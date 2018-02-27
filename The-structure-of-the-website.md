# Introduction

[carbondesignsystem.com](http://www.carbondesignsystem.com) is created with [React](https://reactjs.org/) and is using a combination of tools and packages in order to render its content. This page explains how the website is set up and how to update certain parts of the website.

Before getting started, make sure you have [a local version of the website](https://github.com/carbon-design-system/design-system-website/wiki/Updating-content-on-carbondesignsystem.com#step-1-get-a-local-version-of-the-github-repo-on-your-computer) and that you are working from a fork and a branch.

## **Table of contents:**
* **[Step 1: Get a local version of the GitHub repo on your computer](#step-1-get-a-local-version-of-the-github-repo-on-your-computer)**
  * [Deleting a repo](#deleting-a-repo)
  * [Forking and cloning a repo](#forking-and-cloning-a-repo)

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

### The `build` folder

The `build` folder is auto-generated when running the commands `npm run build-external` or `npm run build-internal`. We run these commands before deploying the website to IBM Cloud both for our public site (http://www.carbondesignsystem.com) and our internal site (http://design-system.stage1.mybluemix.net/). It is used by `express` in the root `index.js` file to serve our static files such as images, CSS files, and JavaScript files. The CSS and JavaScript files are generated using `webpack` while the HTML is being generated from the `index.hbs` file in the `public` folder.

```
app.use(express.static('./build'));

app.get('/*', (req, res) => {
  res.setHeader('Content-Type', 'text/html; charset=UTF-8');
  res.sendFile(path.join(__dirname, './build', 'index.html'));
});
```


### The `config` folder

The `config` folder includes the files needed for the `webpack` configuration and the files are all based directly off of the files used in [create-react-app](https://github.com/facebook/create-react-app).

`env.js` defines the environment variables used in the webpack config.
`paths.js` includes shorthands for all the different paths used in the webpack config.
`polyfills.js` includes some of the polyfills needed for React.

`webpack.config.dev.js` is the Webpack configuration file for the dev setup. 
It takes care of parsing our React application and making sure a static website is bundled up and generated with all of our needed assets.
`webpack.config.prod.js` is the Webpack configuration file for the production setup. 
The biggest difference between the dev config and the prod config is that the prod config includes parts for uglifying our HTML and JS.


### The `scripts` folder

