# hxml
hxml is a simple xml parser for Python 3.12<br/>

## Examples
```xml
<!-- test.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<test_xml>
    <name>Test XML</name>
    <test>
        <a>as</a>
        <b>you</b>
        <c>see</c>
        <d>it</d>
        <e>works!</e>
    </test>
</test_xml>
```
```py
# main.py
from hxml import XML

xml = XML("test.xml").get_root_item("test_xml")

print(xml) # output: {'name': 'Test XML', 'test': {'a': 'as', 'b': 'you', 'c': 'see', 'd': 'it', 'e': 'works!'}}
```
