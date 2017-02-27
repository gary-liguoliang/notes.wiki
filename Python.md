## String

**index**
```python
>>> s = 'info@email.com'
>>> s.index('o')
3
>>> s.rindex('o')
12

    try:
        print s.index('yahoo')
    except ValueError as e:
        print 'cannot find the value: %s' % e

```

**adjust**
```python
>>> s = 'info@email.com'
>>> s.ljust(20, '.')
'info@email.com......'
```

**datetime**
```python
>>> datetime.datetime.now().strftime('%Y%m%d_%H%M%S')
'20161106_172316'
>>> t1 = datetime.datetime.strptime('11/28/2016', "%m/%d/%Y")
datetime.datetime(2016, 11, 28, 0, 0)

>> diff = datetime.datetime.now() = t1
>> diff.days
22 
```
[python datetime format](https://docs.python.org/2/library/datetime.html#strftime-and-strptime-behavior)
[timedelta](https://docs.python.org/2/library/datetime.html#timedelta-objects)
## File Operation
**Get the path of current python file**
```python
    os.path.realpath(__file__)
```

**get folder path**

```python
    f = '/tmp/test/web/conf.xml'
    print os.path.dirname(f) #/tmp/test/web
```

**get folder name**
```python
    f = '/tmp/test/web/conf.xml'
    print os.path.dirname(f).split('/')[-1]  # web
```

**for each file**
```python
for root, dirs, files in os.walk(d1):
        for n in files:
            print os.path.join(root, n)
```

**find all pdf files**
```python
    for root, dirs, files in os.walk(d1):
        for f in files:
            if f.endswith(".pdf"):
                 print(os.path.join(root, f))
```

**reading / writing**
```python
def get_email_list(email_file):
    try:
        with open(email_file) as f:
            lines = f.read().splitlines()
        return lines
    except Exception:
        return list()

def add_to_processed_list(email):
    with open('email_list_processed.txt', "a") as f2:
        f2.write("%s\n" % email)
```

**last modified datetime**
```python
last_modified_on = datetime.datetime.fromtimestamp(os.path.getmtime(f))
```

## Collections

### map/dict
```python
users = {'sid1': 'UserA', 'sid2': 'user2'}
for k, v in users.iteritems():
    print k, v
```

### zip
```python
>>> k=['a', 'b', 'c']
>>> v=[1, 2, 3]
>>> zip(k, v)
[('a', 1), ('b', 2), ('c', 3)]
>>> dict(zip(k, v))
{'a': 1, 'c': 3, 'b': 2}
```

## XML
```python
from lxml import etree
from lxml import html


if __name__ == '__main__':
    xml = """
    <root>
        <trade>
            <amount>19999</amount>
        </trade>
    </root>
    """

    root = html.fromstring(xml)
    amount = root.xpath('//amount')
    amount[0].text = u'' + str(-1 * int(amount[0].text))

    print etree.tostring(root)

    e_trade_id = root.xpath('/element-not-exists/trade_id')
    if not len(e_trade_id):
        print 'trade_id not found!'

```

## pip
```bash
# install pip with proxy and accept certificate
pip install pywinrm --proxy http://proxy.server:80 --trusted-host pypi.python.org
```
