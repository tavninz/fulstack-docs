.. _sec-python-variables:

Variables in Python
===================

In Python, a variable is a symbolic name that is a reference or pointer to an object. Once an object is assigned to a variable, you can refer to the object by that name.

.. code-block:: python

   x = 5
   name = "Alice"
   print(x)
   print(name)


Displaying Variables
--------------------

.. code-block:: python

   # Displaying variables
   print("Value of x:", x)
   print("Name:", name)

Using print() Displaying Variables
----------------------------------

**1. Using Commas (Simple Concatenation)**

   The simplest way is to separate the string and the variable with a comma. The print() function automatically adds a space between each item.

.. code-block:: python

   name = "Alice"
   print("Hello, ", name)

**Output:**

.. code-block:: text
   :class: literal-block

   Hello, Alice

**2. Using f-strings (Formatted String Literals)**

   **F-strings** are the modern, recommended way to format strings in Python 3.6 and later. You prefix the string with an f and place the variable name inside curly braces {}. This is both clean and powerful.

**The .format() Method**

.. code-block:: python

   name = "Bob"
   age = 25
   print(f"My name is {name} and I am {age} years old.")

**Output:**

.. code-block:: text
   :class: literal-block

   My name is Bob and I am 25 years old.

**You can even perform simple expressions inside the curly braces.**

.. code-block:: python

   price = 19.99
   quantity = 3
   print(f"Total cost: ${price * quantity:.2f}")

**Output:**

.. code-block:: text
   :class: literal-block

   Total cost: $59.97

Here, ``:.2f`` is a format specifier that rounds the result to two decimal places.

**The** ``.format()`` **Method**

The ``.format()`` method is an older but still common way to format strings. You use curly braces ``{}`` as placeholders within the string and then call ``.format()`` on the string, passing the variables as arguments.

.. code-block:: python

   city = "New York"
   temp = 72
   print("The temperature in {} is {} degrees.".format(city, temp))

**Output:**

.. code-block:: text
   :class: literal-block

   The temperature in New York is 72 degrees.

**String Concatenation (+)**



