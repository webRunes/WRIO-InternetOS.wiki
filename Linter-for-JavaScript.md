Статический анализатор ESLint легко настраивается через конфиг файлы .eslintrc.

ESLint поддерживает JSX что удобно для разработки на React.

Проверка кода должна происходить для каждого Pull Request при сборке на Travis-CI.
Индикатором проверки будет статус сборки на Travis-CI.

По умолчанию правила для React берутся из eslint-plugin-react.

Для работы ESLint с React необходимы следующии зависимости:
* [eslint](https://github.com/eslint/eslint)
* [eslint-plugin-react](https://github.com/yannickcr/eslint-plugin-react)
* [esprima-fb](https://github.com/facebook/esprima/tree/fb-harmony)