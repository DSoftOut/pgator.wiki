### SQL to JSON-RPC translate table for tests
| method    | sql_query      | arg_num | set_username | need_cache | reset_caches | reset_by |
| :---:     | :---:          | :----:  | :---:        | :---:      | ---          | ---                      | 
| substract | void           | 2       | false        | true       | [sigDrop, sigSafe, sigTrusted, sigPure] |[sigDrop, sigUnsafe] |