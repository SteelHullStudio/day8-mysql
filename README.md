# d8-mysql

MariaDB and MySQL for 7 Days to Die servers that run [Day8](https://day8.steelhullstudio.nl/): asynchronous queries and prepared statements from Lua, for any resource that needs a database.

**More about it:** https://day8.steelhullstudio.nl/resources/r/2-d8-mysql

**Download:** [GitHub](https://github.com/SteelHullStudio/day8-mysql) (Code, then Download ZIP). Install: copy `resources/d8-mysql` into your server's `resources/` folder and follow [Server setup](#server-setup); it sets no minimum Day8Core, use the current stable one. Questions, bugs and ideas: [issues](https://github.com/SteelHullStudio/day8-mysql/issues) or the [Day8 forum](https://day8.steelhullstudio.nl/forum/).

Standalone asynchronous MariaDB / MySQL database resource for Day8.
Keeps **Day8Core** 100% database-agnostic and separate from **ORP** or any other framework.

## Usage in any resource (ORP, custom jobs, etc.)

Add `dependencies { 'd8-mysql' }` to your `resource.lua`, then call its exports:

```lua
local MySQL = exports['d8-mysql']

MySQL:ready(function()
    MySQL:query('SELECT id, cash FROM players WHERE steam = ?', { steamId }, function(rows, err)
        if err then print('SQL error:', err) return end
        print('Found rows:', #rows)
    end)

    MySQL:single('SELECT cash FROM players WHERE steam = @steam', { steam = steamId }, function(row)
        if row then print('Cash:', row.cash) end
    end)

    MySQL:scalar('SELECT COUNT(*) FROM players', function(total)
        print('Total players:', total)
    end)

    MySQL:insert('INSERT INTO players (steam, cash) VALUES (?, ?)', { steamId, 500 }, function(insertId)
        print('Created player id:', insertId)
    end)

    MySQL:update('UPDATE players SET cash = cash + ? WHERE steam = ?', { 100, steamId }, function(affected)
        print('Updated rows:', affected)
    end)

    MySQL:transaction({
        { query = 'UPDATE players SET cash = cash - ? WHERE steam = ?', values = { 100, fromSteam } },
        { query = 'UPDATE players SET cash = cash + ? WHERE steam = ?', values = { 100, toSteam } },
    }, function(ok, err)
        print('Transfer ok:', ok, err)
    end)
end)
```

## Server setup

The resource talks to a small program next to your database, the bridge. It is one Python file, `bridge/d8_mysql_bridge.py`, and it only runs prepared statements.

1. **Make a database with a user of its own.** In MariaDB or MySQL:
   ```sql
   CREATE DATABASE day8 CHARACTER SET utf8mb4;
   CREATE USER 'day8'@'127.0.0.1' IDENTIFIED BY 'a long password';
   GRANT ALL PRIVILEGES ON day8.* TO 'day8'@'127.0.0.1';
   ```
2. **Install Python 3 with PyMySQL**: `apt install python3-pymysql` on Debian and Ubuntu, `dnf install python3-PyMySQL` on Fedora, or `pip install pymysql`.
3. **Start the bridge** on the computer where the database runs:
   ```bash
   D8_MYSQL_USER=day8 D8_MYSQL_PASSWORD='a long password' D8_MYSQL_DATABASE=day8 \
   D8_BRIDGE_TOKEN='another long password' python3 bridge/d8_mysql_bridge.py
   ```
   It prints `[d8-mysql-bridge] listening on http://127.0.0.1:3307`. To see whether it reaches the database:
   ```bash
   curl -H 'Authorization: Bearer another long password' http://127.0.0.1:3307/health
   ```
   The answer is `{"ok":true}`, or the reason why not.
4. **Let resources call it.** In `day8.cfg`, add the bridge's address to the hosts that are there already:
   ```cfg
   day8_httpAllow "127.0.0.1, day8.steelhullstudio.nl"
   ```
5. **Give the resource the same token.** In `day8.secrets.cfg`, next to `day8.cfg`:
   ```cfg
   d8-mysql.Token "another long password"
   ```
6. **Start the resource**: `ensure d8-mysql` in `resources/resources.cfg`, above the resources that need it.

### Settings of the bridge

| Variable | Default | What it is |
|---|---|---|
| `D8_MYSQL_USER`, `D8_MYSQL_PASSWORD`, `D8_MYSQL_DATABASE` | none, required | The user and database from step 1 |
| `D8_MYSQL_HOST`, `D8_MYSQL_PORT` | `127.0.0.1`, `3306` | Where the database is |
| `D8_BRIDGE_BIND`, `D8_BRIDGE_PORT` | `127.0.0.1`, `3307` | Where the bridge listens |
| `D8_BRIDGE_TOKEN` | empty | The token the resource has to send. Always set one |

### Keep it running

`bridge/d8-mysql-bridge.service` is a systemd service for it. Copy this repository to `/opt/day8-mysql`, put the variables in `/etc/day8/d8-mysql-bridge.env` (one `NAME=value` per line, readable by root only), copy the service file to `/etc/systemd/system/` and run `systemctl enable --now d8-mysql-bridge`.

### Your game server runs in a container (Pterodactyl, Docker)

Inside a container `127.0.0.1` is the container itself. Let the bridge listen on the host's address in the container network, `172.18.0.1` with Pterodactyl, and use that address everywhere:

- `D8_BRIDGE_BIND=172.18.0.1` for the bridge;
- `day8_httpAllow "172.18.0.1, day8.steelhullstudio.nl"` in `day8.cfg`;
- `d8-mysql.Endpoint "http://172.18.0.1:3307"` in `day8.cfg`.

Never let the bridge listen on an address that can be reached from the internet: the token travels without encryption.

### Settings of the resource

In `resources/d8-mysql/config.lua`, or as `d8-mysql.<name>` in `day8.cfg`: `Endpoint` (`http://127.0.0.1:3307`), `Token`, `SlowQueryMs` (200; a slower query gets a line in the server's console) and `Debug` (false).
