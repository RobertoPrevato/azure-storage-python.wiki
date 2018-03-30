The table batch is one of the parts that required many changes, to work using `asyncio` and `aiohttp`. A new class was added to have an asynchronous context manager for table batch: (TableBatchContext); however it is not necessary to use a context. Below are examples that demonstrate how a batch can be used with asynchronous methods.

For details on table batch, refer to [official documentation](https://docs.microsoft.com/en-us/rest/api/storageservices/performing-entity-group-transactions).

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