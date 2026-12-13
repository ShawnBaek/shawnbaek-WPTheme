<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme-design/cover-dark.png">
  <img src="docs/readme-design/cover.png" width="936" alt="WordPress Theme">
</picture>

**A WordPress theme starter for React developers.**

I wanted to build a WordPress theme with React and spend more time on typography. I put the pieces together in `shawnbaek-WPTheme`.

<p><a href="#theme-demo">Theme demo</a> · <a href="#focus-on-design-typography-vertical-rhythm">Typography</a> · <a href="#local-setup">Local setup</a> · <a href="#build">Build</a></p>

## Before you build

This project uses React Router 4, Bootstrap 4 beta and `node-sass` 4. Check [package.json](package.json) before choosing a Node version. I’d start with a local WordPress installation.

## Local setup

1. [Install WordPress locally](https://developer.wordpress.org/advanced-administration/before-install/howto-install/). My original setup used [MAMP](https://www.mamp.info/en/).
2. In `wp-content/themes`, run `git clone https://github.com/ShawnBaek/shawnbaek-WPTheme.git`. Activate the theme in **Appearance → Themes**.
3. From the theme directory, install the dependencies and start the watcher.

```sh
npm install
npm run watch
```

Open the local site, change a Sass rule and refresh the page to see the change.

## Theme demo

[Shawn Baek’s blog](https://shawnbaek.com) · Original theme recording

![The original WordPress theme in use](./images/shawnbaek.gif)

## Focus on Design: Typography Vertical Rhythm

I used [Gridlover](https://www.gridlover.net/) to set the type scale and line spacing in Sass. The grid below shows how the headings and paragraphs line up.

![Heading and paragraph baselines on the type grid](./images/typography.png)

## Libraries

* webpack
* react.js
* react router v4
* react router dom
* bootstrap v4 beta2
* wordpress rest api
* advanced custom field (WordPress Plugin)

### WordPress Setup

* [WordPress Official Install Guide](https://codex.wordpress.org/Installing_WordPress_Locally_on_Your_Mac_With_MAMP)
* [WordPress Theme Development Guide](https://codex.wordpress.org/Theme_Development)
* [WordPress REST API](https://developer.wordpress.org/rest-api/)
* [Advanced Custom Fields](https://www.advancedcustomfields.com/)
* [Advanced Custom Fields to REST API](https://wordpress.org/plugins/acf-to-rest-api/)
* [Faker Press](https://wordpress.org/plugins/fakerpress/)

## Build

Build the development bundle once.

```sh
npm run build
```

## Production build

This builds the production bundle.

```sh
npm run production
```

## TODO

* react-router Sub Route
* fix bootstrap navbar collapse problem
* SEO

## Server Side Rendering?
The starter renders on the client. I plan to improve SEO without adding server-side rendering.

## Any Questions?
* email me at shawn@shawnbaek.com

### Thanks for

* [Foxhound Wordpress Theme](https://github.com/ryelle/Foxhound)
* [Stephen Grider](https://github.com/StephenGrider)
* [WReact Wordpress Starter](https://github.com/itzikbenh/WReact)
