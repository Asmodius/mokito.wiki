# Get and Set value 

## Dot Notation

You can use the dot notation:
```python
class TestDotNotation(Document):
    scheme = {
        'foo':{
            'bar': [str]
        }
    }
```
then
```python
>>> doc = TestDotNotation()
>>> doc['foo.bar.1'].value = 'blah'
>>> doc.value
... {'foo': {'bar': [None, 'blah']}}
```
