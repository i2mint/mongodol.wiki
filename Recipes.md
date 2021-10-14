
# Data peeks

## Print db and collection names of local mongo instances

```python
import mongodol as m

for db_name in m.MongoClientReader():
    print(f"{db_name}:\n\t{', '.join((m.MongoDbReader(db_name)))}\n")

# admin:
# 	system.version
# 
# config:
# 	system.sessions
# 
# local:
# 	startup_log
# 
# mongodol:
# 	mongodol_test, test, bdfl, number, feature_cube, tmp
# 
# ...
```

## Print db and collection names with number of docs of each

```python
import mongodol as m

client = m.MongoClientReader()
for db_name in client:
    db = client[db_name]
    collections_with_size = [f"{collection_name} ({len(db[collection_name])})" for collection_name in db]
    print(f"{db_name}:\n\t{', '.join(collections_with_size)}\n")

# admin:
# 	system.version (1)
# 
# config:
# 	system.sessions (45)
# 
# local:
# 	startup_log (40)
# 
# mongodol:
# 	mongodol_test (1), test (0), bdfl (33), number (5), feature_cube (7), tmp (0)
# 
# ...
```


