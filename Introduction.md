Slides: 
https://docs.google.com/a/kanghealth.io/presentation/d/1Olybm12kvVzeBjWCqGMRlJ3MqRrpwYwFLMIDk3szL78/edit?usp=sharing

For the past few months I've been working at Kang on a library for Python called fptools. Recently it has been open-sourced so I thought it can be fun to introduce you to what fptools is, what it's goals and what stands behind it.

FP Tools is a utility library of commonly used **functions** for Python. The great majority of them used for **safe composable data transformation**.

#### Data Transformation

According to techopedia:
> Data transformation is the process of converting data or information from one format to another, usually from the format of a source system into the required format of a new destination system.

In my work I find a lot of problems requiring data transformation. Usually to forms I can describe in more high level terms for example the Python has a build in function called filter that allows me to pick items from any iterable (an object that I can go through it's items like a list or tuple) according to a predicate function:

```python
employees = ['Lior', 'Ilan', 'Gal', 'Quang', 'Lilac']
list(filter(lambda name: name[0] == 'L', employees))
```

This is somewhat more elegant than:

```python
employees = ['Lior', 'Ilan', 'Gal', 'Quang', 'Lilac']
result = []
for name in employees:
  if name[0] == 'L':
    result.append(name)
```

So in addition to the many great functions python provides by default in the `itertools`, `functools` and `operator` modules I wanted to provide more functions share the Pythonic state of my mind.

#### Safe

fptools's functions work immutably meaning they would never change the original data (i.e modify a given list) this is important for working with multiple threads to avoid locking state between them and when multiple components of your code work on the same source data.

Here is an example of a mutable action in Python:

```python
numbers = [1, 2, 3]
for index, number in enumerate(numbers)
  numbers[index] = number * 2
```

And immutable action:
```python
[number * 2 for number in numbers]
```

If you're code depends on numbers in more than one thread you would have a problem with the mutable code as the threads will try to read and write to the same place in the memory.

#### Composable

According to Wikipedia:

> Composability is a system design principle that deals with the inter-relationships of components. A highly composable system provides components that can be selected and assembled in various combinations to satisfy specific user requirements.

In fptools that means you can **combine** different functions at ease using a concept called currying.

A curried function is a function that when not given all of the expected parameters will return a new function that expects the missing parameters.

For example:

```python
@curry
def sum(a, b):
  return a + b

sum(1, 2) == 3
sum(1)(2) == 3
sum(1) // >> partial function
```

Curried functions come handy when provided as callbacks to other functions for example:

```python
employees = ['Lior', 'Ilan', 'Gal', 'Quang', 'Lilac']

@curry
def match_first_char(char, string):
  return string[0] == char

list(filter(match_first_char('L'), employees))
```

### Types

The fptools library is organized by **types**. Even though Python is a dynamic language it defines basic types which are used to describe object that share functionalities.

 - Iterable is used to describe an object we can iterate through it's items most known iterables are list and tuples and the most common use of this feature of them is a `for..in` loop on them.

 - Callable is an object that we can call with arguments. Functions, Lambdas and Classes are callables.

 - Collection is a higher level term used to describe any object that has items (dictionary and iterable are subtypes of it).

By using types I find it easy to gather related functions in fptools and to reason about them.


### Performance

We try to make fptools as performant as possible yet readable and maintainable. In the future we might go further and optimize some of the functions using C but for now if you're using it correctly it should be as good as writing regular python code with the promise it might be better than vanilla python in the future.

One aspect of writing performant utility functions are iterators. In Python you can describe complex data mutations and to execute item by item instead of on all the items for each step. fptools leverages this feature and by default all the iterable data transformations are returned as iterators instead of lists or tuples.

### Inspiration

fptools is heavily inspired by Lodash, a JavaScript library with has almost 28,000 stars on GitHub and more specifically from it's newer flavour lodash/fp but it's not an exact translation but an adapted version suited for Python and more important to the specific needs of our projects at Kang. Already we have several uniq functions that where designed from a need of ours.

### Example

```python
users = [
  {
    'name': 'Dan Abramov',
    'profile': {
      'gender': 'male'
    },
    'interviews': [
      {
        'chief_complaint': 15,
      }
    ]
  },
  {
    'name': 'Dana Abramov',
    'profile': {
      'gender': 'female'
    },
    'interviews': [
      {
        'chief_complaint': 49,
      },
      {
        'chief_complaint': 32,
      }
    ]
  },
  {
    'name': 'DanDan Abramov',
    'profile': {
      'gender': 'male'
    },
    'interviews': [
      {
        'chief_complaint': 15,
      }
    ]
  },
  {
    'name': 'Daniel Abramov',
    'profile': {
      'gender': 'female'
    },
    'interviews': [
      {
        'chief_complaint': 32,
      },
      {
        'chief_complaint': 15,
      }
    ]
  }
]

from fptools.iterable import group_by, flatten
from fptools.collection import getitem
from fptools.dictionary import map_values

users_by_gender = group_by(getitem(['profile', 'gender']), users)

def get_chief_complaints(user):
  return map(getitem('chief_complaint'), user['interviews'])

def map_users_to_chief_complaints(users):
  users_chief_complaints = map(get_chief_complaints, user)
  return flatten(users_chief_complaints)

chief_complaints_by_gender = map_values(map_users_to_chief_complaints, users_by_gender)

for gender, chief_complaints in  chief_complaints_by_gender.items():
  print(gender + 's tend to report to have:')
  for chief_complaint in chief_complaints:
    print(chief_complaint)
```

### Wrapping Up

fptools is a Python library that makes it easy to do complex data mutations using Pythonic short syntax that scale well and it's now available as an open library at GitHub under the kang-health organistation. 
