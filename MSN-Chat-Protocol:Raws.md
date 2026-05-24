# IRC8 Raws

Only the placeholders below are expanded in the tables on this page. All other placeholders are left as-is.

| Token | Meaning |
| --- | --- |
| `%h` | hostname |
| `%n` | nickname |
| `%u` | userhost |
| `%o` | object |
| `%c` | channel |

## Command raws

### Server/User text raws

| Category | Raw format |
| --- | --- |
| Notice | `:<hostname> NOTICE %a :%s` |
| Notice | `:<hostname> NOTICE %a :Highest connection count: %d` |
| Notice | `:<hostname> NOTICE %a :*** Your host is <hostname>, running version %v` |
| Misc | `:<hostname> YESMIC` |
| Quit | `:<userhost> QUIT :%t` |
| Topic | `:<userhost> TOPIC <channel> :%p` |
| Topic | `:<userhost> TOPIC <channel> :%s` |
| Notice | `:<userhost> NOTICE %a :%p` |
| Notice | `:<channel> NOTICE %a :%p` |
| Notice | `:<userhost> NOTICE %a :%s` |
| Notice | `:<userhost> NOTICE <channel> :%p` |
| Notice | `:<channel> NOTICE <channel> :%p` |
| Notice | `:<userhost> NOTICE <channel> :%s` |
| Message | `:<userhost> PRIVMSG %a :%p` |
| Message | `:<channel> PRIVMSG %a :%p` |
| Message | `:<userhost> PRIVMSG %a :%s` |
| Message | `:<userhost> PRIVMSG <channel> :%p` |
| Message | `:<channel> PRIVMSG <channel> :%p` |
| Message | `:<userhost> PRIVMSG <channel> :%s` |
| Knock | `:<userhost> KNOCK <channel> %d` |
| Pong | `:<hostname> PONG <hostname> PING` |
| Host line | `:<hostname>` |
| Part | `:<userhost> PART <channel>` |
| Nick | `:%t!%i NICK :<nickname>` |
| Kill | `:System KILL %s :%t` |
| Kill | `:System KILL %a :%t` |
| Kick | `:System KICK <channel> %s :%s` |
| Kick | `:<userhost> KICK <channel> %s :%s` |
| Join | `:<userhost> JOIN :<channel>` |
| Invite | `:<userhost> INVITE %a :%s` |

### Server/User mode raws

| Scope | Raw format |
| --- | --- |
| Channel mode | `:<userhost> MODE <channel> -l` |
| Channel mode | `:<userhost> MODE <channel> +l %d` |
| Channel mode | `:<userhost> MODE <channel> -b %p` |
| Channel mode | `:<userhost> MODE <channel> +b %p` |
| Channel mode | `:<userhost> MODE <channel> -u %s` |
| Channel mode | `:<userhost> MODE <channel> +u %s` |
| Channel mode | `:<userhost> MODE <channel> -v %s` |
| Channel mode | `:<userhost> MODE <channel> +v %s` |
| Channel mode | `:<userhost> MODE <channel> -o %s` |
| Channel mode | `:<userhost> MODE <channel> +o %s` |
| Channel mode | `:<userhost> MODE <channel> -q %s` |
| Channel mode | `:<userhost> MODE <channel> +q %s` |
| Channel mode | `:<userhost> MODE <channel> -h %p` |
| Channel mode | `:<userhost> MODE <channel> +h %p` |
| Channel mode | `:<userhost> MODE <channel> -k %p` |
| Channel mode | `:<userhost> MODE <channel> +k %p` |
| Other Mode | `:%s MODE %s :%s%s` |
| Other Mode | `:<userhost> MODE %s %s%s` |

### Object and extended command raws

| Command | Raw format |
| --- | --- |
| Whisper action | `:<userhost> PRIVMSG <object> :ACTION whispers to %v: %v` |
| Whisper | `:<userhost> WHISPER <object> %v :%v` |
| Silence | `:<nickname> SILENCE -%w` |
| Silence | `:<nickname> SILENCE +%w%a` |
| Request | `:<userhost> REQUEST <object> <object> %v :%v` |
| Request | `:<userhost> REQUEST <object> %v :%v` |
| Reply | `:<userhost> REPLY <object> <object> %v :%v` |
| Reply | `:<userhost> REPLY <object> %v :%v` |
| Property | `:<userhost> PROP <object> %s :%es` |
| Message | `:<userhost> PRIVMSG <object> :%v` |
| Pong | `:<object> PONG <object> :%es` |
| Notice | `:<userhost> NOTICE <object> :%v` |
| Kill | `:<userhost> KILL %w :%s` |
| Kill | `:<userhost> KILL %es :%s` |
| Kick | `:<hostname> KICK <object> <object> :%s` |
| Data | `:<userhost> DATA <object> <object> %v :%v` |
| Data | `:<userhost> DATA <object> %v :%v` |

## Raw numerics

Each numeric appears once below. Where the source documented multiple variants, the description consolidates them and the example keeps the angle-bracket style.

| Numeric | Description | Example raw |
| --- | --- | --- |
| 001 | Welcome message | `:<hostname> 001 <nickname> :Welcome to the %s server <nickname>` |
| 002 | Server host and version | `:<hostname> 002 <nickname> :Your host is <hostname>, running version %d.%d.%d` |
| 003 | Server creation time | `:<hostname> 003 <nickname> :This server was created %s at %s PDT` |
| 004 | Server info and supported modes | `:<hostname> 004 <nickname> <hostname> %d.%d.%d aioxz abcdefhiklmnoprstuvxyz` |
| 221 | User mode is | `:<hostname> 221 <nickname> <modes>` |
| 251 | User and server counts | `:<hostname> 251 <nickname> :There are %d users and %d invisible on %d servers` |
| 252 | IRC operators online | `:<hostname> 252 <nickname> %d :operator(s) online` |
| 253 | Unknown connections | `:<hostname> 253 <nickname> %d :unknown connection(s)` |
| 254 | Channels formed | `:<hostname> 254 <nickname> %d :channels formed` |
| 255 | Client and server totals | `:<hostname> 255 <nickname> :I have %d clients and %d servers` |
| 256 | Administrative info header | `:<hostname> 256 <nickname> :Administrative info about <hostname>` |
| 257 | Administrative info line | `:<hostname> 257 <nickname> :<message>` |
| 258 | Administrative info line | `:<hostname> 258 <nickname> :<message>` |
| 259 | Administrative contact email | `:<hostname> 259 <nickname> :<email>` |
| 265 | Current and max local users | `:<hostname> 265 <nickname> :Current local users: %d Max: %d` |
| 266 | Current and max global users | `:<hostname> 266 <nickname> :Current global users: %d Max: %d` |
| 271 | Silence list entry | `:<hostname> 271 <nickname> <nickname> :%w%a` |
| 272 | End of silence list | `:<hostname> 272 <nickname> :End of Silence List` |
| 301 | Away message | `:<hostname> 301 <nickname> <object> :%s` |
| 302 | Userhost reply | `:<hostname> 302 <nickname> :%s` |
| 303 | ISON reply | `:<hostname> 303 <nickname> :%s` |
| 305 | User no longer away | `:<hostname> 305 <nickname> :You are no longer marked as being away` |
| 306 | User marked away | `:<hostname> 306 <nickname> :You have been marked as being away` |
| 311 | WHOIS user info | `:<hostname> 311 <nickname> %s %z * :%s` |
| 312 | WHOIS server info | `:<hostname> 312 <nickname> %s %s :%s` |
| 313 | WHOIS operator/admin status | `:<hostname> 313 <nickname> %s :is an IRC administrator` |
| 315 | End of WHO list | `:<hostname> 315 <nickname> <criteria> :End of /WHO list` |
| 317 | WHOIS idle and signon time | `:<hostname> 317 <nickname> %s %d %d :seconds idle, signon time` |
| 318 | End of WHOIS list | `:<hostname> 318 <nickname> %es :End of /WHOIS list` |
| 319 | WHOIS channel list | `:<hostname> 319 <nickname> %s :%s` |
| 320 | WHOIS IP info | `:<hostname> 320 <nickname> %s :from IP %i` |
| 321 | LIST header | `:<hostname> 321 <nickname> Channel :Users Name` |
| 322 | LIST entry | `:<hostname> 322 <nickname> %s %d :%s` |
| 323 | End of LIST | `:<hostname> 323 <nickname> :End of /LIST` |
| 324 | Channel mode reply | `:<hostname> 324 <nickname> <channel> +<modes>` |
| 331 | No topic is set | `:<hostname> 331 <nickname> <channel> :No topic is set` |
| 332 | Topic reply | `:<hostname> 332 <nickname> <channel> :<topic>` |
| 351 | Version reply | `:<hostname> 351 <nickname> <version> <hostname> :<hostname> <short-version>` |
| 352 | WHO reply | `:<hostname> 352 <nickname> <channel> <user> <host> <server> <nick> <status> :<hop-count> <real-name>` |
| 353 | NAMES reply | `:<hostname> 353 <nickname> <channel-type> <channel> :<names>` |
| 364 | LINKS reply entry | `:<hostname> 364 <nickname> <mask> <hostname> :<hop-count> P0 <server-info>` |
| 365 | End of LINKS list | `:<hostname> 365 <nickname> <mask> :End of /LINKS list.` |
| 366 | End of NAMES list | `:<hostname> 366 <nickname> <channel> :End of /NAMES list.` |
| 367 | Channel ban list entry | `:<hostname> 367 <nickname> <channel> %s` |
| 368 | End of channel ban list | `:<hostname> 368 <nickname> <channel> :End of Channel Ban List` |
| 371 | INFO reply | `:<hostname> 371 <nickname> :<message>` |
| 372 | MOTD line | `:<hostname> 372 <nickname> :- <message>` |
| 374 | End of INFO list | `:<hostname> 374 <nickname> :End of /INFO list` |
| 375 | MOTD start | `:<hostname> 375 <nickname> :- <hostname> Message of the Day -` |
| 376 | End of MOTD | `:<hostname> 376 <nickname> :End of /MOTD command` |
| 381 | You are now an IRC operator | `:<hostname> 381 <nickname> :You are now an IRC operator` |
| 386 | You are now an IRC administrator | `:<hostname> 386 <nickname> :You are now an IRC administrator` |
| 391 | TIME reply | `:<hostname> 391 <nickname> <hostname> :<time>` |
| 401 | No such nick/channel | `:<hostname> 401 <nickname> %es :No such nick/channel` |
| 402 | No such server | `:<hostname> 402 <nickname> %s :No such server` |
| 403 | No such channel | `:<hostname> 403 <nickname> %es :No such channel` |
| 404 | Cannot send to channel | `:<hostname> 404 <nickname> %s :Cannot send to channel` |
| 405 | Too many channels joined | `:<hostname> 405 <nickname> %s :You have joined too many channels` |
| 407 | Too many targets | `:<hostname> 407 <nickname> :Too many targets` |
| 409 | No origin specified | `:<hostname> 409 <nickname> :No origin specified` |
| 411 | No recipient given | `:<hostname> 411 <nickname> :No recipient given (%s)` |
| 412 | No text to send | `:<hostname> 412 <nickname> :No text to send (%s)` |
| 421 | Unknown command | `:<hostname> 421 <nickname> %s :Unknown command` |
| 422 | MOTD file is missing | `:<hostname> 422 <nickname> :MOTD File is missing` |
| 423 | No administrative info available | `:<hostname> 423 <nickname> <hostname> :No administrative info available` |
| 432 | Erroneous nickname | `:<hostname> 432 <nickname> :Erroneous nickname` |
| 433 | Nickname already in use | `:<hostname> 433 %q %s :Nickname is already in use.` |
| 438 | Nick change too fast | `:<hostname> 438 <nickname> %s :Nick change too fast. Please wait %d seconds.` |
| 439 | Nick changes not permitted | `:<hostname> 439 <nickname> %s :Nick name changes not permitted.` |
| 440 | Nickname is registered | `:<hostname> 440 <nickname> %s :Nick name is registered.` |
| 441 | Target not on that channel | `:<hostname> 441 <nickname> <object> <object> :They aren't on that channel` |
| 442 | You're not on that channel | `:<hostname> 442 <nickname> %s :You're not on that channel` |
| 443 | User already on channel | `:<hostname> 443 <nickname> <channel> <nickname> :is already on channel` |
| 446 | USERS has been disabled | `:<hostname> 446 <nickname> :USERS has been disabled` |
| 451 | You have not registered | `:<hostname> 451 <nickname> :You have not registered` |
| 461 | Not enough parameters | `:<hostname> 461 <nickname> %s :Not enough parameters` |
| 462 | You may not reregister | `:<hostname> 462 <nickname> :You may not reregister` |
| 467 | Channel key already set | `:<hostname> 467 <nickname> %s :Channel key already set` |
| 471 | Cannot join channel (+l) | `:<hostname> 471 <nickname> %s :Cannot join channel (+l)` |
| 472 | Unknown mode character | `:<hostname> 472 <nickname> %l :is unknown mode char to me` |
| 473 | Cannot join channel (+i) | `:<hostname> 473 <nickname> %s :Cannot join channel (+i)` |
| 474 | Cannot join channel (generic restriction, including +b) | `:<hostname> 474 <nickname> %s :Cannot join channel (%s)` |
| 475 | Cannot join channel (+k) | `:<hostname> 475 <nickname> %s :Cannot join channel (+k)` |
| 481 | Not an IRC operator | `:<hostname> 481 <nickname> :Permission Denied - You're not an IRC operator` |
| 482 | Not channel operator | `:<hostname> 482 <nickname> %s :You're not channel operator` |
| 485 | Not channel owner | `:<hostname> 485 <nickname> %s :You're not channel owner` |
| 501 | Unknown MODE flag | `:<hostname> 501 <nickname> :Unknown MODE flag` |
| 502 | Can't change mode for other users | `:<hostname> 502 <nickname> :Cant change mode for other users` |
| 512 | Silence list full | `:<hostname> 512 <nickname> %s :Your silence list is full` |
| 550 | Cannot join extended channel | `:<hostname> 550 <nickname> %s :Cannot join extended channel.` |
| 551 | Cannot use extended nick | `:<hostname> 551 <nickname> %s :Cannot use extended nick.` |
| 552 | Cannot join dynamic channel | `:<hostname> 552 <nickname> %s :Cannot join dynamic channels due to admin restriction.` |
| 553 | Cannot create dynamic channel | `:<hostname> 553 <nickname> %s :Cannot create dynamic channels due to admin restriction.` |
| 554 | Command not supported | `:<hostname> 554 <nickname> %s :Command not supported.` |
| 555 | Server option not supported | `:<hostname> 555 <nickname> %s :Server option for this command is not supported.` |
| 556 | Only authenticated users may join | `:<hostname> 556 <nickname> %s :Only authenticated users may join channel.` |
| 557 | Command aborted to prevent buffer overflow | `:<hostname> 557 <nickname> :Command aborted to prevent output buffer overflow.` |
| 613 | `/finds` reply (room found) | `:<hostname> 613 <nickname> :<server> <port>` |
| 629 | You are now an IRC guide | `:<hostname> 629 <nickname> :You are now an IRC guide` |
| 641 | `/findu` reply header | `:<hostname> 641 <nickname> :Nick Server Channel` |
| 642 | `/findu` reply entry | `:<hostname> 642 <nickname> <found-nick> <server> <channel>` |
| 643 | End of `/findu` reply | `:<hostname> 643 <nickname> :End of /FINDU` |
| 671 | WHOIS secure connection | `:<hostname> 671 <nickname> <target-user> :is using a secure connection` |
| 701 | Category not found | `:<hostname> 701 <nickname> :Category not found` |
| 702 | `/finds` reply (room not found) | `:<hostname> 702 <nickname> :Channel not found` |
| 703 | Server down, retry later | `:<hostname> 703 <nickname> :Server down. Retry later.` |
| 705 | `/finds` reply (room already exists) | `:<hostname> 705 <nickname> :Channel with same name exists` |
| 706 | Invalid room name | `:<hostname> 706 <nickname> :Channel name is not valid` |
| 708 | Input flooding | `:<hostname> 708 <nickname> :Input flooding. Closing link.` |
| 709 | `/findu` reply (nickname not found) | `:<hostname> 709 <nickname> :Nickname not found` |
| 800 | IRCX support info | `:<hostname> 800 <nickname> %d 0 %s %d %s` |
| 801 | Access entry added | `:<hostname> 801 <nickname> <object> %s %w %d %q :%s` |
| 802 | Access entry deleted | `:<hostname> 802 <nickname> <object> %s %w` |
| 803 | Start of access list | `:<hostname> 803 <nickname> <object> :Start of access entries` |
| 804 | Access list entry | `:<hostname> 804 <nickname> <object> %s %w %d %q :%s` |
| 805 | End of access list | `:<hostname> 805 <nickname> <object> :End of access entries` |
| 806 | Access-related reply entry | `:<hostname> 806 <nickname> %s %w` |
| 807 | Access-related reply entry | `:<hostname> 807 <nickname> %s %w` |
| 808 | Start of events list | `:<hostname> 808 <nickname> %s :Start of events` |
| 809 | Event list entry | `:<hostname> 809 <nickname> %s %w` |
| 810 | End of events list | `:<hostname> 810 <nickname> %s :End of events` |
| 811 | Start of ListX | `:<hostname> 811 <nickname> :Start of ListX` |
| 812 | ListX entry | `:<hostname> 812 <nickname> <object> +%s %d %d :%s` |
| 813 | ListX status line | `:<hostname> 813 <nickname> :%s` |
| 816 | ListX truncated | `:<hostname> 816 <nickname> :Truncation of ListX` |
| 817 | End of ListX | `:<hostname> 817 <nickname> :End of ListX` |
| 818 | Property reply | `:<hostname> 818 <nickname> <object> %s :%s` |
| 819 | End of properties | `:<hostname> 819 <nickname> <object> :End of properties` |
| 820 | Access cleared | `:<hostname> 820 <nickname> <object> %s :Clear` |
| 821 | User returning from away | `:<userhost> 821 :User unaway` |
| 822 | User going away | `:<userhost> 822 :<reason>` |
| 851 | Reveal reply | `:<hostname> 851 <nickname> %s %s %s %s :%s` |
| 852 | End of reveal list | `:<hostname> 852 <nickname> :End of ListX` |
| 900 | Bad command | `:<hostname> 900 <nickname> %s :Bad command` |
| 901 | Too many arguments | `:<hostname> 901 <nickname> %s :Too many arguments` |
| 902 | Bad function / badly formed parameters | `:<hostname> 902 <nickname> %s :Bad function` |
| 903 | Bad level | `:<hostname> 903 <nickname> %s :Bad level` |
| 904 | Bad tag specified | `:<hostname> 904 <nickname> %s :Bad tag specified` |
| 905 | Bad property specified | `:<hostname> 905 <nickname> %s :Bad property specified` |
| 906 | Bad value specified / non-subscriber mode target | `:<hostname> 906 <nickname> %s :Bad value specified` |
| 907 | Not enough resources | `:<hostname> 907 <nickname> :Not enough resources` |
| 908 | No permissions to perform command | `:<hostname> 908 <nickname> :No permissions to perform command` |
| 909 | Already authenticated | `:<hostname> 909 <nickname> %s :Already authenticated` |
| 910 | Authentication failed / Gatekeeper authentication failed | `:<hostname> 910 <nickname> %s :Authentication failed` |
| 911 | Authentication suspended for this IP | `:<hostname> 911 <nickname> %s :Authentication suspended for this IP` |
| 912 | Unsupported authentication package | `:<hostname> 912 <nickname> %s :Unsupported authentication package` |
| 913 | No access | `:<hostname> 913 <nickname> %s :No access` |
| 914 | Duplicate access entry | `:<hostname> 914 <nickname> :Duplicate access entry` |
| 915 | Unknown access entry | `:<hostname> 915 <nickname> :Unknown access entry` |
| 916 | Too many access entries | `:<hostname> 916 <nickname> :Too many access entries` |
| 917 | Cannot delete access entry | `:<hostname> 917 <nickname> :Can not delete access entry` |
| 918 | Duplicate event entry | `:<hostname> 918 <nickname> %s %w :Duplicate event entry` |
| 919 | Unknown event entry | `:<hostname> 919 <nickname> %s %w :Unknown event entry` |
| 920 | No such event | `:<hostname> 920 <nickname> %s :No such event` |
| 921 | Too many events specified | `:<hostname> 921 <nickname> %s :Too many events specified` |
| 922 | Entries not cleared due to security | `:<hostname> 922 <nickname> :Some entries not cleared due to security` |
| 923 | Whispers not permitted | `:<hostname> 923 <nickname> %s :Does not permit whispers` |
| 924 | No such object found / invalid target | `:<hostname> 924 <nickname> %s :No such object found` |
| 925 | Command not supported by object | `:<hostname> 925 <nickname> %s :Command not supported by object` |
| 926 | Channel already exists | `:<hostname> 926 <nickname> %s :Channel already exists.` |
| 927 | Already in the channel / room | `:<hostname> 927 <nickname> %s :Already in the channel.` |
| 928 | You're not in a channel | `:<hostname> 928 <nickname> :You're not in a channel` |
| 929 | Cannot join standard channel with extended nick | `:<hostname> 929 <nickname> %s :Can not join standard channel with extended nick.` |
| 930 | Cannot message non-IRCX users with extended nick | `:<hostname> 930 <nickname> %s :Can not message non-IRCX users while using extended nick.` |
| 932 | Profanity not permitted | `:<hostname> 932 <nickname> <target> <badword> :Profanity not permitted` |
| 934 | Channel closed by server | `:<hostname> 934 <nickname> <channel> :Channel moved due to regroup` |
| 999 | Unknown error code | `:<hostname> 999 <nickname> :Unknown error code %d` |

## Network ban notice raws

| Raw format |
| --- |
| `:<hostname> NOTICE <nickname> :No network bans defined.` |
| `:<hostname> NOTICE <nickname> :Network ban [%mv@%mv] for reason (%v) by (%v).` |
| `:<hostname> NOTICE <nickname> :Unknown network ban [%mv@%mv].` |
| `:<hostname> NOTICE <nickname> :Duplicate network ban [%mv@%mv].` |
| `:<hostname> NOTICE <nickname> :Deleted network ban [%mv@%mv] for reason (%v).` |
| `:<hostname> NOTICE <nickname> :Adding network ban [%mv@%mv] for reason (%v).` |

## Event raws

### User, member, and channel events

| Event group | Raw format |
| --- | --- |
| User | `:%p EVENT %t USER MODE %eu %q` |
| User | `:%p EVENT %t USER NICK %eu` |
| User | `:%p EVENT %t USER KILL %eu :%s` |
| User | `:%p EVENT %t USER OUTPUT %eu` |
| User | `:%p EVENT %t USER INPUT %eu` |
| User | `:%p EVENT %t USER TIMEOUT %eu` |
| User | `:%p EVENT %t USER DISCONNECT %eu :%s` |
| User | `:%p EVENT %t USER LOGOFF %eu` |
| User | `:%p EVENT %t USER QUIT %eu :%s` |
| User | `:%p EVENT %t USER LOGON %eu %i:%d %q` |
| Member | `:%p EVENT %t MEMBER MODE <object> %eu %q %eu` |
| Member | `:%p EVENT %t MEMBER KICK <object> %eu %eu` |
| Member | `:%p EVENT %t MEMBER PART <object> %eu` |
| Member | `:%p EVENT %t MEMBER JOIN <object> %eu %q` |
| Channel | `:%p EVENT %t CHANNEL TOPIC <object> %eu :%s` |
| Channel | `:%p EVENT %t CHANNEL MODE <object> %q %eu` |
| Channel | `:<hostname> EVENT %t CHANNEL MERGE <object>` |
| Channel | `:<hostname> EVENT %t CHANNEL COLLISION <object>` |
| Channel | `:<hostname> EVENT %t CHANNEL DESTROY <object>` |
| Channel | `:%p EVENT %t CHANNEL CREATE <object> %q %eu` |

### Server, connect, and socket events

| Event group | Raw format |
| --- | --- |
| Server | `:<hostname> EVENT %t SERVER UNLINK %i:%d %s %s` |
| Server | `:<hostname> EVENT %t SERVER LINK %i:%d %s %s` |
| Connect | `:<hostname> EVENT %t CONNECT IPLIMIT %eu %d` |
| Connect | `:<hostname> EVENT %t CONNECT BANNED %eu %s` |
| Connect | `:<hostname> EVENT %t CONNECT NOACCESS %eu` |
| Connect | `:<hostname> EVENT %t CONNECT BADAUTH %eu %q %q` |
| Socket | `:<hostname> EVENT %t SOCKET FAKEDNS <channel> %s` |
| Socket | `:<hostname> EVENT %t SOCKET BADDNS <channel> %s` |
| Socket | `:<hostname> EVENT %t SOCKET CLOSE <channel> %d` |
| Socket | `:<hostname> EVENT %t SOCKET ACCEPT <channel>` |

## Closing link errors

| Code | Raw format |
| --- | --- |
| Generic | `ERROR :Closing Link: <nickname>[%s] (%s)` |
| 013 | `ERROR :Closing Link: <nickname>[%r] 013 (Out of resources)` |
| 012 | `ERROR :Closing Link: <nickname>[%r] 012 (Too many connections from your IP)` |
| 011 | `ERROR :Closing Link: <nickname>[%s] 011 (Ping timeout)` |
| 010 | `ERROR :Closing Link: <nickname>[%s] 010 (Quote exceeded)` |
| 009 | `ERROR :Closing Link: <nickname>[%s] 009 (Output Saturation)` |
| 008 | `ERROR :Closing Link: <nickname>[%s] 008 (Input flooding)` |
| 007 | `ERROR :Closing Link: <nickname>[%s] 007 (Killed by system operator)` |
| 006 | `ERROR :Closing Link: <nickname>[%s] 006 (Reverse DNS lookup failed)` |
| 005 | `ERROR :Closing Link: <nickname>[%s] 005 (Server shutdown by operator)` |
| 004 | `ERROR :Closing Link: <nickname>[%s] 004 (No new connections permitted)` |
| 003 | `ERROR :Closing Link: <nickname>[%s] 003 (No more connections)` |
| 002 | `ERROR :Closing Link: <nickname>[%s] 002 (No IRC clients permitted)` |
| 001 | `ERROR :Closing Link: <nickname>[%s] 001 (No Authorization)` |
