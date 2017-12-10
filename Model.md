# The Model

Models and documents have a schema, but the model can't support itself in the MongoDB.
Usually the model is used to describe separate duplicate entities.

```python
DB = motor.motor_tornado.MotorClient('mongodb://127.0.0.1:27017').test
 
 
class Name(Model):
    scheme = {
        'first': str,
        'last': str
    }
 
 
class Client(Document):
    __database__ = DB
    __collection__ = 'clients'
    scheme = {
        'name': Name,
        'mail': str
    }
 
 
class Manager(Document):
    __database__ = DB
    __collection__ = 'managers'
    scheme = {
        'name': Name,
        'login': str
    }
```
In the document instance, a field described as model's look like nested dictionary.
```python
>>> client = Client()
>>> client['name.first'].value = 'Alice'
>>> client['name']['first'].value
... "Alice"
```
