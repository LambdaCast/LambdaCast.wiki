# 
# How to create a translation

At first you have to go into the root folder (this is not lambaproject or videos). (If you are on a local machine in dev-mode, you should activate virtualenv as described on the Installation page) Then you insert into your terminal:

`django-admin.py makemessages -l fr`

# Start translating

Then in the locale folder you find in the root directory there will be a new folder called what you inserted as language (here: french so it will be "fr"). [Here](http://www.i18nguy.com/unicode/language-identifiers.html) you will find a list of translation shorts.

Open the translation file

`locale/fr/LC_MESSAGES/django.po`

There you can add your translation like this:

```
#: livestream/feeds.py:16
msgid "The next streamings"
msgstr "Bonjour Bonjour Bonjour" 
```

# Compile your translation

If you have finished your translation or **you just want to get the translations to work** you have to execute:

`django-admin.py compilemesssages`

in your root directory, so you have an .mo file like

`locale/fr/LC_MESSAGES/django.mo`


# Alternative Instructions

If you're German-speaking you can use this awesome instruction: http://stefanimhoff.de/notiz/lokalisierung-von-projekten-mit-django/