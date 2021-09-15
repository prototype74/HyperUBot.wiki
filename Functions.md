HyperUBot does offer own predefined functions which are used by the core and built-in modules already. There are functions which also work for your own modules and some are only meant for user modules. Here we will explain all functions which are allowed to be used in your modules.

<u>**Table of contents**</u>

- [userbot.include.*](#userbotinclude)
  - [userbot.include.aux_funcs](#userbotincludeaux_funcs)
    - [fetch_user](#1-fetch_user)
    - [event_log](#2-event_log)
    - [isRemoteCMD](#3-isRemoteCMD)
    - [format_chat_id](#4-format_chat_id)
    - [shell_runner](#5-shell_runner)
    - [pinger](#6-pinger)
    - [getGitReview](#7-getGitReview)
    - [sizeStrMaker](#8-sizeStrMaker)
  - [userbot.sysutils.cas_api](#userbotincludecas_api)
    - [get_user_data](#1-get_user_data)
    - [isbanned](#2-isbanned)
    - [banchecker](#3-banchecker)
    - [vercheck](#4-vercheck)
    - [offenses](#5-offenses)
    - [timeadded](#6-timeadded)
  - [userbot.include.git_api](#userbotincludegit_api)
    - [vercheck](#1-vercheck)
    - [getData](#2-getData)
    - [getLatestData](#3-getLatestData)
    - [getReleaseData](#4-getReleaseData)
  - [userbot.include.language_processor](#userbotincludelanguage_processor)
    - [getBotLangCode](#1-getBotLangCode)
    - [getBotLang](#2-getBotLang)
  - [userbot.include.pip_utils](#userbotincludepip_utils)
    - [checkPkgByDist](#1-checkPkgByDist)
    - [checkPkgByImport](#2-checkPkgByImport)
    - [getVersionFromDist](#3-getVersionFromDist)
    - [installPkg](#4-installPkg)
- [userbot.sysutils.*](#userbotsysutils)
  - [userbot.sysutils.colors](#userbotsysutilscolors)
    - [setColorText](#1-setColorText)
    - [setColorTextBG](#2-setColorTextBG)
  - [userbot.sysutils.configuration](#userbotsysutilsconfiguration)
    - [getConfig](#1-getConfig)
  - [userbot.sysutils.registration](#userbotsysutilsregistration)
    - [register_module_desc](#1-register_module_desc)
    - [register_module_info](#2-register_module_info)
    - [register_cmd_usage](#3-register_cmd_usage)
    - [getRegisteredCMDs](#4-getRegisteredCMDs)
  - [userbot.sysutils.sys_funcs](#userbotsysutilssys_funcs)
    - [strlist_to_list](#1-strlist_to_list)
    - [str_to_bool](#2-str_to_bool)
    - [isLinux](#3-isLinux)
    - [isMacOS](#4-isMacOS)
    - [isWindows](#5-isWindows)
    - [isAndroid](#6-isAndroid)
    - [isWSL](#7-isWSL)
    - [getDistro](#8-getDistro)
    - [os_name](#9-os_name)
    - [verAsTuple](#10-verAsTuple)
    - [botVerAsTuple](#11-botVerAsTuple)
    - [requiredVersion](#12-requiredVersion)

# userbot.include.*

## userbot.include.aux_funcs

### 1. fetch_user()

**Syntax**:
```python
async def fetch_user(event=None, full_user=False, get_chat=False, org_author=False)
```

**Description**:
> Fetch the user (and chat) information from event

**Arguments**:
> _**event (Event)**: any event e.g. NewMessage_\
> _**full_user (bool)**: fetch `FullUser` object instead_\
> _**get_chat (bool)**: fetches `Chat/Channel` object to. This changes the return to a `tuple`_\
> _**org_author (bool)**: focus to original author of a replied message_

**Returns**:
> - User object (default) or
> - FullUser object if `full_user` is set to `True` or
> - A tuple ((`User, Chat/Channel`) or (`FullUser, Chat/Channel`)) if `get_chat` is set to `True`

**Example usage**:
```python
from userbot.include.aux_funcs import fetch_user
from userbot.sysutils.event_handler import EventHandler

ehandler = EventHandler()

@ehandler.on(command="example", outgoing=True)
async def example(event):
    user = fetch_user(event, full_user=True)
    await event.edit(f"hi {user.first_name}!")
    return
```

### 2. event_log()

**Syntax**:
```python
async def event_log(event, event_name: str, user_name=None, user_id=None, username=None, chat_title=None, chat_link=None, chat_id=None, custom_text=None)
```

**Description**:
> Log any event by sending a message to the targeted chat

**Arguments**:
> _**event (Event)**: any event e.g. `NewMessage`_\
> _**event_name (str)**: name of event (not Telethon event) e.g. ban_\
> _**user_name**: name of user. Default to `None`_\
> _**user_id**: ID from user. Default to `None`_\
> _**username**: username from user. Default to `None`_\
> _**chat_title**: Title of the specific chat. Default to `None`_\
> _**chat_link**: link of the specific chat e.g. `@example`. Default to `None`_\
> _**chat_id**: link of the specific chat e.g. `-100123456789`. Default to `None`_\
> _**custom_text**: any custom text e.g. a note to the event. Default to `None`_

**Returns**:
> `None`

**Example usage**:
```python
from userbot.include.aux_funcs import fetch_user, event_log
from userbot.sysutils.event_handler import EventHandler

ehandler = EventHandler()

@ehandler.on(command="example", outgoing=True)
async def example(event):
    user = fetch_user(event)
    await event_log(event, "EXAMPLE", user_name=user.first_name, chat_id=event.chat_id)
    return
```

### 3. isRemoteCMD()

**Syntax**:
```python
def isRemoteCMD(event, chat_id: int) -> bool
```

**Description**:
> Check if chat id from event matches `chat_id`. By this we can ensure if the command is remotely used.

**Arguments**:
> _**event (Event)**: any event e.g. `NewMessage`_\
> _**chat_id (int)**: ID from targeted chat_

**Returns**:
> `True` if it's remote else `False`

**Example usage**:
```python
from userbot.include.aux_funcs import fetch_user, isRemoteCMD
from userbot.sysutils.event_handler import EventHandler

ehandler = EventHandler()

@ehandler.on(command="example", outgoing=True)
async def example(event):
    user, chat = fetch_user(event, get_chat=True)
    isRemote = isRemoteCMD(event.chat_id, chat.id)
    if isRemote:
        await event.edit("Remote!")
    else:
        await event.edit("Not remote")
    return
```

### 4. format_chat_id()

**Syntax**:
```python
def format_chat_id(chat) -> int
```

**Description**:
> Formats the chat id to a correct formation

**Arguments**:
> _**chat (Channel/Chat)**: any chat object_

**Returns**:
> the id as integer

**Example usage**:
```python
from userbot.include.aux_funcs import fetch_user, format_chat_id
from userbot.sysutils.event_handler import EventHandler

ehandler = EventHandler()

@ehandler.on(command="example", outgoing=True)
async def example(event):
    user, chat = fetch_user(event, get_chat=True)
    await event.edit(format_chat_id(chat))
    return
```

### 5. shell_runner()

**Syntax**:
```python
def shell_runner(commands: list)
```

**Description**:
> Execute shell commands from given list with strings

**Arguments**:
> _**commands (list)**: list of a shell command (with options)_

**Returns**:
> the output as a string

**Example usage**:
```python
from userbot.include.aux_funcs import shell_runner
from userbot.sysutils.event_handler import EventHandler

ehandler = EventHandler()

@ehandler.on(command="example", outgoing=True)
async def example(event):
    output = shell_runner(["ls", "-l"])
    await event.edit(output)
    return
```

> **Caution**: executing shell commands may cause permanent changes to the userbot's machine!

### 6. pinger()

**Syntax**:
```python
def pinger(address) -> str
```

**Description**:
> Ping an IP or DNS server from given address

**Arguments**:
> _**address (str)**: IP/DNS address e.g. `8.8.8.8`_

**Returns**:
> ping result as a string

**Example usage**:
```python
from userbot.include.aux_funcs import pinger
from userbot.sysutils.event_handler import EventHandler

ehandler = EventHandler()

@ehandler.on(command="example", outgoing=True)
async def example(event):
    ping = pinger("8.8.8.8")
    await event.edit(ping)
    return
```

### 7. getGitReview()

**Syntax**:
```python
async def getGitReview()
```

**Description**:
> Get the last commit ID from HyperUBot's git repository

**Arguments**:
> `None`

**Returns**:
> commit ID as string else an empty string

**Example usage**:
```python
from userbot.include.aux_funcs import getGitReview
from userbot.sysutils.event_handler import EventHandler

ehandler = EventHandler()

@ehandler.on(command="example", outgoing=True)
async def example(event):
    commit = getGitReview()
    if commit:
        await event.edit("current commit id: " + commit)
    else:
        await event.edit("HyperUBot's directory is "
                         "not a git repository")
    return
```

### 8. sizeStrMaker()

**Syntax**:
```python
def sizeStrMaker(size: float, value: int = 0)
```

**Description**:
> Convert given byte size recursively to a readable size

**Arguments**:
> _**size (float)**: size in bytes\
> _**value (int)**: just keep it 0_

**Returns**:
> converted size as string

**Example usage**:
```python
from userbot.include.aux_funcs import sizeStrMaker
from userbot.sysutils.event_handler import EventHandler

ehandler = EventHandler()

@ehandler.on(command="example", outgoing=True)
async def example(event):
    readable_size = sizeStrMaker(2048)  # -> "2KB"
    await event.edit(readable_size)
    return
```

## userbot.include.cas_api

This API is based on [pyCombotCAS_API](https://github.com/nunopenim/pyCombotCAS_API) by nunopenim. Also it is powered by [CAS](https://cas.chat/)

### 1. get_user_data()

**Syntax**:
```python
def get_user_data(user_id)
```

**Description**:
> Request to get relevant information data from CAS API Server. Data only includes the ID of the user, offenses and the time of ban if the person is actually CAS Banned.

**Arguments**:
> _**user_id (str or int)**: user id_

**Returns**:
> a dict with relevant information data

**Example usage**:
```python
from userbot.include.cas_api import get_user_data
from userbot.sysutils.event_handler import EventHandler

ehandler = EventHandler()

@ehandler.on(command="example", hasArgs=True, outgoing=True)
async def example(event):
    user_id = event.pattern_match.group(1)  # get arg from event
    if not user_id:
        await event.edit("No id given!")
        return
    try:
        user_id = int(user_id)
    except:
        await event.edit("Given ID isn't an ID!!1!1!")
        return
    getData = get_user_data(user_id)
    return
```

### 2. isbanned()

**Syntax**:
```python
def isbanned(userdata)
```

**Description**:
> Checks from given `userdata` if the person is CAS Banned

**Arguments**:
> _**userdata (dict)**: `userdata` requested from CAS API Server_

**Returns**:
> `True` if the person is CAS Banned else `False`

**Example usage**:
```python
from userbot.include.cas_api import get_user_data, isbanned
from userbot.sysutils.event_handler import EventHandler

ehandler = EventHandler()

@ehandler.on(command="example", hasArgs=True, outgoing=True)
async def example(event):
    user_id = event.pattern_match.group(1)  # get arg from event
    if not user_id:
        await event.edit("No id given!")
        return
    try:
        user_id = int(user_id)
    except:
        await event.edit("Given ID isn't an ID!!1!1!")
        return
    getData = get_user_data(user_id)
    banned = isbanned(getData)
    if banned:
        await event.edit(f"ID '{user_id}' is CAS Banned!")
    return
```

### 3. banchecker()

**Syntax**:
```python
def banchecker(userdata):
```

**Description**:
> Checks from given `userdata` if the person is CAS Banned

**Arguments**:
> _**userdata (dict)**: `userdata` requested from CAS API Server_

**Returns**:
> `True` if the person is CAS Banned else `False`

**Example usage**:
```python
from userbot.include.cas_api import get_user_data, banchecker
from userbot.sysutils.event_handler import EventHandler

ehandler = EventHandler()

@ehandler.on(command="example", hasArgs=True, outgoing=True)
async def example(event):
    user_id = event.pattern_match.group(1)  # get arg from event
    if not user_id:
        await event.edit("No id given!")
        return
    try:
        user_id = int(user_id)
    except:
        await event.edit("Given ID isn't an ID!!1!1!")
        return
    getData = get_user_data(user_id)
    banned = banchecker(getData)
    if banned:
        await event.edit(f"ID '{user_id}' is CAS Banned!")
    return
```

### 4. vercheck()

**Syntax**:
```python
def vercheck() -> str
```

**Description**:
> Check the version of local CAS API (not server)

**Arguments**:
> `None`

**Returns**:
> version as string

**Example usage**:
```python
from userbot.include.cas_api import vercheck
from userbot.sysutils.event_handler import EventHandler

ehandler = EventHandler()

@ehandler.on(command="example", outgoing=True)
async def example(event):
    await event.edit(f"The local CAS API version is {vercheck()}")
    return
```

### 5. offenses()

**Syntax**:
```python
def offenses(userdata)
```

**Description**:
> Get the offenses from given `userdata`

**Arguments**:
> _**userdata (dict)**: `userdata` requested from CAS API Server_

**Returns**:
> number of offenses else `None`

**Example usage**:
```python
from userbot.include.cas_api import get_user_data, offenses
from userbot.sysutils.event_handler import EventHandler

ehandler = EventHandler()

@ehandler.on(command="example", hasArgs=True, outgoing=True)
async def example(event):
    user_id = event.pattern_match.group(1)  # get arg from event
    if not user_id:
        await event.edit("No id given!")
        return
    try:
        user_id = int(user_id)
    except:
        await event.edit("Given ID isn't an ID!!1!1!")
        return
    getData = get_user_data(user_id)
    off_counts = offenses(getData)
    if off_counts:
        await event.edit(f"The ID '{user_id}' has "
                         f"{off_counts} offenses")
    return
```

### 6. timeadded()

**Syntax**:
```python
def timeadded(userdata)
```

**Description**:
> Get the ban time from given `userdata`

**Arguments**:
> _**userdata (dict)**: `userdata` requested from CAS API Server_

**Returns**:
> the time as `datetime` object else `None`

**Example usage**:
```python
from userbot.include.cas_api import get_user_data, timeadded
from userbot.sysutils.event_handler import EventHandler

ehandler = EventHandler()

@ehandler.on(command="example", hasArgs=True, outgoing=True)
async def example(event):
    user_id = event.pattern_match.group(1)  # get arg from event
    if not user_id:
        await event.edit("No id given!")
        return
    try:
        user_id = int(user_id)
    except:
        await event.edit("Given ID isn't an ID!!1!1!")
        return
    getData = get_user_data(user_id)
    ban_time = timeadded(getData)
    if ban_time:
        ban_time = (f"`{ban_time.strftime('%b %d, %Y')} - "
                    f"{ban_time.time()} {ban_time.tzname()}`")
        await event.edit(f"The ID '{user_id}' is "
                         f"banned since {ban_time}")
    return
```

## userbot.include.git_api

This API is based on [pyGitHub_API](https://github.com/nunopenim/pyGitHub_API) by nunopenim.

### 1. vercheck()

**Syntax**:
```python
def vercheck() -> str
```

**Description**:
> Check the version of local GitHub API (not server)

**Arguments**:
> `None`

**Returns**:
> version as string

**Example usage**:
```python
from userbot.include.git_api import vercheck
from userbot.sysutils.event_handler import EventHandler

ehandler = EventHandler()

@ehandler.on(command="example", outgoing=True)
async def example(event):
    await event.edit(f"The local GitHub API version is {vercheck()}")
    return
```

### 2. getData()

**Syntax**:
```python
def getData(repoURL)
```

**Description**:
> Get all data from all releases of a specific GitHub repository

**Arguments**:
> _**repoURL (str)**: a "owner/repo"-combo e.g. `prototype74/HyperUBot`_

**Returns**:
> a `list` of all releases else  `None`

**Example usage**:
```python
from userbot.include.git_api import getData
from userbot.sysutils.event_handler import EventHandler

ehandler = EventHandler()

@ehandler.on(command="example", outgoing=True)
async def example(event):
    target_repo = "prototype74/HyperUBot"
    releases = getData(target_repo)
    count_releases = 0
    for release in releases:
        count_releases += 1
    await event.edit(f"The repo '{target_repo}' has "
                     f"{count_releases} releases")
    return
```

### 3. getLatestData()

**Syntax**:
```python
def getLatestData(repoURL)
```

**Description**:
> Similar to `getData()` but only get the latest release

**Arguments**:
> _**repoURL (str)**: a "owner/repo"-combo e.g. `prototype74/HyperUBot`_

**Returns**:
> a `dict` with all data included from latest release else  `None`

**Example usage**:
```python
from userbot.include.git_api import getLatestData
from userbot.sysutils.event_handler import EventHandler

ehandler = EventHandler()

@ehandler.on(command="example", outgoing=True)
async def example(event):
    target_repo = "prototype74/HyperUBot"
    release = getLatestData(target_repo)
    text = f"Latest release from {target_repo}\n\n"
    text += f"URL: {release['html_url']}\n"
    text += f"Tag: {release['tag_name']}\n"
    text += f"Name: {release['name']}\n"
    text += f"Published: {release['published_at']}"
    await event.edit(text)
    return
```

### 4. getReleaseData()

**Syntax**:
```python
def getReleaseData(repoData, index)
```

**Description**:
> Get a targeted release from index. `getData()` should be called first and passed to `getReleaseData()`

**Arguments**:
> _**repoData (list)**: the list of releases from `getData()`_\
> _**index (int)**: the index to get a release from `repoData`_

**Returns**:
> a `dict` with all data included from targeted release else `None`

**Example usage**:
```python
from userbot.include.git_api import getData, getReleaseData
from userbot.sysutils.event_handler import EventHandler

ehandler = EventHandler()

@ehandler.on(command="example", outgoing=True)
async def example(event):
    target_repo = "prototype74/HyperUBot"
    releases = getData(target_repo)
    release = getReleaseData(releases, 0)  # get latest release
    text = f"Latest release from {target_repo}\n\n"
    text += f"URL: {release['html_url']}\n"
    text += f"Tag: {release['tag_name']}\n"
    text += f"Name: {release['name']}\n"
    text += f"Published: {release['published_at']}"
    await event.edit(text)
    return
```

There are a lot of helper functions in `git_api` which makes it easier to get the `author`, `release tag` etc. from a GitHub Release. All helper functions are pretty much self-explained and don't need to be explained here. Check out the [API](https://github.com/prototype74/HyperUBot/blob/master/userbot/include/git_api.py) instead.

> **Note**: `getData()` and `getLatestData()` do send request to GitHub's API Server. The API Server has a [rate limit](https://docs.github.com/en/rest/overview/resources-in-the-rest-api#rate-limiting ) which allow unauthenticated requests up to 60 requests per hour. If the API limit has been exceeded you will not be able to get data until the next hour

## userbot.include.language_processor

### 1. getBotLangCode()

**Syntax**:
```python
def getBotLangCode() -> str
```

**Description**:
> Get the current bot language code from bot configuration. Default is `en` if config `UBOT_LANG` doesn't exist

**Arguments**:
> `None`

**Returns**:
> the bot language code e.g. `en`

**Example usage**:
```python
from userbot.include.language_processor import getBotLangCode
from userbot.sysutils.event_handler import EventHandler

ehandler = EventHandler()

@ehandler.on(command="example", outgoing=True)
async def example(event):
    await event.edit(f"The current bot lang code is '{getBotLangCode()}'")
    return
```

### 2. getBotLang()

**Syntax**:
```python
def getBotLang() -> str
```

**Description**:
> Get the current bot language if language pack has `NAME` attribute

**Arguments**:
> `None`

**Returns**:
> the bot language e.g. `English` else `Unknown`

**Example usage**:
```python
from userbot.include.language_processor import getBotLang
from userbot.sysutils.event_handler import EventHandler

ehandler = EventHandler()

@ehandler.on(command="example", outgoing=True)
async def example(event):
    await event.edit(f"The current bot language is '{getBotLang()}'")
    return
```

## userbot.include.pip_utils

### 1. checkPkgByDist()

**Syntax**:
```python
def checkPkgByDist(dist_name: str) -> bool
```

**Description**:
> Check if given distribution name (not import name) is installed

**Arguments**:
> _**dist_name (string)**: name of distribution_

**Returns**:
> `True` if distribution is installed else `False`

**Example usage**:
```python
import userbot.include.pip_utils as pip
from userbot.sysutils.event_handler import EventHandler

ehandler = EventHandler()

# check if requests package does exist
if not pip.checkPkgByDist("requests"):
    raise ModuleNotFoundError("requests package not installed")

import requests  # noqa: E402


@ehandler.on(command="example", outgoing=True)
async def example(event):
    req = requests.get("https://github.com/prototype74/HyperUBot")
    if req.status_code == 200:
        await event.edit("HyperUBot's repo is online!")
    elif req.status_code == 404:
        await event.edit("Repo doesn't exist :(")
    elif req.status_code == 503:
        await event.edit("GitHub server is not reachable :'(")
    return
```

### 2. checkPkgByImport()

**Syntax**:
```python
def checkPkgByImport(import_name: str) -> bool
```

**Description**:
> Checks if the importable name of the distribution exists

**Arguments**:
> _**import_name (string)**: name of importable package_

**Returns**:
> `True` if name is importable else `False`

**Example usage**:
```python
import userbot.include.pip_utils as pip
from userbot.sysutils.event_handler import EventHandler

ehandler = EventHandler()

# check if requests package does exist
if not pip.checkPkgByImport("requests"):
    raise ModuleNotFoundError("requests package not installed")

import requests  # noqa: E402


@ehandler.on(command="example", outgoing=True)
async def example(event):
    req = requests.get("https://github.com/prototype74/HyperUBot")
    if req.status_code == 200:
        await event.edit("HyperUBot's repo is online!")
    elif req.status_code == 404:
        await event.edit("Repo doesn't exist :(")
    elif req.status_code == 503:
        await event.edit("GitHub server is not reachable :'(")
    return
```

### 3. getVersionFromDist()

**Syntax**:
```python
def getVersionFromDist(dist_name)
```

**Description**:
> Get the version of the distribution

**Arguments**:
> _**dist_name (string)**: name of distribution_

**Returns**:
> version as string else `None`

**Example usage**:
```python
import userbot.include.pip_utils as pip
from userbot.sysutils.event_handler import EventHandler
from userbot.sysutils.sys_funcs import verAsTuple

ehandler = EventHandler()

# check if requests package does exist
if pip.checkPkgByImport("requests"):
    # get the package version
    requests_version = pip.getVersionFromDist("requests")
    if verAsTuple(requests_version) < (1, 2, 3):  # requires at least v1.2.3
        raise ValueError("requests package is outdated. Please update "
                         "to at least v1.2.3!")

import requests  # noqa: E402


@ehandler.on(command="example", outgoing=True)
async def example(event):
    req = requests.get("https://github.com/prototype74/HyperUBot")
    if req.status_code == 200:
        await event.edit("HyperUBot's repo is online!")
    elif req.status_code == 404:
        await event.edit("Repo doesn't exist :(")
    elif req.status_code == 503:
        await event.edit("GitHub server is not reachable :'(")
    return
```

### 4. installPkg()

**Syntax**:
```python
def installPkg(dist_name, upgrade: bool = False) -> bool
```

**Description**:
> Allow the modules to install/upgrade a distribution. Please don't call `installPkg()` unnecessarily as it will spam the terminal logger much. Always check first if it's actually required to install/upgrade a pip package with `checkPkgByDist()` or `checkPkgByImport()` alongside with `getVersionFromDist()`. By this, it will keep the start of HyperUBot fast as it should be.

**Arguments**:
> _**dist_name (string)**: name of distribution_\
> _**upgrade (bool)**: if the distribution should be upgarded instead. Default set to `False`_

**Returns**:
> `True` if installation was successful or not required else `False` if errors occurred

**Example usage**:
```python
import userbot.include.pip_utils as pip
from userbot.sysutils.event_handler import EventHandler
from userbot.sysutils.sys_funcs import verAsTuple

ehandler = EventHandler()

# check if requests package does exist
if pip.checkPkgByImport("requests"):
    requests_version = pip.getVersionFromDist("requests")
    # get the package version
    if verAsTuple(requests_version) < (1, 2, 3):  # requires at least v1.2.3
        # upgrade the package!
        pip.installPkg("requests", upgrade=True)
else:
    # install the package
    pip.installPkg("requests")

import requests  # noqa: E402


@ehandler.on(command="example", outgoing=True)
async def example(event):
    req = requests.get("https://github.com/prototype74/HyperUBot")
    if req.status_code == 200:
        await event.edit("HyperUBot's repo is online!")
    elif req.status_code == 404:
        await event.edit("Repo doesn't exist :(")
    elif req.status_code == 503:
        await event.edit("GitHub server is not reachable :'(")
    return
```

# userbot.sysutils.*

## userbot.sysutils.colors

### 1. setColorText()

**Syntax**:
```python
def setColorText(text: str, color: Color) -> str
```

**Description**:
> (Terminal only) Wrap the given text with a color

**Arguments**:
> _**text (string)**: any text_\
> _**color (Color)**: which color should be applied to `text`_

**Returns**:
> the colored text as string\
> _On Windows: else plain text if package `colorama` isn't installed_

**Example usage**:
```python
from userbot.sysutils.colors import setColorText, Color
from userbot.sysutils.event_handler import EventHandler

ehandler = EventHandler()


@ehandler.on(command="example", outgoing=True)
async def example(event):
    print(setColorText("Hello!", Color.BLUE))
    await event.edit("I just did print a colored text in your terminal!")
    return
```

### 2. setColorTextBG()

**Syntax**:
```python
def setColorTextBG(text: str, colorbg: ColorBG) -> str
```

**Description**:
> (Terminal only) Wrap the given text with a background color

**Arguments**:
> _**text (string)**: any text_\
> _**colorbg (ColorBG)**: which background color should be applied to `text`_

**Returns**:
> the colored background text as string\
> _On Windows: else plain text if package `colorama` isn't installed_

**Example usage**:
```python
from userbot.sysutils.colors import setColorTextBG, ColorBG
from userbot.sysutils.event_handler import EventHandler

ehandler = EventHandler()


@ehandler.on(command="example", outgoing=True)
async def example(event):
    print(setColorTextBG("Hello!", ColorBG.BLUE))
    await event.edit("I just did print a background colored "
                     "text in your terminal!")
    return
```

## userbot.sysutils.configuration

### 1. getConfig()

**Syntax**:
```python
def getConfig(config: str, default=None)
```

**Description**:
> Get a config from global configurations which were defined in `config.env`, `config.ini` or `config.py`

**Arguments**:
> _**config (string)**: name of the config e.g. `UBOT_LANG`_\
> _**default**: efault value to return if `config` doesn't exist. Default to `None`_

**Returns**:
> the value from config else `default` if config doesn't exist

**Example usage**:
```python
from userbot.sysutils.configuration import getConfig
from userbot.sysutils.event_handler import EventHandler

ehandler = EventHandler()


@ehandler.on(command="example", outgoing=True)
async def example(event):
    myConfig = getConfig("MYCUSTOMCONFIG")  # get your custom config
    await event.edit("This is my custom config: " + myConfig)
    return
```

## userbot.sysutils.registration

### 1. register_module_desc()

**Syntax**:
```python
def register_module_desc(description: str)
```

**Description**:
> Registers the description of a module which will be viewable in `.modules`

**Arguments**:
> _**description (string)**: (detailed) description of a module_

**Returns**:
> `None`

**Example usage**:
```python
from userbot.sysutils.event_handler import EventHandler
from userbot.sysutils.registration import register_module_desc

ehandler = EventHandler()


@ehandler.on(command="example", outgoing=True)
async def example(event):
    await event.edit("I'm an example!")
    return

register_module_desc("I'm an example module!")
```

### 2. register_module_info()

**Syntax**:
```python
def register_module_info(name: str, authors=None, version=None)
```

**Description**:
> Registers the information about a module which will be viewable in `.modules`

**Arguments**:
> _**name (string)**: name of module_\
> _**authors (string)**: name of author(s). Default to `None`_\
> _**version (string)**: version of module. Default to `None`_

**Returns**:
> `None`

**Example usage**:
```python
from userbot.sysutils.event_handler import EventHandler
from userbot.sysutils.registration import register_module_info

ehandler = EventHandler()


@ehandler.on(command="example", outgoing=True)
async def example(event):
    await event.edit("I'm an example!")
    return

register_module_info(
    name="Example",
    authors="Example",
    version="1.0"
)
```

### 3. register_cmd_usage()

**Syntax**:
```python
def register_cmd_usage(cmd: str, args=None, usage=None)
```

**Description**:
> Registers the usage of a command

**Arguments**:
> _**cmd (string)**: command/feature to register usage_\
> _**args (string)**: arguments of the command/feature. Default to `None`_\
> _**usage (string)**: usage of the command/feature. Default to `None`_

**Returns**:
> `None`

**Example usage**:
```python
from userbot.sysutils.event_handler import EventHandler
from userbot.sysutils.registration import register_cmd_usage

ehandler = EventHandler()


@ehandler.on(command="example", outgoing=True)
async def example(event):
    await event.edit("I'm an example!")
    return

register_cmd_usage("example", None, "Very example, wow.")
```

### 4. getRegisteredCMDs()

**Syntax**:
```python
def getRegisteredCMDs()
```

**Description**:
> Returns all registered commands in a sorted dictionary

**Arguments**:
> `None`

**Returns**:
> all registered commands in a sorted `dict`

**Example usage**:
```python
from userbot.sysutils.event_handler import EventHandler
from userbot.sysutils.registration import getRegisteredCMDs

ehandler = EventHandler()
MYCMD = "example"

if "example2" not in getRegisteredCMDs().keys():
    MYCMD = "example2"


@ehandler.on(command=MYCMD, outgoing=True)
async def example(event):
    await event.edit("I'm an example!")
    return
```

## userbot.sysutils.sys_funcs

### 1. strlist_to_list()

**Syntax**:
```python
def strlist_to_list(strlist: str) -> list
```

**Description**:
> Convert a string list to datatype `list`

**Arguments**:
> _**strlist (string)**: a string formatted list_

**Returns**:
> a real `list` from string

**Example usage**:
```python
from userbot.sysutils.sys_funcs import strlist_to_list

str_list = "['example', 4, 'example2' 1000]"
str_list = strlist_to_list(str_list)
for elem in str_list:
    print(elem)
```

### 2. str_to_bool()

**Syntax**:
```python
def str_to_bool(strbool: str) -> bool
```

**Description**:
> Convert a string boolean to datatype `bool`

**Arguments**:
> _**strbool (string)**: a string formatted boolean_

**Returns**:
> a real `bool` from string

**Example usage**:
```python
from userbot.sysutils.sys_funcs import str_to_bool

str_bool = str_to_bool("False")
if not str_bool:
    print("Very false")
```

### 3. isLinux()

**Syntax**:
```python
def isLinux() -> bool
```

**Description**:
> Check if HyperUBot is running on a Linux based device

**Arguments**:
> `None`

**Returns**:
> `True` if device runs a linux based system else `False`

**Example usage**:
```python
from userbot.sysutils.event_handler import EventHandler
from userbot.sysutils.registration import isLinux

ehandler = EventHandler()


@ehandler.on(command="example", outgoing=True)
async def example(event):
    if isLinux():
        await event.edit("I'm running on a Linux system!")
    else:
        await event.edit("¯\_(ツ)_/¯")
    return
```

### 4. isMacOS()

**Syntax**:
```python
def isMacOS() -> bool
```

**Description**:
> Check if HyperUBot is running on a macOS device

**Arguments**:
> `None`

**Returns**:
> `True` if device is running macOS else `False`

**Example usage**:
```python
from userbot.sysutils.event_handler import EventHandler
from userbot.sysutils.registration import isMacOS

ehandler = EventHandler()


@ehandler.on(command="example", outgoing=True)
async def example(event):
    if isMacOS():
        await event.edit("I'm running on an Apple OS!")
    else:
        await event.edit("Nope my OS is not from Apple")
    return
```

### 5. isWindows()

**Syntax**:
```python
def isWindows() -> bool
```

**Description**:
> Check if HyperUBot is running on a Windows device

**Arguments**:
> `None`

**Returns**:
> `True` if device is running Windows else `False`

**Example usage**:
```python
from userbot.sysutils.event_handler import EventHandler
from userbot.sysutils.registration import isWindows

ehandler = EventHandler()


@ehandler.on(command="example", outgoing=True)
async def example(event):
    if isWindows():
        await event.edit("Windows forever!")
    else:
        await event.edit("I'm sorry Microsoft :/")
    return
```

### 6. isAndroid()

**Syntax**:
```python
def isAndroid() -> bool
```

**Description**:
> Check if HyperUBot is running on an Android device

**Arguments**:
> `None`

**Returns**:
> `True` if device is running Android else `False`

**Example usage**:
```python
from userbot.sysutils.event_handler import EventHandler
from userbot.sysutils.registration import isAndroid

ehandler = EventHandler()


@ehandler.on(command="example", outgoing=True)
async def example(event):
    if isAndroid():
        await event.edit("Hello Google!")
    else:
        await event.edit("Not Google?")
    return
```

### 7. isWSL()

**Syntax**:
```python
def isWSL() -> bool
```

**Description**:
> Check if HyperUBot is running on Windows Subsystem for Linux (2), a feature Windows 10 does offer.

**Arguments**:
> `None`

**Returns**:
> `True` if HyperUBot is running on WSL else `False`

**Example usage**:
```python
from userbot.sysutils.event_handler import EventHandler
from userbot.sysutils.registration import isWSL

ehandler = EventHandler()


@ehandler.on(command="example", outgoing=True)
async def example(event):
    if isWSL():
        await event.edit("Hi Linux, I'm Windows!")
    else:
        await event.edit("No? ok...")
    return
```

### 8. getDistro()

**Syntax**:
```python
def getDistro() -> str
```

**Description**:
> Try to get the name of the current running distro. Works on Linux based Systems only.

**Arguments**:
> `None`

**Returns**:
> the name of the distro else an empty string

**Example usage**:
```python
from userbot.sysutils.event_handler import EventHandler
from userbot.sysutils.registration import getDistro

ehandler = EventHandler()


@ehandler.on(command="example", outgoing=True)
async def example(event):
    await event.edit(f"The name of my distro is {getDistro()}")
    return
```

### 9. os_name()

**Syntax**:
```python
def getDistro() -> str
```

**Description**:
> Get and return the name of the current operating system. Might return an empty string if OS is unknown.

**Arguments**:
> `None`

**Returns**:
> the name of the current operating system

**Example usage**:
```python
from userbot.sysutils.event_handler import EventHandler
from userbot.sysutils.registration import os_name

ehandler = EventHandler()


@ehandler.on(command="example", outgoing=True)
async def example(event):
    await event.edit(f"I'm running on {os_name()}")
    return
```

### 10. verAsTuple()

**Syntax**:
```python
def verAsTuple(version: str) -> tuple
```

**Description**:
> Converts a version string to a version tuple. String should be 'well-formed' e.g. `1.2.3` or `1.2.3-beta`. Useful to compare 2 different (or equal) versions for a possible case (e.g. limit a feature to a minimum required version)

**Arguments**:
> _**version (string)**: a 'well-formed' version as string_

**Returns**:
> the version as `tuple` if string is well-formed else an empty `tuple`

**Example usage**:
```python
from userbot.sysutils.event_handler import EventHandler
from userbot.sysutils.sys_funcs import verAsTuple

ehandler = EventHandler()
MY_VERSION = "2.5"

if verAsTuple(MY_VERSION) >= (2, 5):
    import xyz_module as my_module
else:
    import xyz_module_old as my_module


@ehandler.on(command="example", outgoing=True)
async def example(event):
    await event.edit(my_module.function())
    return
```

### 11. botVerAsTuple()

**Syntax**:
```python
def botVerAsTuple() -> tuple
```

**Description**:
> Get the version of HyperUBot as `tuple`. It converts the version with the function `verAsTuple()`

**Arguments**:
> `None`

**Returns**:
> the version of HyperUBot as `tuple`

**Example usage**:
```python
from userbot.sysutils.sys_funcs import botVerAsTuple

if botVerAsTuple() >= (6, 0, 0):
    from userbot.sysutils.sys_funcs import strlist_to_list
else:
    from userbot.include.aux_funcs import strlist_to_list

str_list = "['example', 4, 'example2' 1000]"
str_list = strlist_to_list(str_list)
for elem in str_list:
    print(elem)
```

### 12. requiredVersion()

**Syntax**:
```python
def requiredVersion(min_ver: str, max_ver: str, empty_func: bool = False)
```

**Description**:
> Wraps a given function and returns it only if current HyperUBot version is between min and max version. If version does not match required versions, a non callable type (`None`) will be returned instead. Ideal if you want to limit your functions or features to certain versions only

**Arguments**:
> _**min_ver (string)**: minimum required version_\
> _**max_ver (string)**: maximum required version_\
> _**empty_func (bool)**: if a callable empty function should be returned instead of `None`_

**Returns**:
> a callable function with it's original content else depending on `empty_func` a callable empty function or `None`

**Example usage**:
```python
from userbot.sysutils.event_handler import EventHandler
from userbot.sysutils.registration import (register_cmd_usage,
                                           register_module_desc,
                                           register_module_info)
from userbot.sysutils.sys_funcs import (botVerAsTuple,  # import bot version
                                        requiredVersion, # import requiredVersion
                                        verAsTuple)  # convert string version to tuple
from logging import getLogger

log = getLogger(__name__)
ehandler = EventHandler(log)

# Add to handler if HyperUBot version is between 4.0.0 and 5.0.0
@ehandler.on(command="example", outgoing=True)
@requiredVersion("4.0.0", "5.0.0")
async def example(event):
    await event.edit("I'm an example function!")
    return


@ehandler.on(command="example2", outgoing=True)
@requiredVersion("5.0.2", "5.0.2")  # version should match exactly v5.0.2
async def example2(event):
    await event.edit("I'm an example2 function!")
    return


# Register usages only if HyperUBot version match required versions
if verAsTuple("4.0.0") >= botVerAsTuple() and \
   verAsTuple("5.0.0") <= botVerAsTuple():
    register_cmd_usage("example", None, "Very example, wow.")
if verAsTuple("5.0.2") == botVerAsTuple():
    register_cmd_usage("example2", None, "Very much example, very wow.")

register_module_desc("I'm an example module!")
register_module_info(
    name="Example",
    authors="Example",
    version="1.0"
)
```
