```mermaid
flowchart TD
    START(["🆘 HELP! Something is wrong!"]):::alert --> Q1{"What's the problem?"}

    Q1 --> |"Can't access Web UI"| WEB
    Q1 --> |"Can't log in"| LOGIN
    Q1 --> |"Server won't start"| NOSTART
    Q1 --> |"Server starts but\nplayers can't connect"| NOCONNECT
    Q1 --> |"Server disappears\nfrom server list"| VANISH
    Q1 --> |"Docker being Docker"| DOCKER
    Q1 --> |"Discord bot\nacting weird"| DISCORD
    Q1 --> |"Save / backup problems"| SAVES
    Q1 --> |"Server crashes"| CRASH
    Q1 --> |"Something else entirely"| ELSE

    %% ============================================================
    %% BRANCH: CAN'T ACCESS WEB UI
    %% ============================================================
    WEB{"Are you using\nhttps:// in the URL?"}
    WEB -->|"No / what?"| HTTPS_FIX["Use https://IP:8443\nSSUI does NOT serve HTTP.\nNever has. Never will."]
    HTTPS_FIX --> HTTPS_OK{"Fixed?"}
    HTTPS_OK -->|"Yes!"| RESOLVED
    HTTPS_OK -->|"Nope"| WEB_LOCAL
    WEB -->|"Yes"| WEB_LOCAL

    WEB_LOCAL{"Using 'localhost'\non Windows?"}
    WEB_LOCAL -->|"Yes"| HYPER_FIX["Try 127.0.0.1:8443 instead.\nHyper-V likes to eat\nlocalhost DNS for breakfast."]
    HYPER_FIX --> HYPER_OK{"Fixed?"}
    HYPER_OK -->|"Yes!"| RESOLVED
    HYPER_OK -->|"No"| WEB_PROXY
    WEB_LOCAL -->|"No"| WEB_PROXY

    WEB_PROXY{"Behind a\nreverse proxy?"}
    WEB_PROXY -->|"nginx"| NGINX_FIX["Add to your nginx config:\n• proxy_buffering off\n• proxy_cache off\n• proxy_http_version 1.1\n• proxy_read_timeout 86400s\nClear browser cache after!"]
    WEB_PROXY -->|"Traefik"| TRAEFIK_FIX["Add insecureSkipVerify\nfor SSUI's self-signed cert.\nCheck serversTransport config."]
    WEB_PROXY -->|"Apache"| APACHE_FIX["SSUI needs RSA certs,\nnot ECDSA!\nUse: certbot --key-type rsa"]
    WEB_PROXY -->|"No proxy"| WEB_FW{"Firewall blocking\nport 8443 TCP?"}
    WEB_FW -->|"Yes / maybe"| FW_FIX["Open port 8443 TCP\nin your firewall."]
    WEB_FW -->|"No, it's open"| JACKSON

    NGINX_FIX --> PROXY_OK{"Fixed?"}
    TRAEFIK_FIX --> PROXY_OK
    APACHE_FIX --> PROXY_OK
    FW_FIX --> PROXY_OK
    PROXY_OK -->|"Yes!"| RESOLVED
    PROXY_OK -->|"No"| JACKSON

    %% ============================================================
    %% BRANCH: CAN'T LOG IN
    %% ============================================================
    LOGIN{"What's happening?"}
    LOGIN -->|"Forgot password"| PW_RESET["1. Edit UiMod/config/config.json\n2. Set authEnabled: false\n3. Restart SSUI\n4. Go to /setup\n\nOr use the -r flag on startup."]
    LOGIN -->|"'Invalid token'\nspam in logs"| JWT_FIX["You have an old browser tab\nopen from a previous install.\nClose ALL SSUI tabs.\nThe stale JWT is haunting you. 👻"]
    LOGIN -->|"Just doesn't work"| PW_RESET

    PW_RESET --> PW_OK{"Fixed?"}
    JWT_FIX --> PW_OK
    PW_OK -->|"Yes!"| RESOLVED
    PW_OK -->|"No"| JACKSON

    %% ============================================================
    %% BRANCH: SERVER WON'T START
    %% ============================================================
    NOSTART{"What platform?"}
    NOSTART -->|"Windows"| WIN_START
    NOSTART -->|"Linux\n(bare metal)"| LIN_START
    NOSTART -->|"Docker"| DOCK_START

    WIN_START{"Installed VC++\nRedistributable?"}
    WIN_START -->|"No / What's that?"| VCPP["Install the latest VC++ Redist\nfrom Microsoft. Stationeers\nforgets to install it.\nEspecially on Win11."]
    VCPP --> VCPP_OK{"Fixed?"}
    VCPP_OK -->|"Yes!"| RESOLVED
    VCPP_OK -->|"No"| CHECK_CONSOLE
    WIN_START -->|"Yes, installed"| CHECK_CONSOLE

    LIN_START{"What distro / version?"}
    LIN_START -->|"Ubuntu 22.04\nor older"| OLD_OS["Your OS is too old.\nStationeers needs newer glibc.\nUpgrade to Debian 13+\nor Ubuntu 24.04+.\n\nOr just use the Docker image."]
    OLD_OS --> RESOLVED
    LIN_START -->|"Debian 13+ /\nUbuntu 24.04+"| STEAM_ERR

    STEAM_ERR{"SteamCMD errors?"}
    STEAM_ERR -->|"Error 0x2 /\nupdate fails"| IPV6_FIX["Disable IPv6:\nsysctl -w net.ipv6.conf.all.disable_ipv6=1\n\nSteamCMD and IPv6\nhave beef. 🥩"]
    IPV6_FIX --> IPV6_OK{"Fixed?"}
    IPV6_OK -->|"Yes!"| RESOLVED
    IPV6_OK -->|"No"| CHECK_CONSOLE
    STEAM_ERR -->|"'No such file'\nerrors"| PATIENCE["Is SteamCMD still downloading?\nWait for it to finish.\nPatience, young grasshopper. 🧘"]
    PATIENCE --> PAT_OK{"Fixed?"}
    PAT_OK -->|"Yes!"| RESOLVED
    PAT_OK -->|"Still broken"| STEAM_PATH["Did you run SteamCMD manually?\nIt puts files in ~/Steam instead\nof ~/SSUI/Steam. Delete stale\nfolders and let SSUI manage it."]
    STEAM_PATH --> STEAM_PATH_OK{"Fixed?"}
    STEAM_PATH_OK -->|"Yes!"| RESOLVED
    STEAM_PATH_OK -->|"No"| CHECK_CONSOLE
    STEAM_ERR -->|"No errors"| CHECK_CONSOLE

    DOCK_START{"Sanity check\nfailing?"}
    DOCK_START -->|"Yes"| SANITY_FIX["Using containerd / K8s?\nSSUI doesn't detect all runtimes.\nUse -NoSanityCheck flag\nor create /.dockerenv in container."]
    SANITY_FIX --> SANITY_OK{"Fixed?"}
    SANITY_OK -->|"Yes!"| RESOLVED
    SANITY_OK -->|"No"| CHECK_CONSOLE
    DOCK_START -->|"No / different error"| CHECK_CONSOLE

    CHECK_CONSOLE{"Check SSUI console.\nSee IndexOutOfRangeException\nin TerrainSystem?"}
    CHECK_CONSOLE -->|"Yes!"| ONE_CORE["Running a 1-core VM?\nThe game does ProcessorCount - 1\nwhich = 0 workers on 1 core.\n\nFix: Add to AdditionalParams:\nMaxConcurrentWorkers 1"]
    ONE_CORE --> RESOLVED
    CHECK_CONSOLE -->|"No / other errors"| SUPPORT_PKG["Generate a Support Package!\nSee wiki: Support-Packages\nThen..."] --> JACKSON

    %% ============================================================
    %% BRANCH: CAN'T CONNECT TO GAME SERVER
    %% ============================================================
    NOCONNECT{"Did you port forward\nUDP port 27016\non your router?"}
    NOCONNECT -->|"No / What?"| PF_FIX["Forward your game port\n(default: UDP 27016)\non your router.\nSee portforward.com"]
    PF_FIX --> PF_OK{"Fixed?"}
    PF_OK -->|"Yes!"| RESOLVED
    PF_OK -->|"No"| PF_TYPO
    NOCONNECT -->|"Yes"| PF_TYPO

    PF_TYPO{"Double-check:\nIs it really 27016\nor did you fat-finger it?\n(Looking at you, 27106)"}
    PF_TYPO -->|"Oops, typo!"| PF_FIX
    PF_TYPO -->|"It's correct"| LOCAL_IP

    LOCAL_IP{"Is LocalIpAddress\nset to 0.0.0.0?"}
    LOCAL_IP -->|"No, it's my\nmachine's IP"| LOCAL_FIX["Set LocalIpAddress to 0.0.0.0\nYes, the name is misleading.\nNo, don't put your actual IP.\nBlame Rocketwerkz. 🤷"]
    LOCAL_FIX --> LOCAL_OK{"Fixed?"}
    LOCAL_OK -->|"Yes!"| RESOLVED
    LOCAL_OK -->|"No"| CGNAT_CHECK
    LOCAL_IP -->|"Yes, it's 0.0.0.0"| CGNAT_CHECK

    CGNAT_CHECK{"Are you behind\nCGNAT / carrier-grade NAT?\n(ISP shares your public IP\nwith neighbors)"}
    CGNAT_CHECK -->|"Yes / Probably"| CGNAT_FIX["Port forwarding won't work.\nYour options:\n1. Rent a VPS + FRP tunnel\n2. VPN tunnel solution\n3. AdvertiserOverride = VPS IP\n\nOr switch ISP. Seriously."]
    CGNAT_FIX --> RESOLVED
    CGNAT_CHECK -->|"No"| CONN_DOCKER

    CONN_DOCKER{"Running in Docker?"}
    CONN_DOCKER -->|"Yes"| UPNP_FIX["UPnP does NOT work in Docker.\nUse manual port forwarding only.\nAlso check host networking mode."]
    UPNP_FIX --> UPNP_OK{"Fixed?"}
    UPNP_OK -->|"Yes!"| RESOLVED
    UPNP_OK -->|"No"| RAKNET_CHECK
    CONN_DOCKER -->|"No"| RAKNET_CHECK

    RAKNET_CHECK{"RakNet errors\nin server logs?"}
    RAKNET_CHECK -->|"Yes"| RAKNET_Q{"On Kubernetes?"}
    RAKNET_Q -->|"Yes"| K8S_FIX["Use hostNetwork: true\nin your pod spec.\nRakNet can't handle\nkube-proxy SNAT. At all."]
    K8S_FIX --> RESOLVED
    RAKNET_Q -->|"No"| RAKNET_PORT["Try moving game port\nto 50000+ range.\nRakNet is picky about ports.\n\n(This is a Stationeers bug,\nnot SSUI. We're innocent.)"]
    RAKNET_PORT --> RAKNET_OK{"Fixed?"}
    RAKNET_OK -->|"Yes!"| RESOLVED
    RAKNET_OK -->|"No"| JACKSON
    RAKNET_CHECK -->|"No"| CONN_STUCK

    CONN_STUCK{"Connection stuck at 0%?\nOr 'incompatible version'?"}
    CONN_STUCK -->|"Stuck at 0%"| CLIENT_PF["Is the CLIENT PC also\nport-forwarding those ports?\nIf so, REMOVE them on client.\nOnly the SERVER forwards."]
    CONN_STUCK -->|"Incompatible version"| VERSION_FIX["Server and game client\nversions must match.\nRe-run SteamCMD update.\nCheck server is not on\nan old beta branch."]
    CONN_STUCK -->|"Neither"| DOUBLE_NAT{"Double NAT?\n(Modem + Router both\ndoing NAT)"}
    DOUBLE_NAT -->|"Yes"| DOUBLE_FIX["Put modem in bridge mode\nor port forward on BOTH\ndevices. Double NAT is pain."]
    DOUBLE_NAT -->|"No / Don't know"| JACKSON

    CLIENT_PF --> CLIENT_OK{"Fixed?"}
    VERSION_FIX --> CLIENT_OK
    DOUBLE_FIX --> CLIENT_OK
    CLIENT_OK -->|"Yes!"| RESOLVED
    CLIENT_OK -->|"No"| JACKSON

    %% ============================================================
    %% BRANCH: SERVER DISAPPEARS FROM LIST
    %% ============================================================
    VANISH{"When does it disappear?"}
    VANISH -->|"After some hours/days"| DYN_IP{"Dynamic IP\nfrom your ISP?"}
    VANISH -->|"Never appears at all"| NOCONNECT
    VANISH -->|"Shows as\n'incompatible'"| VERSION_FIX

    DYN_IP -->|"Yes"| ADV_FIX["Enable the SSUI Advertiser\nwith auto mode.\nIt uses ipify to detect\nyour public IP and\nre-advertises automatically."]
    ADV_FIX --> ADV_OK{"Fixed?"}
    ADV_OK -->|"Yes!"| RESOLVED
    ADV_OK -->|"No"| ADV_ERR
    DYN_IP -->|"No / Not sure"| ADV_ERR

    ADV_ERR{"Advertiser stopped?\nCheck logs for error count."}
    ADV_ERR -->|"Yes, error threshold hit"| ADV_UPDATE["Update SSUI to latest!\nOld versions killed the advertiser\nafter 5 transient errors (forever).\nFixed with incremental backoff."]
    ADV_UPDATE --> RESOLVED
    ADV_ERR -->|"No errors visible"| JACKSON

    %% ============================================================
    %% BRANCH: DOCKER ISSUES
    %% ============================================================
    DOCKER{"What Docker problem?"}
    DOCKER -->|"Sanity check fails"| SANITY_FIX
    DOCKER -->|"Mods not loading"| DOCKER_MODS
    DOCKER -->|"Files owned by root"| ROOT_FIX["Add user/uid/gid mapping\nin docker-compose.yml\nto match your host user."]
    DOCKER -->|"Can't use CLI\ncommands in container"| CLI_FIX["SSUI manages the server\nthrough the Web UI.\nYou don't need Docker exec\nfor game server commands.\nThat's the whole point. 😉"]
    DOCKER -->|"HTTP 400 on first access"| HTTPS_FIX
    DOCKER -->|"Server works then\nstops responding"| DOCKER_TIMEOUT["Enable SSUI log file:\nSet CreateSSUILogFile: true\nin config.json.\nWait for next occurrence\nand check logs."]

    ROOT_FIX --> RESOLVED
    CLI_FIX --> RESOLVED
    DOCKER_TIMEOUT --> JACKSON

    DOCKER_MODS{"Is BepInEx/core\npresent in the container?"}
    DOCKER_MODS -->|"No / Missing"| MODS_NUKE["Nuclear option needed:\n1. Remove all app files\n2. docker volume prune\n3. Re-create with bind mount:\n   ./app:/app:rw\n4. Re-install SLP + mods\n5. Verify BepInEx/core exists"]
    DOCKER_MODS -->|"Yes, it's there"| MODS_VER["Check SLP server DLL\nmatches your game version.\nRe-copy the mod package.\nCheck XML deserialization errors."]
    MODS_NUKE --> MODS_OK{"Fixed?"}
    MODS_VER --> MODS_OK
    MODS_OK -->|"Yes!"| RESOLVED
    MODS_OK -->|"No"| JACKSON

    %% ============================================================
    %% BRANCH: DISCORD BOT
    %% ============================================================
    DISCORD{"What's the bot doing?"}
    DISCORD -->|"403 permission errors"| BOT_OAUTH["Regenerate the bot invite\nwith the updated OAuth URL.\nCheck bot has correct\nchannel permissions."]
    DISCORD -->|"Spamming 'Player Ready'\nor connection messages"| BOT_SPAM["Restart SSUI.\nThis is usually a Stationeers\nmemory leak causing repeated\nconnection events.\nClassic Rocketwerkz moment."]
    DISCORD -->|"'Retrieve password'\nbutton broken"| BOT_PW["Update to SSUI v5.13+\nRace condition in shared\nlogic was fixed."]
    DISCORD -->|"Save notifications\nnot posting"| BOT_SAVES["Check Discord OAuth URL\nis up to date. A code fix\nwas committed for this."]
    DISCORD -->|"Other"| JACKSON

    BOT_OAUTH --> BOT_OK{"Fixed?"}
    BOT_SAVES --> BOT_OK
    BOT_OK -->|"Yes!"| RESOLVED
    BOT_OK -->|"No"| JACKSON
    BOT_SPAM --> SPAM_OK{"Still spamming\nafter restart?"}
    SPAM_OK -->|"No, stopped!"| RESOLVED
    SPAM_OK -->|"YES, STILL SPAMMING"| JACKSON
    BOT_PW --> RESOLVED

    %% ============================================================
    %% BRANCH: SAVE / BACKUP PROBLEMS
    %% ============================================================
    SAVES{"What save issue?"}
    SAVES -->|"Server ignores\nmy save file"| SAVE_NAME["Does SaveName in config\nEXACTLY match the save\nfolder name?\n\n'Luna' ≠ 'Lunar'\nCase. Matters. Every. Letter."]
    SAVES -->|"Backup manager\nis empty"| SAVE_BACKUP["Backup manager only watches\nthe autosaves directory.\nManual 'save' commands go\nelsewhere and aren't tracked.\nUse 'file save' instead."]
    SAVES -->|"Autosave copy broken"| SAVE_BUG["Update to SSUI v5.9.1+\nThere was a bug after ~2400\nautosaves. Yes, really."]
    SAVES -->|"Copied save from\nanother server"| SAVE_COPY
    SAVES -->|"Commands like 'say'\ndon't work"| SAVE_CMD["Save name mismatch!\nSSCM needs the correct world\nname to get command privileges.\nCheck SaveName matches EXACTLY."]

    SAVE_NAME --> SAVE_OK{"Fixed?"}
    SAVE_CMD --> SAVE_OK
    SAVE_OK -->|"Yes!"| RESOLVED
    SAVE_OK -->|"No"| JACKSON
    SAVE_BACKUP --> RESOLVED
    SAVE_BUG --> RESOLVED

    SAVE_COPY{"SaveName in config\nmatches folder name?\nCorrect file permissions?"}
    SAVE_COPY -->|"Fixed it!"| RESOLVED
    SAVE_COPY -->|"Still broken"| JACKSON

    %% ============================================================
    %% BRANCH: SERVER CRASHES
    %% ============================================================
    CRASH{"When does it crash?"}
    CRASH -->|"During save\noperations"| CRASH_SAVE["Update SSUI!\nSSCM had a threading bug:\nsave commands ran off the\nmain Unity thread.\nFixed in PR #119."]
    CRASH -->|"On loading\na save"| CRASH_LOAD{"IndexOutOfRange\nor save corruption?"}
    CRASH -->|"Random crashes\nwith mods"| CRASH_MODS
    CRASH -->|"Other / random"| CRASH_OTHER["Generate a Support Package!\nWiki → Support-Packages\nInclude the SSUI log file:\nCreateSSUILogFile: true"]

    CRASH_SAVE --> RESOLVED
    CRASH_OTHER --> JACKSON

    CRASH_LOAD -->|"IndexOutOfRange"| CRASH_TABLET["Known Stationeers bug:\ntablet cartridge switched\nduring a save operation.\nJackson has a patched DLL."]
    CRASH_LOAD -->|"Other error"| CRASH_OTHER
    CRASH_TABLET --> JACKSON

    CRASH_MODS{"Crash with\nmods disabled too?"}
    CRASH_MODS -->|"No, only with mods"| CRASH_MOD_ISSUE["It's a mod issue, not SSUI.\nRunning beta branch?\nGood luck, brave soul. ⚔️"]
    CRASH_MOD_ISSUE --> SKILL_ISSUE
    CRASH_MODS -->|"Yes, crashes without\nmods too"| CRASH_OTHER

    %% ============================================================
    %% BRANCH: SOMETHING ELSE
    %% ============================================================
    ELSE{"Can you be more specific?"}
    ELSE -->|"AutoPause\ndoesn't work"| AUTOPAUSE["Stationeers game bug.\nSSUI sends the command correctly.\nThe game just... ignores it.\nWe share your frustration. 🫠"]
    ELSE -->|"Detection manager\nnot firing"| DETECT_BUG["Known bug.\nCheck GitHub issues\nfor latest status."]
    ELSE -->|"Config changes\ndon't apply"| RESTART_Q{"Did you restart SSUI\nafter changing config?"}
    ELSE -->|"Need to run\n2 servers"| DUAL_FIX["Change SSUIWebPort in\nUiMod/config/config.json\nor use the -p=PORT flag.\nAlso change game port\nin Network settings."]
    ELSE -->|"Orphan process\nafter updating"| ORPHAN_FIX["Known bug - GH issue #159.\nAlways stop the game server\nBEFORE updating SSUI.\nKill the orphan manually\n(find PID, terminate)."]
    ELSE -->|"It's actually fine\nI'm just anxious"| RESOLVED

    AUTOPAUSE --> SKILL_ISSUE
    DETECT_BUG --> JACKSON
    RESTART_Q -->|"...no"| RESTART_FIX["Restart SSUI.\nConfig changes require\na restart to take effect.\nAlways."] --> RESOLVED
    RESTART_Q -->|"Yes!"| JACKSON
    DUAL_FIX --> RESOLVED
    ORPHAN_FIX --> RESOLVED

    %% ============================================================
    %% TERMINAL NODES
    %% ============================================================
    JACKSON["📣 Ping @JacksonTheMaster\nin the SSUI Discord #support\n\nBring:\n• SSUI version number\n• A support package\n• Your config.json\n• Patience\n• Snacks (optional but recommended)"]:::jackson
    JACKSON --> J_OK{"Did Jackson fix it?"}
    J_OK -->|"Yes! 🎉"| RESOLVED
    J_OK -->|"No response yet"| J_WAIT["He sleeps sometimes.\nApparently he's 'human'\nand has a 'life'.\nWait 24-48h."]:::wait
    J_WAIT --> J_OK2{"How about now?"}
    J_OK2 -->|"Fixed! 🎉"| RESOLVED
    J_OK2 -->|"Still nothing"| SKILL_ISSUE
    J_OK -->|"Even Jackson\ncan't fix this"| SKILL_ISSUE

    RESOLVED(["✅ Crisis Averted!\nServer goes brrr.\nGo play Stationeers."]):::success
    SKILL_ISSUE(["🏆 SKILL ISSUE™\n\nCertified by the\nSSUI Support Department.\n\nWe tried. We really did.\nMaybe try Minecraft?"]):::skillissue

    %% ============================================================
    %% STYLING
    %% ============================================================
    classDef alert fill:#e74c3c,color:#fff,stroke:#c0392b,stroke-width:3px
    classDef success fill:#27ae60,color:#fff,stroke:#1e8449,stroke-width:3px
    classDef skillissue fill:#e67e22,color:#fff,stroke:#d35400,stroke-width:4px,font-weight:bold
    classDef jackson fill:#3498db,color:#fff,stroke:#2980b9,stroke-width:3px
    classDef wait fill:#9b59b6,color:#fff,stroke:#8e44ad,stroke-width:2px
```