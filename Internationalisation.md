### Overview
This boilerplate starts out with translations on English and Spanish. These translations are located on `config/locales` as `en.yml` and `es.yml` and you can add any other translation you want there.
On `config/locale.rb` you can find the available locales (which you have to update if you add or remove a language) and a default locale.
If you want to add a string you can do so by adding a key on the more fitting section (or add a new section) of the YAMLs (all of the supported languages files) and the corresponding value.

### Usage
To get a string of the setted language you should call the function `I18n.t` with the first argument being the keys on the YAML file with the exception of the language key which will be infered from the setted language. E.I: `I18n.t('errors.server')`. 
Interpolations can be do so like `'The %{runtime_value} I want to interpolate'` where `runtime_value` is a variable passed to the `I18n.t` function as part of the second argument hash. E.I: `I18n.t('errors.missing_param', param: 'username')`(Notice 'username' won't be translated).

On the file `app/controllers/concerns/localizable.rb` the language to use is selected with the following order of priority:
1. `current_user.locale`.
1. `locale` in the request query string.
1. `I18n.default_locale`.

Feel free to change this logic based on your project requirements.