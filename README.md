> [!IMPORTANT]
> **This repository is moving to the official Pterodactyl organization: [pterodactyl/yolks](https://github.com/pterodactyl/yolks).**
>
> - **Java images have already moved.** Use `ghcr.io/pterodactyl/yolks:java_*`. The `ghcr.io/ptero-eggs/yolks:java_*` images are no longer rebuilt and do **not** include the fix for CVE-2026-114938.
> - **Other images are moving family by family.** Until a family has moved, its `ghcr.io/ptero-eggs/yolks` images stay available, but they may not be rebuilt regularly. Check [pterodactyl/yolks](https://github.com/pterodactyl/yolks) for the current tag.
> - **Eggs have moved too:** [pterodactyl/game-eggs](https://github.com/pterodactyl/game-eggs), [pterodactyl/application-eggs](https://github.com/pterodactyl/application-eggs) and [pterodactyl/generic-eggs](https://github.com/pterodactyl/generic-eggs).
> - **Already running servers keep their current image.** After you re-import an updated egg, change each server's Docker image in the panel (*Startup → Docker Image*), or use the server's admin page.
>
> Please open new issues and pull requests against the [pterodactyl](https://github.com/pterodactyl) repositories.

# Yolks

A curated collection of core images that can be used with Pterodactyl's Egg system.

Images are hosted on `ghcr.io` and exist under the `games`, `installers`, and `yolks` spaces. The following logic
is used when determining which space an image will live under:

* `games` — anything within the `games` folder in the repository. These are images built for running a specific game
or type of game.
* `installers` — anything living within the `installers` directory. These images are used by install scripts for different
Eggs within Pterodactyl, not for actually running a game server. These images are only designed to reduce installation time
and network usage by pre-installing common installation dependencies such as `curl` and `wget`.
* `yolks` — these are more generic images that allow different types of games or scripts to run. They're generally just
a specific version of software and allow different Eggs within Pterodactyl to switch out the underlying implementation. An
example of this would be something like Java or Python which are used for running bots, Minecraft servers, etc.

All of these images are available for `linux/amd64` and `linux/arm64` versions, unless otherwise specified, to use
these images on an arm system, no modification to them or the tag is needed, they should just work.

## Contributing

When adding a new version to an existing image, such as `java v42`, you'd add it within a child folder of `java`, so
`java/42/Dockerfile` for example. Please also update the correct `.github/workflows` file to ensure that this new version
is tagged correctly.

## Available Images

### [Oses](/oses)

* [alpine](/oses/alpine)
  * `ghcr.io/ptero-eggs/yolks:alpine`
* [debian_bookworm](/oses/debian_bookworm)
  * `ghcr.io/ptero-eggs/yolks:debian_bookworm`
  * `ghcr.io/ptero-eggs/yolks:debian`
* [debian_trixie](/oses/debian_trixie)
  * `ghcr.io/ptero-eggs/yolks:debian_trixie`
* [ubuntu](/oses/ubuntu_24.04)
  * `ghcr.io/ptero-eggs/yolks:ubuntu`
  * `ghcr.io/ptero-eggs/yolks:ubuntu_24.04`


### [Apps](/apps)

* [`uptimekuma`](/apps/uptimekuma)
  * `ghcr.io/ptero-eggs/yolks:apps_uptimekuma`

### [Bot](/bot)

* [`bastion`](/bot/bastion)
  * `ghcr.io/ptero-eggs/yolks:bot_bastion`
* [`parkertron`](/bot/parkertron)
  * `ghcr.io/ptero-eggs/yolks:bot_parkertron`
* [`redbot`](/bot/red)
  * `ghcr.io/ptero-eggs/yolks:bot_red`
* [`sinusbot`](/bot/sinusbot)
  * `ghcr.io/ptero-eggs/yolks:bot_sinusbot`

### [Box64](/box64)

* [`Box64`](/box64)
  * `ghcr.io/ptero-eggs/yolks:box64`

### [Bun](/bun)

* [`Bun Canary`](/bun/canary)
  * `ghcr.io/ptero-eggs/yolks:bun_canary`
* [`Bun Latest`](/bun/latest)
  * `ghcr.io/ptero-eggs/yolks:bun_latest`

### [Cassandra](/cassandra)

* [`cassandra_java8_python2`](/cassandra/cassandra_java8_python2)
  * `ghcr.io/ptero-eggs/yolks:cassandra_java8_python2`
* [`cassandra_java11_python3`](/cassandra/cassandra_java11_python3)
  * `ghcr.io/ptero-eggs/yolks:cassandra_java11_python3`

### [Dart](/dart)

* [`dart2.17`](/dart/2.17)
  * `ghcr.io/ptero-eggs/yolks:dart_2.17`
* [`dart2.18`](/dart/2.18)
  * `ghcr.io/ptero-eggs/yolks:dart_2.18`
* [`dart2.19`](/dart/2.19)
  * `ghcr.io/ptero-eggs/yolks:dart_2.19`
* [`dart3.3`](/dart/3.3)
  * `ghcr.io/ptero-eggs/yolks:dart_3.3`
* [`dart stable`](/dart/stable)
  * `ghcr.io/ptero-eggs/yolks:dart_stable`

### [dotNet](/dotnet)

* [`dotnet2.1`](/dotnet/2.1)
  * `ghcr.io/ptero-eggs/yolks:dotnet_2.1`
* [`dotnet3.1`](/dotnet/3.1)
  * `ghcr.io/ptero-eggs/yolks:dotnet_3.1`
* [`dotnet5.0`](/dotnet/5)
  * `ghcr.io/ptero-eggs/yolks:dotnet_5`
* [`dotnet6.0`](/dotnet/6)
  * `ghcr.io/ptero-eggs/yolks:dotnet_6`
* [`dotnet7.0`](/dotnet/7)
  * `ghcr.io/ptero-eggs/yolks:dotnet_7`
* [`dotnet8.0`](/dotnet/8)
  * `ghcr.io/ptero-eggs/yolks:dotnet_8`
* [`dotnet9.0`](/dotnet/9)
  * `ghcr.io/ptero-eggs/yolks:dotnet_9`
* [`dotnet10.0`](/dotnet/10)
  * `ghcr.io/ptero-eggs/yolks:dotnet_10`

### [Elixir](/elixir)

* [`elixir 1.12`](/elixir/1.12)
  * `ghcr.io/ptero-eggs/yolks:elixir_1.12`
* [`elixir 1.13`](/elixir/1.13)
  * `ghcr.io/ptero-eggs/yolks:elixir_1.13`
* [`elixir 1.14`](/elixir/1.14)
  * `ghcr.io/ptero-eggs/yolks:elixir_1.14`
* [`elixir 1.15`](/elixir/1.15)
  * `ghcr.io/ptero-eggs/yolks:elixir_1.15`
* [`elixir latest`](/elixir/latest)
  * `ghcr.io/ptero-eggs/yolks:elixir_latest`

### [Erlang](/erlang)

* [`erlang22`](/erlang/22)
  * `ghcr.io/ptero-eggs/yolks:erlang_22`
* [`erlang23`](/erlang/23)
  * `ghcr.io/ptero-eggs/yolks:erlang_23`
* [`erlang24`](/erlang/24)
  * `ghcr.io/ptero-eggs/yolks:erlang_24`
* [`erlang25`](/erlang/25)
  * `ghcr.io/ptero-eggs/yolks:erlang_25`
* [`erlang26`](/erlang/26)
  * `ghcr.io/ptero-eggs/yolks:erlang_26`
* [`erlang27`](/erlang/27)
  * `ghcr.io/ptero-eggs/yolks:erlang_27`

### [Games](/games)

* [`altv`](/games/altv)
  * `ghcr.io/ptero-eggs/games:altv`
* [`arma3`](/games/arma3)
  * `ghcr.io/ptero-eggs/games:arma3`
* [`astroneer`](/games/astroneer)
  * `ghcr.io/ptero-eggs/games:astroneer`
* [`dayz`](/games/dayz)
  * `ghcr.io/ptero-eggs/games:dayz`
* [`minetest`](/games/minetest)
  * `ghcr.io/ptero-eggs/games:minetest`  
* [`mohaa`](games/mohaa)
  * `ghcr.io/ptero-eggs/games:mohaa`  
* [`Multi Theft Auto: San Andreas`](games/mta)
  * `ghcr.io/ptero-eggs/games:mta`    
* [`samp`](/games/samp)
  * `ghcr.io/ptero-eggs/games:samp`  
* [`source`](/games/source)
  * `ghcr.io/ptero-eggs/games:source`
* [`thebattleforwesnoth`](/games/thebattleforwesnoth)
  * `ghcr.io/ptero-eggs/games:thebattleforwesnoth`
* [`valheim`](/games/valheim)
  * `ghcr.io/ptero-eggs/games:valheim`

### [Golang](/go)

* [`go1.14`](/go/1.14)
  * `ghcr.io/ptero-eggs/yolks:go_1.14`
* [`go1.15`](/go/1.15)
  * `ghcr.io/ptero-eggs/yolks:go_1.15`
* [`go1.16`](/go/1.16)
  * `ghcr.io/ptero-eggs/yolks:go_1.16`
* [`go1.17`](/go/1.17)
  * `ghcr.io/ptero-eggs/yolks:go_1.17`
* [`go1.18`](/go/1.18)
  * `ghcr.io/ptero-eggs/yolks:go_1.18`
* [`go1.19`](/go/1.19)
  * `ghcr.io/ptero-eggs/yolks:go_1.19`
* [`go1.20`](/go/1.20)
  * `ghcr.io/ptero-eggs/yolks:go_1.20`
* [`go1.21`](/go/1.21)
  * `ghcr.io/ptero-eggs/yolks:go_1.21`
* [`go1.22`](/go/1.22)
  * `ghcr.io/ptero-eggs/yolks:go_1.22`
* [`go1.23`](/go/1.23)
  * `ghcr.io/ptero-eggs/yolks:go_1.23`
* [`go1.24`](/go/1.24)
  * `ghcr.io/ptero-eggs/yolks:go_1.24`
* [`go1.25`](/go/1.25)
  * `ghcr.io/ptero-eggs/yolks:go_1.25`
  * `ghcr.io/ptero-eggs/yolks:go_latest`

### [Java](/java)

* [`java8`](/java/8)
  * `ghcr.io/ptero-eggs/yolks:java_8`
* [`java11`](/java/11)
  * `ghcr.io/ptero-eggs/yolks:java_11`
* [`java16`](/java/16)
  * `ghcr.io/ptero-eggs/yolks:java_16`
* [`java17`](/java/17)
  * `ghcr.io/ptero-eggs/yolks:java_17`
* [`java19`](/java/19)
  * `ghcr.io/ptero-eggs/yolks:java_19`
* [`java21`](/java/21)
  * `ghcr.io/ptero-eggs/yolks:java_21`
* [`java22`](/java/22)
  * `ghcr.io/ptero-eggs/yolks:java_22`
* [`java23`](/java/23)
  * `ghcr.io/ptero-eggs/yolks:java_23`
* [`java24`](/java/24)
  * `ghcr.io/ptero-eggs/yolks:java_24`
* [`java25`](/java/25)
  * `ghcr.io/ptero-eggs/yolks:java_25`

### [MariaDB](/mariadb)

* [`MariaDB 10.5`](/mariadb/10.5)
  * `ghcr.io/ptero-eggs/yolks:mariadb_10.5`
* [`MariaDB 10.6`](/mariadb/10.6)
  * `ghcr.io/ptero-eggs/yolks:mariadb_10.6`
* [`MariaDB 10.11`](/mariadb/10.11)
  * `ghcr.io/ptero-eggs/yolks:mariadb_10.11`
* [`MariaDB 11.4`](/mariadb/11.4)
  * `ghcr.io/ptero-eggs/yolks:mariadb_11.4`
* [`MariaDB 11.6`](/mariadb/11.6)
  * `ghcr.io/ptero-eggs/yolks:mariadb_11.6`
* [`MariaDB 11.8`](/mariadb/11.8)
  * `ghcr.io/ptero-eggs/yolks:mariadb_11.8`
* [`MariaDB 12.0`](/mariadb/12.0)
  * `ghcr.io/ptero-eggs/yolks:mariadb_12.0`

### [MongoDB](/mongodb)

* [`MongoDB 5`](/mongodb/5)
* `ghcr.io/ptero-eggs/yolks:mongodb_5`
* [`MongoDB 6`](/mongodb/6)
* `ghcr.io/ptero-eggs/yolks:mongodb_6`    
* [`MongoDB 7`](/mongodb/7)
* `ghcr.io/ptero-eggs/yolks:mongodb_7`
* [`MongoDB 8`](/mongodb/8)
* `ghcr.io/ptero-eggs/yolks:mongodb_8`

### [Mono](/mono)

* [`mono_latest`](/mono/latest)
  * `ghcr.io/ptero-eggs/yolks:mono_latest`

### [Nodejs](/nodejs)

* [`node12`](/nodejs/12)
  * `ghcr.io/ptero-eggs/yolks:nodejs_12`
* [`node14`](/nodejs/14)
  * `ghcr.io/ptero-eggs/yolks:nodejs_14`
* [`node16`](/nodejs/16)
  * `ghcr.io/ptero-eggs/yolks:nodejs_16`
* [`node17`](/nodejs/17)
  * `ghcr.io/ptero-eggs/yolks:nodejs_17`
* [`node18`](/nodejs/18)
  * `ghcr.io/ptero-eggs/yolks:nodejs_18`
* [`node19`](/nodejs/19)
  * `ghcr.io/ptero-eggs/yolks:nodejs_19`
* [`node20`](/nodejs/20)
  * `ghcr.io/ptero-eggs/yolks:nodejs_20`
* [`node21`](/nodejs/21)
  * `ghcr.io/ptero-eggs/yolks:nodejs_21`
* [`node22`](/nodejs/22)
  * `ghcr.io/ptero-eggs/yolks:nodejs_22`
* [`node23`](/nodejs/23)
  * `ghcr.io/ptero-eggs/yolks:nodejs_23`
* [`node24`](/nodejs/24)
  * `ghcr.io/ptero-eggs/yolks:nodejs_24`
* [`node25`](/nodejs/25)
  * `ghcr.io/ptero-eggs/yolks:nodejs_25`

### [PostgreSQL](/postgres)
  * [`Postgres 13`](/postgres/13)
    * `ghcr.io/ptero-eggs/yolks:postgres_13`
  * [`Postgres 14`](/postgres/14)
    * `ghcr.io/ptero-eggs/yolks:postgres_14`
  * [`Postgres 15`](/postgres/15)
    * `ghcr.io/ptero-eggs/yolks:postgres_15`  
  * [`Postgres 16`](/postgres/16)
    * `ghcr.io/ptero-eggs/yolks:postgres_16`
  * [`Postgres 17`](/postgres/17)
    * `ghcr.io/ptero-eggs/yolks:postgres_17`

### [Python](/python)

* [`python3.7`](/python/3.7)
  * `ghcr.io/ptero-eggs/yolks:python_3.7`
* [`python3.8`](/python/3.8)
  * `ghcr.io/ptero-eggs/yolks:python_3.8`
* [`python3.9`](/python/3.9)
  * `ghcr.io/ptero-eggs/yolks:python_3.9`
* [`python3.10`](/python/3.10)
  * `ghcr.io/ptero-eggs/yolks:python_3.10`
* [`python3.11`](/python/3.11)
  * `ghcr.io/ptero-eggs/yolks:python_3.11`
* [`python3.12`](/python/3.12)
  * `ghcr.io/ptero-eggs/yolks:python_3.12`
* [`python3.13`](/python/3.13)
  * `ghcr.io/ptero-eggs/yolks:python_3.13`
* [`python3.14`](/python/3.14)
  * `ghcr.io/ptero-eggs/yolks:python_3.14`

### [Redis](/redis)

  * [`Redis 6`](/redis/6)
    * `ghcr.io/ptero-eggs/yolks:redis_6`
  * [`Redis 7`](/redis/7)
    * `ghcr.io/ptero-eggs/yolks:redis_7`
  * [`Redis 8`](/redis/8)
    * `ghcr.io/ptero-eggs/yolks:redis_8`

### [Rust](/rust)

* [`rust1.56`](/rust/1.56)
  * `ghcr.io/ptero-eggs/yolks:rust_1.56`
* [`rust1.60`](/rust/1.60)
  * `ghcr.io/ptero-eggs/yolks:rust_1.60`
* [`rust latest`](/rust/latest)
  * `ghcr.io/ptero-eggs/yolks:rust_latest`

### [SteamCMD](/steamcmd)
* [`SteamCMD Debian lastest`](/steamcmd/debian)
  * `ghcr.io/ptero-eggs/steamcmd:debian`
* [`SteamCMD Debian Dotnet`](/steamcmd/dotnet)
  * `ghcr.io/ptero-eggs/steamcmd:dotnet`
* [`SteamCMD Proton`](/steamcmd/proton)
  * `ghcr.io/ptero-eggs/steamcmd:proton`
* [`SteamCMD Proton`](/steamcmd/proton_8)
  * `ghcr.io/ptero-eggs/steamcmd:proton_8`
* [`SteamCMD Sniper latest`](/steamcmd/sniper)
  * `ghcr.io/ptero-eggs/steamcmd:sniper`
* [`SteamCMD Ubuntu 22.04 LTS`](/steamcmd/ubuntu)
  * `ghcr.io/ptero-eggs/steamcmd:ubuntu`
* [`SteamCMD Ubuntu 24.04 LTS`](/steamcmd/ubuntu_24.04)
  * `ghcr.io/ptero-eggs/steamcmd:ubuntu_24.04`


### [Voice](/voice)
* [`Mumble`](/voice/mumble)
  * `ghcr.io/ptero-eggs/yolks:voice_mumble`
* [`TeaSpeak`](/voice/teaspeak)
  * `ghcr.io/ptero-eggs/yolks:voice_teaspeak`

### [Wine](/wine)

* [`Wine`](/wine)
  * `ghcr.io/ptero-eggs/yolks:wine_latest`
  * `ghcr.io/ptero-eggs/yolks:wine_devel`
  * `ghcr.io/ptero-eggs/yolks:wine_staging`

### [Installation Images](/installers)

* [`alpine-install`](/installers/alpine)
  * `ghcr.io/ptero-eggs/installers:alpine`
* [`debian-install`](/installers/debian)
  * `ghcr.io/ptero-eggs/installers:debian`
* [`ubuntu-install`](/installers/ubuntu)
  * `ghcr.io/ptero-eggs/installers:ubuntu`
