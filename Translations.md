In the following I will suggest you the step you could do in order to submit a new translation to this app. Converter NOW is already translated in many languages, you can find the update list of languages [here](https://github.com/ferraridamiano/ConverterNOW/issues/2).

## Translate the app strings
In lib/l10n you can find the translation. If you want to add a new language create a new file in the same folder. The name of the file must be `app_xx.arb`, where xx corresponds to the ISO code of the language. I suggest you to copy the `app_en.arb` file and translate all the strings to your language. If the translation of some strings is the same as in english it's not necessary to translate them.

Then, in lib/models/app_model.dart add your language to `mapLocale` variable. You have to put the ISO language code and the name of the language already translated in your language. E.g. it's written "Español" and not "Spanish".

## Translate the f-droid / play store page
If you want to translate also the store page you need to create a new folder under `fastlane/metadata/android` with your language iso code. I suggest you to copy and rename the `en-US` folder. You should translate `full_description.txt`, `short_description.txt` and `title.txt`. You shouldn't translate the files under the `changelogs` folder. The translation of the `images` folder is optional. If you can use Gimp you can find the project files [here](https://drive.google.com/drive/folders/1QaPjJ42urN_hwPw_YrRq0YdQRrEOX-TG?usp=sharing).