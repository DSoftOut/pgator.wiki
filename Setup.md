1. Compile at release mode.
2. Generate config (if necessary) `rpc-sql-proxy --genConfig=rpc-sql-proxy.conf`
3. Edit config
4. Run program `rpc-sql-proxy --daemon` or just `./rpc-sql-proxy` (run in terminal mode)
5. For restart use `kill -SIGHUP <pid>`
6. Stop the program with `kill <pid>`

## Configs
If not recognized option `--configDir` and `--configName` on linux program tries to load `rpc-sql-proxy.conf` from `~/.config/rpc-sql-proxy/rpc-sql-proxy.conf` (if failed tries from `/etc/rpc-sql-proxy.conf`), on windows `./rpc-sql-proxy.conf'.

You can manually set config file with `rpc-sql-proxy --configName=<config name> --configDir=<config dir>`

## Logs
On linux default logs directroy is `/var/log/rpc-sql-proxy`, on windows `./logs`.

By default vibe log is `http.txt` (see config). It contains vibe output.

Program also create `rpc-sql-proxy.log` in log directory. It contains start/stop information. You can manually set it location with `--logName=<name> --logDir=<dir>`