### SQL to JSON-RPC translate table for tests (under development)
| method    | sql_queries      | arg_num | set_username | need_cache | reset_caches     | reset_by     |commentary|
| :---:     | :---:          | :----:  | :---:        | :---:      | :---:            | :---:        |:---:|
| subtract  | {foo}            | 2       | false        | true       | {drop, safe, pure} | {drop, unsafe} |     |
| multiply  | {bar}            | 2       | false        | false      |                  |              |     |
| divide    | {baz}            | 2       | true         | true       | {trusted, infinity}| {drop, unsafe} |     |
| isNewby   | {quux}           | 1       | true         | false      |                  |              |     |