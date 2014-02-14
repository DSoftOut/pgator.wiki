### SQL to JSON-RPC translate table for tests
| method    | sql_query      | arg_num | set_username | need_cache | reset_caches     | reset_by     |
| :---:     | :---:          | :----:  | :---:        | :---:      | ---              | ---          | 
| substract | void           | 2       | false        | true       | drop, safe, pure | drop, unsafe |
| multiply  | void           | 2       | false        | false      |                  |              |
| divide    | void           | 2       | true         | true       | trusted, infinity| drop, unsafe |
| isNewby   | strQuery       | 1       | true         | false      |                  |              | 