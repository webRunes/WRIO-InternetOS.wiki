Static analyzer ESLint is easy to configure via config files .eslintrc.

ESLint supports JSX and convenient for React development.

Code verification should occur for each Pull Request when building on Travis-CI.
The check indicator is a status on Travis-CI.

By default, the rules for React are taken from eslint-plugin-react.

The following dependencies are required for ESLint to work with React:
* [eslint](https://github.com/eslint/eslint)
* [eslint-plugin-react](https://github.com/yannickcr/eslint-plugin-react)
* [esprima-fb](https://github.com/facebook/esprima/tree/fb-harmony)