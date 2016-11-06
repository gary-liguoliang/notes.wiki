## String

### adjust
```python
>>> s
'info@email.com'
>>> s.ljust(20, '.')
'info@email.com......'
```

## File Operation
Get the path of current python file:
```python
    os.path.realpath(__file__)
```

get folder path:

```python
    f = '/tmp/test/web/conf.xml'
    print os.path.dirname(f) #/tmp/test/web
```

get folder name:
```python
    f = '/tmp/test/web/conf.xml'
    print os.path.dirname(f).split('/')[-1]  #web
```

for each file:
```python
for root, dirs, files in os.walk(d1):
        for n in files:
            print os.path.join(root, n)
```

find all pdf files:
```python
    for root, dirs, files in os.walk(d1):
        for f in files:
            if f.endswith(".pdf"):
                 print(os.path.join(root, f))
```

### reading / writing 

