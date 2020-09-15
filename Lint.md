= ESLint =
Custom rules:
* ember classes: use <code> eslint-plugin-ember</code> module, rules [https://github.com/ember-cli/eslint-plugin-ember here]
* ember templates: use <code>ember-template-lint</code> module

== classes ==

Install (done by default when generating project by ember-cli):
* install module in dev mode <code> npm install --save-dev eslint-plugin-ember </code>
* add to eslint configuration
<pre>
  plugins: ['ember' ],
  extends: [
    'eslint:recommended',
    'plugin:ember/recommended' // or other configuration
  ],
</pre>

== templates ==