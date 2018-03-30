## Example with async context manager:
```python
# import:
from azure.storage.table import (
    Entity,
    TableService,
    TableBatchContext
)
```

```python
        # NB: self.client is an instance of TableService (it is a client!)
        async with TableBatchContext(self.client, self.accounts_table) as batch:
            batch.insert_entity(entity)
            batch.insert_entity(email_entity)
```

## Example without using context manager:
```python
# import:
from azure.storage.table import (
    Entity,
    TableService
)
```

```python
        # NB: self.client is an instance of TableService (it is a client!)
        batch = self.client.get_batch()
        batch.insert_entity(entity)
        batch.insert_entity(email_entity)
        await self.client.commit_batch(self.accounts_table, batch)
```