# Elasticsearch Quick Reference

Distributed search and analytics engine storing JSON documents inside sharded, replicated indices.

---

## 1. Core Concepts

- **Node**: A single server instance storing data and participating in cluster indexing/search.
- **Cluster**: A collection of nodes sharing the same `cluster.name`.
- **Document**: A JSON object (basic unit of data).
- **Index**: A logical collection of documents (similar to a database table).
- **Shard**: A horizontal partition of an index. Splits large indices across nodes.
- **Replication**: Fault-tolerance mechanism at the index level. A **primary shard** and its **replica shards** form a replication group. Replicas are never placed on the same node as their primary shard.

---

## 2. Cluster & Health Inspection (Kibana Dev Tools)

```http
GET /_cluster/health
GET /_cat/nodes?v
GET /_cat/indices?v
GET /_cat/shards?v
```

---

## 3. Index Management & Mappings

### Create & Delete an Index

```http
PUT /products
{
  "settings": {
    "number_of_shards": 2,
    "number_of_replicas": 2
  },
  "mappings": {
    "properties": {
      "name": { "type": "text" },
      "price": { "type": "float" },
      "in_stock": { "type": "integer" }
    }
  }
}

DELETE /products
```

### Index Alias (Zero-Downtime Reindexing)

```http
POST /_aliases
{
  "actions": [
    { "add": { "index": "products_v2", "alias": "products_live" } }
  ]
}
```

---

## 4. Document CRUD & Bulk Operations

```http
# Create / Replace document with ID 100
POST /products/_doc/100
{
  "name": "Coffee Maker",
  "price": 64,
  "in_stock": 10
}

# Retrieve document by ID
GET /products/_doc/100

# Partial update
POST /products/_update/100
{
  "doc": {
    "in_stock": 3
  }
}

# Delete document
DELETE /products/_doc/100
```

### Bulk API (`_bulk`)

```http
POST /_bulk
{ "index": { "_index": "products", "_id": "102" } }
{ "name": "Toaster", "price": 39, "in_stock": 12 }
{ "delete": { "_index": "products", "_id": "100" } }
```

---

## 5. Scripted Updates & Upsert

```http
# Decrement stock using script params
POST /products/_update/100
{
  "script": {
    "source": "ctx._source.in_stock -= params.quantity",
    "params": {
      "quantity": 4
    }
  }
}

# Conditional delete inside script
POST /products/_update/100
{
  "script": {
    "source": """
      if (ctx._source.in_stock <= 1) {
        ctx.op = 'delete';
      }
      ctx._source.in_stock--;
    """
  }
}

# Upsert: update if exists, otherwise insert the upsert payload
POST /products/_update/101
{
  "script": {
    "source": "ctx._source.in_stock++"
  },
  "upsert": {
    "name": "Blender",
    "price": 399,
    "in_stock": 5
  }
}
```

---

## 6. Search (Query DSL)

```http
GET /products/_search
{
  "query": {
    "bool": {
      "must": [
        { "match": { "name": "coffee" } }
      ],
      "filter": [
        { "range": { "price": { "lte": 100 } } }
      ]
    }
  }
}
```
