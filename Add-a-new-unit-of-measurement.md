Converter NOW uses a [units_converter](https://github.com/ferraridamiano/units_converter) package to convert units. So the first things is to submit a new PR to that repo. Then you have to enable your unit in Converter NOW, which is pretty easy.

Let's add a couple of new units (troy ounce and pennyweight) together:
In units_converter I first have to figure out to what property my unit belong. Is it a length unit, a force unit, an energy unit,..? In our case this two units belongs to mass property. Ounce you have figured out the property we have to add the unit to the enum of the property. Our unit has a symbol? if yes we have to add it, otherwise you can avoid to insert it.
Let's add our units to MASS enum:
```dart
enum MASS {
  grams,
  //...
  pennyweights,
  troy_ounces,
}
```
Let's add their symbols (I retrive this info from Wikipedia):
```dart
final Map<MASS, String> mapSymbols = {
  MASS.grams: 'g',
  //...
  MASS.pennyweights: 'dwt',
  MASS.troy_ounces: 'oz t',
};
```
Next we have to define what is the relation with another unit. For example, 1 centimeter = 0.01 meters, 1 degree fahreneit = 1.8 celsius + 32. 0.01 and 1.8 are product coeffient, 32 is a sum coefficient. In our case 1 pennyweight = 1.55517384 grams and 1 troy ounces = 20 pennyweights. So let's add it:

```dart
unit_conversion = Node(name: MASS.grams, leafNodes: [
  //...
  Node(
    coefficientProduct: 1.55517384, // A pennyweight is 1.55517384 times his parent (grams)
    name: MASS.pennyweights,
    leafNodes: [
      Node(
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
Let's try if the conversion work with a simple example:
```dart
Mass mass = Mass();
mass.convert(MASS.pennyweights, 1);
print('1 pennyweight = ${mass.grams.value}');
mass.convert(MASS.troy_ounces, 10);
print('10 troy ounces = ${mass.pennyweights.value}');
```
The output is:
```
1 pennyweight = 1.55517384
10 troy ounces = 200.0
```
Now we can PR to units_converter repo.
The hard work is finally done, now let's add this units to Converter NOW

Next thing is to include this unit to Converter NOW. What we have to do is translate the unit to all the available language. Let's edit all the app_xx.arb file (make sure the key is the same for each translation and follows the camelCase format)
Now we just need to incrment by 1 the order list (because we are adding 1 unit).


That's it! Thanks for your contribution