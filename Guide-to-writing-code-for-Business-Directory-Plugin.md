The current version of this doc is included [in Google Docs](https://docs.google.com/document/d/1QiJmcAGPZ5kL6JCmy_Tdn7KjUucK56wyGRAnW_naGLk/edit#heading=h.ic5u9cphlcs9)

## Creating a new branch
When working on code, create a new branch and submit it as a pull request when it is complete. Pull requests are easiest to review when they also include any applicable unit tests.

If you are creating a branch for an existing issue, name it issue-#### (#### = the Github issue number). Please do not include any slashes (/) in the branch name.

## Submitting a pull request
The title of the pull request will be used for the commit description. Be sure to include a link to the relevant issue in the description for the pull request.

## Coding standards
- We follow WordPress coding standards (pretty much):
  - https://make.wordpress.org/core/handbook/best-practices/coding-standards/php/
  - https://make.wordpress.org/core/handbook/best-practices/coding-standards/javascript/
- We indent with tabs (which is one of the WordPress coding standards, but especially easy to miss).
- Note: some of our earlier code doesn't follow WordPress coding standards.  When you submit a pull request with code changes, it's best not to fix surrounding code to follow WordPress coding standards, as this makes it harder for the person reviewing the code to see what code changes you've made. You can submit a separate pull request just with formatting changes, if you like.
- Each commit is run through code styling checks and unit tests with Github Actions. This code base does not yet meet all the requirements so it requires a more careful check to make sure the tabulation and spacing is correct.

## Javascript
- Although we have a lot of jQuery in our plugins, we are working toward replacing it with vanilla JS. When adding new js, avoid jQuery as much as possible. This is especially important for the front-end javascript. 
- When working with javascript, add this in your wp-config.php in order to use the non-minified version:
  - define( 'SCRIPT_DEBUG', true );
- Run the command `grunt watch` and make javascript changes in the non-minified version. This will automatically compile the combned and minified scripts and styles.

## Prefixing
- When creating a new hook, use the wpbdp_ prefix (not to be confused with wpdb). This helps prevent collisions with other plugins, and helps us know if the hook is used by WordPress or not.
- Also prefix ajax hooks with wpbdp_. For example 'wp_ajax_wpbdp_hookhere'
- If a function is outside of a class/closure, use a prefix. If inside, do not use a prefix.

## Getting Started with Grunt

Our [Gruntfile.js](https://github.com/Strategy11/business-directory-plugin/blob/master/Gruntfile.js) includes some JS functions designed to make it easy to register tasks for our plugins.

Run the following commands:
1. `npm install`
2. `npm install -g grunt-cli`
2. `grunt watch`

### Available Tasks

Currently, the Grunt tasks below are available for you to use.

All tasks, except `watch` receive either `core` or a premium module ID as argument. For instance, `grunt minify:core` minifies assets of the core plugin, while `grunt release:zipcodesearch` would prepare a release of the ZIP Code Search premium module.

- `watch`: When developing, CSS stylesheets and `.min.js` files are generated from their source LESS and `.js` files. This task watches the repository directory for changes to `.less` or `.js` files and automatically generates the corresponding minified assets for you.
- `minify`: Minifies assets, generating `.min.css` files from LESS files and `.min.js` files from JS source files.
- `i18n`: Generates the POT file for a given plugin.
- `release`: Runs `minify`, `i18n` and also creates a ZIP package of the desired plugin.
