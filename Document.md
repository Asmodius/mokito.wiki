# The Document

Documents are the basic building blocks of MongoKit. They define the schema
of each document.

## Document Class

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
The `__database__` field defining the connection to MongoDB. This field is inherited by all children:
```python
import motor
import mokito
 
MONGO_URI = 'mongodb://127.0.0.1:27017'
MONGO_DB = 'foo'
 
 
class A(mokito.Document):
    __database__ = motor.motor_tornado.MotorClient(MONGO_URI)[MONGO_DB]
 
 
class B(A):
    pass
 
 
class C(B):
    scheme = {
        ...
    }
```
For more information, see
[Motor Tornado Client](https://motor.readthedocs.io/en/stable/api-tornado/motor_client.html) or
[Motor AsyncIO Client](https://motor.readthedocs.io/en/stable/api-asyncio/asyncio_motor_client.html).
 
The `__collection__` field defining the collection name in MongoDB. If this
field not defined, Mokito get collection name from class name. 

The `scheme` is simply a dictionary with python type. In this example, `mail`,
`name.first`, `name.last` must be a string and `age` must be an int.
For more information, see [scheme](Scheme)
