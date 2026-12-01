# Third-Party Software & Upstream Notices

Vietnam Hosting Universal Pterodactyl Eggs (`vietnam-hosting-eggs`) is original work licensed under the [MIT License](LICENSE).

## Upstream Container Image Attribution

Several Egg configurations reference publicly available upstream container images maintained by the open-source Pterodactyl and Pelican/ParkerVCP communities:

- **Pterodactyl Yolks & Game Images** (`ghcr.io/pterodactyl/yolks:*`, `ghcr.io/pterodactyl/games:*`)  
  Source: https://github.com/pterodactyl/yolks & https://github.com/pterodactyl/games  
  License: MIT License — Copyright (c) Pterodactyl Software & Contributors.
- **ParkerVCP / Pelican Game & Installer Images** (`ghcr.io/parkervcp/games:*`, `ghcr.io/parkervcp/installers:*`)  
  Source: https://github.com/parkervcp/yolks & https://github.com/pelican-eggs/yolks  
  License: MIT License — Copyright (c) Parker Smith & Contributors.
- **Official Upstream Base Images** (`debian`, `ubuntu`, `alpine`, `python`, `node`, `golang`, `rust`, `php`, `eclipse-temurin`, `mcr.microsoft.com/dotnet/sdk`, `postgres`, `mariadb`, `mysql`, `redis`, `valkey`, `mongo`, etc.)  
  Referenced via `FROM` in `docker/**/Dockerfile` and subject to each upstream maintainer's respective license.

## Upstream Software & Game Server Licenses

Individual game servers, language runtimes, databases, Linux distributions, and self-hosted applications referenced or downloaded on-demand by these Pterodactyl Eggs remain subject to their respective upstream licenses and EULAs (including, without limitation, Mojang Minecraft EULA, Valve Steam Subscriber Agreement, GPL, LGPL, AGPL, Apache-2.0, BSD, MPL-2.0, SSPL, and MIT).

Vietnam Hosting does **not** bundle or redistribute proprietary game server binaries.
