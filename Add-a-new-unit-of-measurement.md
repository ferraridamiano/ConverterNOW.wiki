Converter NOW uses a [units_converter](https://github.com/ferraridamiano/units_converter) package to convert units. So the first things is to submit a new PR to that repo. Then you have to enable your unit in Converter NOW, which is pretty easy.

Let's add a couple of new units (troy ounce and pennyweight) together:
In units_converter I first have to figure out to what property my unit belong. Is it a length unit, a force unit, an energy unit,..? In our case this two units belongs to mass property. Ounce you have figured out the property we have to add the unit to the enum of the property. Our unit has a symbol? if yes we have to add it, otherwise you can avoid to insert it.

Next we have to define what is the relation with another unit. For example, 1 meters = 100 centimeters, 1 degree celsius = xx fahreneit + constant. 100 and xx are product coeffient, constant is a sum coefficient. In our case ....

Let's try if the conversion work, let's try a simple example:


The result is the same we expected.
Now we can PR to units_converter repo.
Next thing is to include this unit to Converter NOW. What we have to do is translate the unit to all the available language. Let's edit all the app_xx.arb file (make sure the key is the same for each translation and follows the camelCase format)
Now we just need to incrment by 1 the order list (because we are adding 1 unit).


That's it! Thanks for your contribution