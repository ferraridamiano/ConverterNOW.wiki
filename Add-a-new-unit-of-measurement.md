Converter NOW uses [`units_converter`](https://github.com/ferraridamiano/units_converter) to convert units. So the first things is to submit a new PR to that repo. Then you have to link your unit in Converter NOW, which is pretty easy.

## Add units to `units_converter` package

Let's add a couple of new units (troy ounce and pennyweight) together:
In `units_converter` I first have to figure out to what property my unit belong. Is it a length unit, a force unit, an energy unit, ...? In our case this two units belongs to mass property. Ounce you have figured out the property we have to add the unit to the enum of the property. Does the new unit have a symbol? if yes we have to add it, otherwise you can avoid to insert it.
Let's add our units to MASS enum:
```dart
enum MASS {
  grams,
  //...
  pennyweights,
  troy_ounces,
}
```
Let's add their symbols (I usually retrive this info from Wikipedia):
```dart
mapSymbols: {
  MASS.grams: 'g',
  //...
  MASS.pennyweights: 'dwt',
  MASS.troy_ounces: 'oz t',
},
```
Next we have to define what is the relation with another unit. For example, 1 centimeter = 0.01 meters, 1 degree fahreneit = 1.8 celsius + 32. 0.01 and 1.8 are product coeffient, 32 is a sum coefficient. In our case 1 pennyweight = 1.55517384 grams and 1 troy ounces = 20 pennyweights. So let's add it:

```dart
conversionTree: ConversionNode(name: MASS.grams, leafNodes: [
  //...
  ConversionNode(
    coefficientProduct: 1.55517384, // A pennyweight is 1.55517384 times his parent (grams)
    name: MASS.pennyweights,
    leafNodes: [
      ConversionNode(
        coefficientProduct: 20, //A troy ounce is 20 times his parent (pennyweight)
        name: MASS.troy_ounces,
      ),
    ],
  ),
]);
```
And finally let's add the two getter method:
```dart
Unit get pennyweights => getUnit(MASS.pennyweights);
Unit get troy_ounces => getUnit(MASS.troy_ounces);
```

⚠️ Tests are missing

Now we can PR to `units_converter` repo.

## Add the new units to Converter NOW

The hard work is finally done, now let's add this units to Converter NOW. The first thing we have to do is translate the unit to all the available languages (you can leave the english translation to the languages that you don't know and mark the translation as untranslated). Let's edit all the app_xx.arb file (make sure the key is the same for each translation and follows the [camelCase](https://en.wikipedia.org/wiki/Camel_case) format). For example for app_en.arb:
```json
"grams": "Grams",

"pennyweights": "Pennyweights",
"troyOunces": "Troy ounces",
```
Note: for currencies translations you can use the currencies names written [here](https://github.com/umpirsky/currency-list).

Next we have to define its default position in the app, you can do it by editing `default_order.dart`. Finally we have to link the translation to the units. To do it we just need to edit `property_unit_maps.dart`. These two changes are really intuitive. And we are done! Let's compile the app and test if everything is ok and then create a PR with your commit!

Take a look to [this commit](https://github.com/ferraridamiano/ConverterNOW/commit/133d4294828a08e87d8e7f233f884a9055bb7fe8) where I added a couple of new units

Thanks for your contribution! 💚