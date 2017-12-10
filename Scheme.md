# The Scheme

The `scheme` is a simple dict which defines the document's schema. 

## Field types

Field types are simple python type. By default, Mokito allow the following 
types:
* None # Untyped field
* bool 
* int 
* float
* str
* list
* tuple
* dict
* datetime.datetime
* bson.ObjectId
* mokito.Model
* mokito.Document

## Untyped field

Sometime you don't want to specify a type for a field. In order to allow a
field to have any of the authorized types, just set the field to None into the
scheme:
```python
class MyDoc(Document):
    scheme = {
        'foo': str,
        'bar': None
    }
```
In this example, `bar` can be of any types as described above except a 
mokito.Model and mokito.Document.

## Simple fields
When you set a field defined as bool, int, float or str the value will be 
automatically converted to the specified type:
```python
>>> doc = MyDoc()
>>> doc['foo'].value = 123
>>> doc['foo'].value
... "123"
```

## Nested Structure

MongoDB allows documents to include nested structures using lists and dicts.
You can also use the structure dict to specify these nested structures as
well.

### Dict

Python's dict syntax `{}` is used for describing nested structure:
```python
class Author(Document):
    scheme = {
        'name':{
            'first': str,
            'last': str
        }
    }
```
If you want to a nested dict with no key validation, you must use the dict type
keyword instead:
```python
class Person(Document):
    scheme = {
        'biography': dict
    }
```
If you do not specify a nested structure, you can add any keys and any values:
```python
>>> bob = Person()
>>> bob['biography']['foo'].value = 'bar'
>>> bob['biography.foo'].value
... 'bar'
```

### List

The basic way to use a list is with no validation of its contents:
```python
'tags': list
```
In this example, the `tags` value must be a list but the contents of 
`tags` can be anything.
To convert the contents of a list, you use Python's list syntax `[]` instead:
```python
'tags': [str]
```
You can also validate an array of complex objects by using a dict:
```python
'tags': [
    {
        'name': str,
        'count': int
    }
]
```

### Tuple

If you need a structured list with a fixed number of items, you can use tuple
to describe it:
```python
class MyDoc(Document):
    scheme = {
        'book': (int, str, float)
    }
```
then
```python
>>> mydoc = MyDoc()
>>> mydoc['book'].value
... [None, None, None]
>>> mydoc['book.0'].value = 123
>>> mydoc['book.2'].value = 456
>>> mydoc['book'].value
... [123, None, 456.0]
```

## mokito.Model
Sometimes you want the same nested structure in different classes.
```python
class Client(Document):
    scheme = {
        'name': {
            'first': str,
            'last': str
        },
        'mail': str
    }
 
 
class Manager(Document):
    scheme = {
        'name': {
            'first': str,
            'last': str
        },
        'login': str
    }
```
You can duplicate fields be declared as Model:
```python
class Name(Model):
    scheme = {
        'first': str,
        'last': str
    }
 
 
class Client(Document):
    scheme = {
        'name': Name,
        'mail': str
    }
 
 
class Manager(Document):
    scheme = {
        'name': Name,
        'login': str
    }
```
Both of these variants are equivalent.
For more information, see [Model](Model).

## mokito.Document
Mokito has optional support for MongoDB's dbref features.
First let's create a simple author:
```python
class Author(Document):
    scheme = {
        'name': str
    }
    
author = Author({'name': 'Alice'})
yield author.save()
```

Now, let's create a Post which have a reference to Author:

```python  
class Post(Document):
    scheme = {
        'post': str,
        'author': Author
    }
    
post = Post({'post': 'foo', 'author': author})
yield post.save()
```
You can change the values of the field in author reference
```python
post['author.name'] = 'Bob'
```
The changes will be written to the MongoDB only after you save the author
```python
yield post['author'].save()
```
For more information, see [Document](Document).