# Lists
|   column name   | data type |          details          |
|:---------------:|:---------:|:-------------------------:|
| id              | integer   | not null                  |
| title           | string    | not null, indexed, unique |
| color           | string    | not null.   |

# Tasks
| column name | data type |      details      |
|:-----------:|:---------:|:-----------------:|
| id          | integer   | not null          |
| Title       | string    | not null          |
| Description | string    | not null          |
| Status      | boolean   | not null          |

# Comments
| column name | data type |      details      |
|:-----------:|:---------:|:-----------------:|
| id          | integer   | not null          |
| Text        | string    | not null          |