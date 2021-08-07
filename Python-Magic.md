Make intermediate dict branches

``` python
dict0 = {}

# This raises:
# dict0['key1']['key2'] = 'PATH AUTOGEN!'

# This doesn't! Also will protects existing data from being overwriten:
dict0['key1']['key2'] = dict0.setdefault('key1',{}).get('key2', 'PATH AUTOGEN!')
```