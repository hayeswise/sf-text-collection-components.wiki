The Text Collection Components package contains the following sub-flows.
* Split
* Text Collection Includes
* Text Collection To String

# Split
Separates the input text into a collection of text values. The comma is the default separator. Optionally, a separator can be provided and it can a be text string such a semi-colon, one or more spaces, or a word, such as "and".

![Split flow diagram](https://github.com/hayeswise/sf-text-collection-components/blob/master/images/Split%20Flow.png)

# Text Collection Includes
Returns true if a text collection (array) contains the provided value; otherwise, returns false.

![Text Collection Includes flow diagram](https://github.com/hayeswise/sf-text-collection-components/blob/master/images/Text%20Collection%20Includes%20Flow.png)

This flow iterates over each item in the input text collection looking for the provided input value. When the value is found, there is no need to continue the loop. To make this work, in the "Initialize" assignment, I made a copy of the collection. See the following diagram.

![Initialize assignment](https://github.com/hayeswise/sf-text-collection-components/blob/master/images/Initialize.png)

The loop collection variable is set to the copy of the collection.

![For Each Item loop diagram](https://github.com/hayeswise/sf-text-collection-components/blob/master/images/For%20Each%20Item%20Loop.png)

The looping is ended by setting the collection variable to an empty collection as shown in the following diagram.

![Stop the looping diagram](https://github.com/hayeswise/sf-text-collection-components/blob/master/images/Set%20Found%20%26%20Stop%20Searching.png)

The EmptyCollection is a Text collection variable that is defined and items are never added to it.

# Text Collection To String
Returns a Text collection (array) as a comma separated string of values.  The default format is "[value1, value2, ...]". The enclosing brackets can be suppressed and the the individual values can be quoted.

![Text Collection To String flow diagram](https://github.com/hayeswise/sf-text-collection-components/blob/master/images/Text%20Collection%20To%20String%20Flow.png)

This flow iterates over each item in the input text collection and creates the comma separated string of values.
