_**Welcome to the lowdown-on-lutris wiki!**_

_**Here's the Error Details that Lutris would like me to share and resolve.**_



Failed to load games. Check that your profile is set to public during the sync.

Traceback (most recent call last):

  File "/app/lib/python3.11/site-packages/lutris/util/jobs.py", line 30, in target
    result = self.function(*a, **kw)
             ^^^^^^^^^^^^^^^^^^^^^^^

  File "/app/lib/python3.11/site-packages/lutris/services/base.py", line 144, in do_reload
    self.load()

  File "/app/lib/python3.11/site-packages/lutris/services/steam.py", line 98, in load
    raise RuntimeError(_("Failed to load games. Check that your profile is set to public during the sync."))

RuntimeError: Failed to load games. Check that your profile is set to public during the sync.

Lutris log:
[INFO:2024-12-23 06:41:33,453:application]: Starting Lutris 0.5.18
[INFO:2024-12-23 06:41:33,531:__init__]: Running migration: mess_to_mame
[INFO:2024-12-23 06:41:33,532:__init__]: Running migration: migrate_hidden_ids
[INFO:2024-12-23 06:41:33,532:__init__]: Running migration: migrate_steam_appids
[INFO:2024-12-23 06:41:33,533:__init__]: Running migration: migrate_banners
[INFO:2024-12-23 06:41:33,534:__init__]: Running migration: retrieve_discord_appids
[INFO:2024-12-23 06:41:33,534:retrieve_discord_appids]: Updating Games Discord APP ID's
[INFO:2024-12-23 06:41:33,534:__init__]: Running migration: migrate_sortname
[INFO:2024-12-23 06:41:33,535:migrate_sortname]: Adding blank sortname field to database
[INFO:2024-12-23 06:41:33,535:__init__]: Running migration: migrate_hidden_category
[INFO:2024-12-23 06:41:33,535:migrate_hidden_category]: Moving hidden games to the '.hidden' category
[INFO:2024-12-23 06:41:33,567:startup]: "card1" is Intel HD Graphics 530 (8086:1912 103c:8055 i915) Driver 24.3.1
[WARNING:2024-12-23 06:41:37,195:system]: Non existent path: /home/hackwell/.var/app/net.lutris.Lutris/data/lutris/runtime/umu
[WARNING:2024-12-23 06:41:37,337:system]: Non existent path: /home/hackwell/.var/app/net.lutris.Lutris/data/lutris/runtime/winetricks
[WARNING:2024-12-23 06:41:39,927:system]: Non existent path: /home/hackwell/.var/app/net.lutris.Lutris/data/lutris/runtime/battleye_runtime
[WARNING:2024-12-23 06:41:40,139:system]: Non existent path: /home/hackwell/.var/app/net.lutris.Lutris/data/lutris/runtime/umu-games
[WARNING:2024-12-23 06:41:40,616:system]: Non existent path: /home/hackwell/.var/app/net.lutris.Lutris/data/lutris/runtime/eac_runtime
[WARNING:2024-12-23 06:41:45,166:system]: Non existent path: /home/hackwell/.var/app/net.lutris.Lutris/data/lutris/runtime/innoextract-1.9-linux
[WARNING:2024-12-23 06:41:45,865:system]: Non existent path: /home/hackwell/.var/app/net.lutris.Lutris/data/lutris/runtime/p7zip
[WARNING:2024-12-23 06:41:46,341:system]: Non existent path: /home/hackwell/.var/app/net.lutris.Lutris/data/lutris/runtime/gamecontrollerdb
[WARNING:2024-12-23 06:41:46,884:system]: Non existent path: /home/hackwell/.var/app/net.lutris.Lutris/data/lutris/runtime/network-tools
[WARNING:2024-12-23 06:41:50,166:system]: Non existent path: /home/hackwell/.var/app/net.lutris.Lutris/data/lutris/runtime/Ubuntu-18.04-i686
[WARNING:2024-12-23 06:41:53,453:system]: Non existent path: /home/hackwell/.var/app/net.lutris.Lutris/data/lutris/runtime/Ubuntu-18.04-x86_64
[WARNING:2024-12-23 06:41:53,996:system]: Non existent path: /home/hackwell/.var/app/net.lutris.Lutris/data/lutris/runtime/dxvk-cache-tool
[INFO:2024-12-23 06:42:42,871:config]: No games in response of https://api.steampowered.com/IPlayerService/GetOwnedGames/v0001/?key=34C9698CEB394AB4401D65927C6B3752&steamid=76561199741930201&format=json&include_appinfo=1&include_played_free_games=1
[ERROR:2024-12-23 06:42:42,871:jobs]: Error while completing task <function BaseService.start_reload.<locals>.do_reload at 0x7f9d52fd0220>: <class 'RuntimeError'> Failed to load games. Check that your profile is set to public during the sync.
[INFO:2024-12-23 06:59:39,296:config]: No games in response of https://api.steampowered.com/IPlayerService/GetOwnedGames/v0001/?key=34C9698CEB394AB4401D65927C6B3752&steamid=76561199741930201&format=json&include_appinfo=1&include_played_free_games=1
[ERROR:2024-12-23 06:59:39,296:jobs]: Error while completing task <function BaseService.start_reload.<locals>.do_reload at 0x7f9d5061dee0>: <class 'RuntimeError'> Failed to load games. Check that your profile is set to public during the sync.
[INFO:2024-12-23 07:00:52,056:interpreter]: Runner wine needs to be installed
[INFO:2024-12-23 07:02:26,898:file_box]: Download completed
[INFO:2024-12-23 07:02:29,892:file_box]: Download completed
[INFO:2024-12-23 07:02:29,892:files_box]: All files available
[INFO:2024-12-23 07:02:29,892:installerwindow]: All files are available, continuing install
[INFO:2024-12-23 07:02:29,893:installerwindow]: Launching installer commands
[INFO:2024-12-23 07:02:30,028:wine]: Creating a win64 prefix in /home/hackwell/Games/epic-games-store
[INFO:2024-12-23 07:02:30,028:wine]: Winepath: /home/hackwell/.var/app/net.lutris.Lutris/data/lutris/runners/wine/wine-ge-8-26-x86_64/bin/wine
[INFO:2024-12-23 07:02:44,343:wine]: win64 Prefix created in /home/hackwell/Games/epic-games-store
[WARNING:2024-12-23 07:04:10,182:runner]: Accessing game config while runner wasn't given one.
[WARNING:2024-12-23 07:04:10,182:runner]: Accessing game config while runner wasn't given one.
[ERROR:2024-12-23 07:04:10,182:wine]: The game doesn't have an executable
[INFO:2024-12-23 07:05:23,063:config]: No games in response of https://api.steampowered.com/IPlayerService/GetOwnedGames/v0001/?key=34C9698CEB394AB4401D65927C6B3752&steamid=76561199741930201&format=json&include_appinfo=1&include_played_free_games=1
[ERROR:2024-12-23 07:05:23,064:jobs]: Error while completing task <function BaseService.start_reload.<locals>.do_reload at 0x7f9d5061d9e0>: <class 'RuntimeError'> Failed to load games. Check that your profile is set to public during the sync.
[INFO:2024-12-23 07:06:50,035:config]: No games in response of https://api.steampowered.com/IPlayerService/GetOwnedGames/v0001/?key=34C9698CEB394AB4401D65927C6B3752&steamid=76561199741930201&format=json&include_appinfo=1&include_played_free_games=1
[ERROR:2024-12-23 07:06:50,036:jobs]: Error while completing task <function BaseService.start_reload.<locals>.do_reload at 0x7f9d50693420>: <class 'RuntimeError'> Failed to load games. Check that your profile is set to public during the sync.
[INFO:2024-12-23 07:13:00,979:config]: No games in response of https://api.steampowered.com/IPlayerService/GetOwnedGames/v0001/?key=34C9698CEB394AB4401D65927C6B3752&steamid=76561199741930201&format=json&include_appinfo=1&include_played_free_games=1
[ERROR:2024-12-23 07:13:00,979:jobs]: Error while completing task <function BaseService.start_reload.<locals>.do_reload at 0x7f9d50693ba0>: <class 'RuntimeError'> Failed to load games. Check that your profile is set to public during the sync.