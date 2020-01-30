# New
The new way of translating is done through the web browser. For this we use the wonderful software package [Weblate](https://weblate.org/). You can just login with your Github credentials.

## Current status
<a href="https://weblate.theyosh.nl/engage/terrariumpi/?utm_source=widget">
<img src="https://weblate.theyosh.nl/widgets/terrariumpi/-/webinterface/multi-auto.svg" alt="Translation status" />
</a>


Start translating TerrariumPI! https://weblate.theyosh.nl/

# Legacy
TerrariumPI can be translated pretty easy using a [PO Editor](https://poedit.net/). Make sure the translations are done at the **master** branch. In order to add or update a translation use the following steps.

To be notified for new translations subscribe to issue: [Translation updates](https://github.com/theyosh/TerrariumPI/issues/115)

## Creating new translation

1. Create your own [fork(1)](https://help.github.com/articles/fork-a-repo/) or [fork(2)](https://reflectoring.io/github-fork-and-pull/)
2. Open the source language file from: `locales/terrariumpi.pot` with PO Editor and select your language
![](https://github.com/theyosh/TerrariumPI/blob/master/screenshots/StartTranslating.png?raw=true)
3. Add or update your translations
![](https://github.com/theyosh/TerrariumPI/blob/master/screenshots/Translating.png?raw=true)
4. Save/export the translation to the following location: `locales/[language]_[LOCALE]/LC_MESSAGES/` using two letter codes. With the filename `terrariumpi.mo` and `terrariumpi.po`
![](https://github.com/theyosh/TerrariumPI/blob/master/screenshots/TranslatingExport.png?raw=true)
5. [Restart TerrariumPI](https://github.com/theyosh/TerrariumPI/wiki/FAQ#how-to-restart-terrariumpi) and check if the new language is available at the System Settings page

## Updating translation

1. Update your fork with the remote TerrariumPI **master** branch [update fork(1)](https://help.github.com/articles/fork-a-repo/) or [update fork(2)](https://reflectoring.io/github-fork-and-pull/)
2. Open the existing translation file at location: `locales/[language]_[LOCALE]/LC_MESSAGES/terrariumpi.po`
3. In PO Edit go to menu `Catalog` -> `Update from POT file` and select the POT file at location: `locales/terrariumpi.pot`
![](https://github.com/theyosh/TerrariumPI/blob/master/screenshots/UpdateTranslation.png?raw=true)
![](https://github.com/theyosh/TerrariumPI/blob/master/screenshots/ImportNewTranslations.png?raw=true)
4. Add or update your translations
![](https://github.com/theyosh/TerrariumPI/blob/master/screenshots/Translating.png?raw=true)
5. Save/export the translation to the following location: `locales/[language]_[LOCALE]/LC_MESSAGES/` using two letter codes. With the filename `terrariumpi.mo` and `terrariumpi.po`
![](https://github.com/theyosh/TerrariumPI/blob/master/screenshots/TranslatingExport.png?raw=true)
6. [Restart TerrariumPI](https://github.com/theyosh/TerrariumPI/wiki/FAQ#how-to-restart-terrariumpi) and check if the new language is available at the System Settings page

When happy, sent a [pull request](https://help.github.com/articles/creating-a-pull-request-from-a-fork/) from your **master** branch to the TerrariumPI **master** branch, and I can add the new translation.