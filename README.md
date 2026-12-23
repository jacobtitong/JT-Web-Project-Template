# Web-Project-Template

A repository containing my preferred default setup when making a new web project.

## Contents

- [How to Use](#how-to-use)
  - [Configuring](#configuring)
  - [FAQs](#faqs)
- [How to Deploy](#how-to-deploy)
- [Credits](#credits)

## How to Use

1. Create a new remote repository using this template.
2. Clone your newly-made repository into your local machine via `git clone`.
3. [Configure the set-up](#configuring)
4. Once ready, run `npm install` to install all the [dependencies](package.json).
   > **Note:** There is no need to initialize npm since there is already a `package.json` file.
5. Load the whole project using [pre-made scripts](package.json). `npm run build` to bundle the source code, or `npm run dev` to do the same thing but also updates live for every new change you make and hosts a live preview of the web project. After doing so, the distribution code will appear.

### Configuring

#### Naming the Project

Make sure to rename the project itself by changing the `name` property in [package.json](package.json) and [package-lock.json](package-lock.json).

#### Removing Dependencies

1. If you will not be using CSS files.

- remove the [css-loader](package.json) and [style-loader](package.json) dependencies.
- remove all the CSS files in the [source code](./src/).
- remove the object with the loaders' [rule](webpack.common.js).

2. If you will not be using HTML files.

- remove the `html-webpack-plugin` dependency in [package.json](package.json).
- remove `HtmlWebpackPlugin` under `plugins` in [webpack.common.js](webpack.common.js).
- remove `import HtmlWebpackPlugin from "html-webpack-plugin"` in [webpack.common.js](webpack.common.js).
- remove the `watchFiles: ["./src/template.html"]` under `devServer` in [webpack.dev.js](webpack.dev.js).
- remove the HTML files in the [source code](./src/).

3. If you will not be using `Jest`.

- remove the `@babel/preset-env` and `jest` dependencies in [package.json](package.json).
- remove the [babel.config.js](babel.config.js) file **if its configurations are only for the purpose of converting ESM to CJS syntax** (see [Why does ESM's import/export Syntax Work on Jest?](#why-does-esms-importexport-syntax-work-on-jest)).

4. If you will not be running [JavaScript code in the terminal](#how-to-run-javascript-code-in-the-terminal).

- remove the `nodemon` dependency in [package.json](package.json).

#### Removing SVG Rule

If you do not need to load SVG files with [this method](#how-to-load-images), remove the object under `rules` with the `svg` test and `asset/source` type in [webpack.common.js](webpack.common.js).

#### Renaming Important Files

> **Note :** When renaming these files, you must configure some settings so that webpack does not break.

1. [template.html](./src/template.html) - configure the `template` in [webpack.common.js](webpack.common.js) and `watchFiles` in [webpack.dev.js](webpack.dev.js).
2. [index.js](./src/index.js) - configure the `entry` in [webpack.common.js](webpack.common.js) and `main` in [package.json](package.json).
3. `Final output (bundled JS file)` - configure the `filename` under `output` in [webpack.common.js](webpack.common.js).

#### Removing DOM Element Factory

Simply delete the [createDOM.js](createDOM.js) and [turnToDOM.js](turnToDOM.js) files.

### FAQs

#### What does `css-loader` and `style-loader` do?

It tells webpack that if it encounters an imported file ending with `.css`, it will use the loaders to process that CSS file.

- `css-loader` - will read any CSS files we import in a JavaScript file and store the result in a string.
- `style-loader` - takes the string from the `css-loader` and actually adds the JavaScript code that will apply those styles to the page.

#### Why does order matter for these loaders?

Webpack run loaders starting at the end as such:

```js
/// runs css-loader first, then style-loader.
{
    test: /\.css$/i,
    use: ["style-loader", "css-loader"],
},
```

This is because we want to convert the CSS files into a string with `css-loader` first before using the `style-loader` to inject the JavaScript that applies the CSS in that string to the HTML page.

#### How to apply CSS files?

Just simply import the file in a JavaScript file that is part of the dependency graph. For instance...

```js
import "./styles.css";
```

#### How to apply a single-page HTML file?

This initial template set-up has the `html-webpack-plugin` installed and configured along with `webpack`. Therefore, it converts the [template.html](./src/template.html) file into JavaScript code which can be read by webpack, and it automatically links the entry `.js` file to that HTML file.

#### How to load images?

1. Image files used in CSS inside `url()` - Nothing to do. `css-loader` already handles this.
2. Image files referenced in HTML (e.g. `src` of an `<img>`) - you must install `html-loader`. Follow the guide in [TOP's webpack lesson](https://www.theodinproject.com/lessons/javascript-webpack#loading-images) on how to install and apply it.
3. Images used in JavaScript where they are imported - Follow the guide in [TOP's webpack lesson](https://www.theodinproject.com/lessons/javascript-webpack#loading-images).

#### How to load SVGs?

Simply by adding the following rule in [webpack.common.js](webpack.common.js).

```js
{
    test: /\.svg$/,
    type: "asset/source",
}
```

With this rule, every `.svg` file imported in a JavaScript file, will return the source code of the SVG file itself in a string. You can convert this string into an actual DOM element using the [createDOM() function](src/createDOM.js).

#### How to Use ESLint?

Once you have the necessary packages installed for ESLint, run `npx eslint project-dir/file-name.extension` or the script `npm run check/eslint` to detect any linting warning or errors from a **JavaScript or CSS file**.

#### How to Use Prettier?

Once you have the necessary packages installed for Prettier, run the following commands...

1. To check files unformatted with the prettier rules:

```console
npx prettier file-name.extension --check
```

or the script `npm run check/prettier`.

2. To format files, following prettier rules:

```console
npx prettier file-name.extension --write
```

#### How to Know If There Are Conflicting Rules Between ESLint and Prettier?

Run the following command to know conflicting rules.

```console
npx eslint-config-prettier path/to/main.js
```

(Change path/to/main.js to a file that exists in your project.)

#### How to use Jest?

Run the following command to run the test cases...

**In a specific file:**
```console
npm test path/to/test.spec.js
```

(Change the path/to/test.spec.js to a file that exists in your project.)

**All testing files:**

```console
npm test
```

#### Why Does ESM's import/export Syntax Work on Jest?

Since Jest uses CJS's `require/module.exports` syntax, this template repository uses `babel` with the following configuration in [babel.config.js](babel.config.js) to convert ESM to CJS syntax.

#### How to Run JavaScript Code in the Terminal

Follow the instructions in this guide about [Node CLI](https://github.com/nodejs/nodejs.dev/blob/aa4239e87a5adc992fdb709c20aebb5f6da77f86/content/learn/command-line/node-run-cli.en.md).

By running `node file.js`, you can run the code with its outputs showing in the terminal.

Since this project uses webpack, running the `main.js` output file in the `dist/` directory makes more sense than running the [index.js](./src/index.js) entry file in the `src/` directory. And if you want to run the output file for every new change in your source code, we must **bundle the output file first and run node on it**. To do that, do the following steps:

1. On one terminal, run the script `npm run watch` to watch the files in the `src/` folder and bundles it for every new change.
2. On another terminal, run the script `npm run run/js` to run node in the bundled file for every new change.

Since your source code is bundled for every new change, the bundled (output) file also changes. Therefore, it makes running the `main.js` file in the terminal automatic.

## How to Deploy

1. Manually create a branch called gh-pages via `git branch gh-pages`. You only need to do this the first time you deploy. The rest of the steps should be done every time you deploy or redeploy your project.
2. Run `npm run deploy` to do the following script:

```json
"scripts:" {
  "deploy": "git checkout gh-pages && git merge main --no-edit && npm run build && git add dist -f && git commit -m \"Deployment commit\" && git subtree push --prefix dist origin gh-pages && git checkout main"
}
```

3. Switch the source branch of Github Pages (in settings) to `gh-pages`.

## Credits

1. [reset.css](src/reset.css) is a direct copy of [Josh Comeau](https://www.joshwcomeau.com/about-josh/)'s [Modern CSS Reset](https://www.joshwcomeau.com/css/custom-css-reset/). Although I added a new addition to it with a `font-family` [check line 27](src/reset.css#L27) and putting it in the `body` element to have default font-styles of the user's operating system which is based around [Geoff Graham](https://css-tricks.com/author/geoffgraham/)'s [System Font Stack](https://css-tricks.com/snippets/css/system-font-stack/).
2. [README-template.md](README-template.md) is based around [Frontend Mentor](https://www.frontendmentor.io/)'s challenge template for README.md files.
3. [package.json](package.json) uses the default setup for initializing `npm`. Its [scripts](package.json) and [devDependencies](package.json) are compiled based on [The Odin Project](https://www.theodinproject.com/)'s recommendations for setting up webpack through these lessons: (1) [Webpack](https://www.theodinproject.com/lessons/javascript-webpack), and (2) [Revisiting Webpack](https://www.theodinproject.com/lessons/node-path-javascript-revisiting-webpack).
4. [webpack.common.js](webpack.common.js), [webpack.dev.js](webpack.dev.js), and [webpack.prod.js](webpack.prod.js) are files that are configured based around [Webpack's "Production" guide](https://webpack.js.org/guides/production/).
5. [createDOM.js](src/createDOM.js) is based around [Kyle Shevlin's DOM Element Factory](https://kyleshevlin.com/how-to-write-your-own-javascript-dom-element-factory/), while [turnToDOM.js](src/turnToDOM.js) is gotten from this [StackOverFlow answer](https://stackoverflow.com/a/3104237) on how to convert HTML string into DOM elements.
6. The minimum requirements for ESLint required the [eslint, @eslint/js, and globals dependencies](package.json), including the [eslint.config.js](eslint.config.js) file, which came from the [Getting Started (ESLint)](https://eslint.org/docs/latest/use/getting-started) documentation. The [prettier](package.json) package came from its [installation page](https://prettier.io/docs/install.html#set-up-your-editor) and setting up [.prettierignore](.prettierignore) & [.prettierrc](.prettierrc). To combine ESLint with Prettier, this Github repository on installing [eslint-config-prettier](https://github.com/prettier/eslint-config-prettier#cli-helper-tool) was followed. Lastly, [@eslint/css](package.json) was integrated from their [2025 announcement](https://eslint.org/blog/2025/02/eslint-css-support/).
7. [babel.config.js](babel.config.js) is required to convert ESM's `import` / `export` syntax to `require` / `module.exports` which is the CJS syntax, mandatory for using [Jest](https://jestjs.io/) which is installed as one of the `devDependency` packages [here](package.json). [eslint.config.js](eslint.config.js) was also configured using this [guide](https://jestjs.io/docs/getting-started#using-eslint) in order for ESLint to understand Jest globals.
8. This section [How to Run JavaScript Code in the Terminal](#how-to-run-javascript-code-in-the-terminal) is made possible because of this [Node CLI guide](https://github.com/nodejs/nodejs.dev/blob/aa4239e87a5adc992fdb709c20aebb5f6da77f86/content/learn/command-line/node-run-cli.en.md) on how to run JavaScript files in the terminal, and this [Webpack guide](https://adebola-niran.medium.com/how-to-auto-reload-changes-in-javascript-code-using-webpack-bf53858e1f92) on how to bundle source code for every new change without `npx webpack serve`.
