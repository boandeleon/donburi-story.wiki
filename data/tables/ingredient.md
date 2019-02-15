# donburi-story schema documentation

## Table: `ingredient`

![ERD](https://github.com/boandeleon/donburi-story/blob/master/images/data/ingredient/ingredient.png)

### Description:

[$description_table_ingredient]

![alt text][ingredient.png]

### Columns:

| Column | Data type | Attributes | Default | Description |
| --- | --- | --- | --- | ---  |
| `id` | INT | PRIMARY, Auto increments, Not null |   | [$description_column_id] |
| `name` | VARCHAR(45) |  | `NULL` | [$description_column_name] |
| `description` | VARCHAR(45) |  | `NULL` | [$description_column_description] |


### Indices:

| Name | Columns | Type | Description |
| --- | --- | --- | --- |
| PRIMARY | `id` | PRIMARY | [$description_index_PRIMARY] |


