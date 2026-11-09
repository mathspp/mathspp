---
date: 09-11-2026 17:03
metadata:
    author: Rodrigo Girão Serrão
    description: "See how to use the descriptor protocol to implement the decorator 'property' in pure Python."
    og:image: "https://mathspp.com/insider/archive/implementing-property-in-python/thumbnail.webp"
    twitter:image: "https://mathspp.com/insider/archive/implementing-property-in-python/thumbnail.webp"
title: "Implementing property in Python"

process:
  twig: true
cache_enable: false
---

# 🐍🚀 Implementing property in Python

 > This is a past issue of the [mathspp insider 🐍🚀](/insider) newsletter. [Subscribe to the mathspp insider 🐍🚀](/insider) to get weekly Python deep dives like this one on your inbox!

## Uses for descriptors

Over the past few weeks, you learned about [descriptors](https://mathspp.com/blog/pydonts/describing-descriptors).

[Last week you saw how descriptors](https://mathspp.com/insider/archive/inner-workings-of-methods) are the black magic that turns functions into methods.

And it's descriptors that are responsible for automatically plugging the argument `self` into every single method call.

Today you'll learn about another use case for descriptors:

It is by using descriptors that you can implement the built-in `property`.

In fact, the built-in `property` is “just” a more convenient way of using descriptors in day-to-day coding.

## Quick recap of properties

[If you don't know the built-in `property`](https://mathspp.com/blog/pydonts/properties), it's a decorator you use to turn methods into attributes.

For example, in the snippet below you define the class `Person` with a method called `age`, but then you use `age` as an attribute:

```py
class Person:
    def __init__(self, name, birth_year):
        self.name = name
        self.birth_year = birth_year

    @property
    def age(self):
        print("Inside Person.age!")
        return 2026 - self.birth_year  # Simplification

john = Person("John", 1984)
print(john.age)  # Inside Person.age!; 42
```

## The getter of a property

Now you'll implement a decorator `prop` that can replace the built-in `property` in the snippet above.

You're going to leverage the descriptor protocol, so the decorator `prop` is actually a class:

```py
class prop:
    ...
```

Now, the class will be used as a decorator:

```py
class Person:
    ...

    @prop
    def age(self): ...
```

Using `prop` as a decorator is equivalent to the following assignment:

```py
class Person:
    ...

    def age(self): ...
    age = prop(age)
```

This shows that using `prop` as a decorator will call `prop.__init__`, so that's what you start by defining:

```py
class prop:
    def __init__(self, getter_func):
        print("Inside prop.__init__")
        print(getter_func)
        self.getter_func = getter_func
```

With the method `prop.__init__` down, you can try using the decorator:

```py
class Person:
    @prop
    def age(self):
        return 2026 - self.birth_year
```

Just by defining the incomplete class `Person` as seen above, you already get some interesting output:

```py
Inside prop.__init__
<function Person.age at 0x106ad26c0>
```

## Computing the attribute

Now, you want to be able to access `age` and get the computed age.
For now, you get the instance of `prop` back:

```py
class Person:
    def __init__(self, name, birth_year):
        self.name = name
        self.birth_year = birth_year

    @prop  # <--
    def age(self):
        print("Inside Person.age!")
        return 2026 - self.birth_year  # Simplification

john = Person("John", 1984)
print(john.age)  # <__main__.prop object at 0x106a69d10>
```

What's the problem?

The problem is that you're not using the descriptor protocol.

By making `prop` a descriptor, you can turn the attribute access into a method call:

You do that by defining the dunder method `__get__`:

```py
class prop:
    def __init__(self, getter_func):
        self.getter_func = getter_func

    def __get__(self, obj, cls):
        print("Inside prop.__get__!")
        return self.getter_func(obj)
```

The snippet above adds `__get__` and removed the prints from `__init__`, but that's because I'm sending this over email.

As you go through the code snippets and run things for yourself, I encourage you to add calls to `print` everywhere.

This helps trace through the code.

## Putting everything together

Now that you have `__get__`, you're in a position to access the attribute and trigger the method call.

The implementation of `Person` and its usage of `prop` doesn't need to change:

```py
class Person:
    def __init__(self, name, birth_year):
        self.name = name
        self.birth_year = birth_year

    @prop  # <--
    def age(self):
        print("Inside Person.age!")
        return 2026 - self.birth_year  # Simplification

john = Person("John", 1984)
print(john.age)  # Inside Person.age!; 42
```

(Just make sure you redefine `Person` after redefining `prop` if you're in the REPL.)

And voilá, you have reimplemented `property`!

Or, at least, a small part of it.

## Can you implement the setter?

The built-in `property` can also be used for setters, as demonstrated below:

```py
class Person:
    def __init__(self, name, birth_year):
        self.name = name
        self.birth_year = birth_year

    @property
    def age(self):
        return 2026 - self.birth_year  # Simplification

    #    vvvvvv
    @age.setter
    def age(self, new_age):
        birth_year = 2026 - new_age
        if birth_year < 1900 or birth_year > 2026:
            raise ValueError("Go drunk, you're home!")
        self.birth_year = birth_year

john = Person("John", 1984)
john.age = 160
# ValueError
```

Can you extend `prop` to implement the setter functionality?

Take a stab at the code and then send it to me.

I'll review your code and send my review to you.

## Enjoyed reading? 🐍🚀

Get a Python deep dive 🐍🚀 every Monday by dropping your best email address below:

{% include "forms/form.html.twig" with {form: forms( {route: '/insider/_hero'} ) } %}
