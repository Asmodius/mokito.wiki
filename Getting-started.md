# Getting started with Mokito

Mokito is an asynchronous toolkit for working with ``mongodb`` inside a
``tornado`` app, like ``mongokit``.

In this example, we will create a simple Mokito document definition and use it
to create new instances of that document.

## Defining a Document

Start by defining the Document:
```python
import motor
import mokito
 
MONGO_URI = 'mongodb://127.0.0.1:27017'
MONGO_DB = 'foo'
 
 
class Author(mokito.Document):
    __database__ = motor.motor_tornado.MotorClient(MONGO_URI)[MONGO_DB]
    __collection__ = 'author'
 
    scheme = {
        'age': int,
        'mail': str,
        'name':{
            'first': str,
            'last': str
        }
    }
```
The `structure` is simply a dictionary with python type. In this example,
`mail`, `name.first`, `name.last` must be a string and `age` must be an int.
For more information, see [scheme](Scheme).

## `__database__`
The `__database__` field defining the connection to MongoDB.
For more information, see
[Motor Tornado Client](https://motor.readthedocs.io/en/stable/api-tornado/motor_client.html) or
[Motor AsyncIO Client](https://motor.readthedocs.io/en/stable/api-asyncio/asyncio_motor_client.html).

## `__collection__`  
The `__collection__` field defining the collection name. If this field not
defined, Mokito get collection name from class name. 

## Creating the new Document
```python
>>> author = Author()
>>> saved = yield author.save()
>>> print(saved)
... True
```
All fields in the new document will be equal to `None`

## Querying the Database

Once you've got data in the database, you can quickly retrieve all authors at once:
```python
authors = await Author.find().all()
```
or separately:
```python
async for author in Author.find():
    print(author)
```
Аlso, you can only get one author:
```python
author = yield Author.find_one()
```
For more information about `find` and `find_one` methods, see [PyMongo Find](http://api.mongodb.com/python/3.4.0/api/pymongo/collection.html#pymongo.collection.Collection.find) documentation.

## Modifying the Document

Now let's modify our Author:
```python
author['mail'].value = 'john.doe@google.com'
author['name.first'].value = 'John'
author['name']['last'].value = 'Doe'
yield author.save()
```
