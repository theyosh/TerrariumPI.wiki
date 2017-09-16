TerrariumPI can be translated pretty easy using a [PO Editor](https://poedit.net/). In order to add or update a translation use the following steps.

1. Create your own [fork](https://help.github.com/articles/fork-a-repo/)
2. Open the source language file from: `locales/terrariumpi.pot` with PO Editor
3. Add or update your translations
4. Save/export the translation to the following location: `locales/[language]_[LOCALE]/LC_MESSAGES/` using two letter codes. With the filename `terrariumpi.mo` and `terrariumpi.po`
5. Restart TerrariumPI and check if the new language is available at the System Settings page

When happy, sent a [pull request](https://help.github.com/articles/creating-a-pull-request-from-a-fork/) back and I can add the new translation.