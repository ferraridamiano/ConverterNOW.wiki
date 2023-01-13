In the following I will describe you the step you should do in order to submit a new translation to this app. Converter NOW is already translated in many languages. Here's the current list of translations and the corresponing authors:
1. English
2. Italian
3. Portuguese (credits: @mezysinc)
4. French (credits: @Torok42)
5. Norwegian (credits: @FTno)
6. German (credits: @u2code)
7. Russian (credits: @vadimyoungg)
8. Turkish (credits: @muhaaliss)
9. Spanish (credits: @n-berenice)
10. Croatian (credits: @milotype)
11. Indonesian (credits: @the7thNightmare)
12. Japanese (credits: 匿名)
13. Arabic (credits: @omer358)
14. Polish (credits: @rehork)

There are two type of contributions you can do: translate just the app, or also the store pages. Feel free to translate one or the other or both.

## Translate the app strings
In [`packages/translations/lib/l10n`](https://github.com/ferraridamiano/ConverterNOW/tree/master/packages/translations/lib/l10n) you can find the translations. If you want to add a new language create a new file in the same folder. The name of the file must be `app_xx.arb`, where xx corresponds to the [ISO code of the language](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes). I suggest you to copy the `app_en.arb` file and translate all the strings to your language. If the translation of some strings is the same as in english it's not necessary to translate them.

Then, in [`lib/models/app_model.dart`](https://github.com/ferraridamiano/ConverterNOW/blob/67ea78913a60ed7e976c60cbb60615b431001b74/lib/models/app_model.dart#L26) add your language to `mapLocale` variable (please use the alphabetical order). You have to put the ISO language code and the name of the language already translated in your language. E.g. it's written "Español" and not "Spanish".

## Translate the f-droid / play store page
If you want to translate also the store page you need to create a new folder under [`fastlane/metadata/android`](https://github.com/ferraridamiano/ConverterNOW/tree/master/fastlane/metadata/android) with your language ISO code. You should translate `full_description.txt`, `short_description.txt` and `title.txt`. You should not translate the files under the `changelogs` folder. The translation of the `images` folder is optional. If you can use Gimp you can find the project files [here](https://drive.google.com/drive/folders/1QaPjJ42urN_hwPw_YrRq0YdQRrEOX-TG?usp=sharing). All the files that you do not translate are automatically copied from english.