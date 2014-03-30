```SQL
CREATE TABLE json_rpc
(
  method text NOT NULL, -- название метода API (название функции, другими словами)
  sql_queries text[] NOT NULL,
  arg_nums integer[] NOT NULL, -- количество аргументов в SQL-запросе
  set_username boolean NOT NULL, -- устанавливать в переменные окружения (их названия указанны в конфиге) то, что передано в качестве аутентификационной информации через HTTP-соединение
  need_cache boolean NOT NULL, -- кэшировать данные ответа на этот метод (включая ошибки)
  read_only boolean NOT NULL, -- метод не изменяет данные в БД?
  reset_caches text[], -- список названий сигналов для сброса кэшей, вырабатываемых при вызове метода
  reset_by text[], -- список названий сигналов, сбрасывающих кэш данных этого метода
  commentary text,
  CONSTRAINT json_rpc_pkey PRIMARY KEY (method)
)
WITH (
  OIDS=FALSE
);
ALTER TABLE json_rpc
  OWNER TO "rpc-proxy";
COMMENT ON COLUMN json_rpc.method IS 'название метода API (название функции, другими словами)';
COMMENT ON COLUMN json_rpc.arg_nums IS 'количество аргументов в SQL-запросе';
COMMENT ON COLUMN json_rpc.set_username IS 'устанавливать в переменные окружения (их названия указанны в конфиге) то, что передано в качестве аутентификационной информации через HTTP-соединение';
COMMENT ON COLUMN json_rpc.need_cache IS 'кэшировать данные ответа на этот метод (включая ошибки)';
COMMENT ON COLUMN json_rpc.read_only IS 'метод не изменяет данные в БД?';
COMMENT ON COLUMN json_rpc.reset_caches IS 'список названий сигналов для сброса кэшей, вырабатываемых при вызове метода';
COMMENT ON COLUMN json_rpc.reset_by IS 'список названий сигналов, сбрасывающих кэш данных этого метода';
```