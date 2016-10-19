# Tagbot Tag Syntax

## Sender tags

| Tag         | Description                       | Example Usage            | Example Out                                            |
|-------------|-----------------------------------|--------------------------|--------------------------------------------------------|
| ${sname}    | The senders username              | Hi, ${sname}             | Hi, Mackan                                             |
| ${sid}      | The senders ID                    | ID: ${sid}               | ID: 141610251299454976                                 |
| ${sdiscrim} | The senders discriminator         | Disc: ${sdiscrim}        | Disc: 7196                                             |
| ${sstatus}  | The senders Status                | Status: ${sstatus}       | Status: idle                                           |
| ${sbot}     | If the sender is a bot            | Bot check: ${sbot}       | Bot check: false                                       |
| ${sender}   | The sender of the message         | Hi, ${sender}            | Hi, @Mackan                                            |
| ${sjoined}  | When the sender joined the server | You joined at ${sjoined} | You joined at Wed Apr 20 2016 19:26:23 GMT+0300 (EEST) |

## Message tags

| Tag      | Description                           | Example Usage          | Example Out                                            |
|----------|---------------------------------------|------------------------|--------------------------------------------------------|
| ${mtime} | The time of when the message was sent | Message sent: ${mtime} | Message sent: Wed Oct 19 2016 13:50:50 GMT+0300 (EEST) |
| ${mid}   | The ID of the message                 | ID: ${mid}             | ID: 238252617376071690                                 |

## Channel tags

| Tag          | Description      | Example Usage                  | Example Out                     |
|--------------|------------------|--------------------------------|---------------------------------|
| ${chanid}    | Channel ID       | ID: ${chanid}                  | ID: 172382467385196544          |
| ${channame}  | Channel Name     | Name: ${channame}              | Name: example                   |
| ${chantype}  | Channel Type     | This is a ${chantype} channel  | This is a text channel          |
| ${chanpos}   | Channel Position | Position: ${chanpos}           | Position: 0                     |
| ${chantopic} | Channel topic    | Topic in channel: ${chantopic} | Topic in channel: Example topic |

## Server tags

| Tag              | Description                           | Example Usage                           | Example Out                       |
|------------------|---------------------------------------|-----------------------------------------|-----------------------------------|
| ${serverregion}  | The region of the server              | Hosted in ${serverregion}               | Hosted in amsterdam               |
| ${servername}    | The name of the server                | This is server ${servername}            | This is server example            |
| ${serverid}      | The ID of the server                  | Server has id: ${serverid}              | Server has id: 172382467385196544 |
| ${servermembs}   | The amount of members in the server   | The server has ${servermembs} members!  | The server has 100 members!       |
| ${serverchans}   | The amount of channels the server has | The server has ${serverchans} channels! | The server has 10 channels!       |
| ${serverowner}   | The username of the server owner      | The server is owned by ${serverowner}   | The server is owned by Mackan     |
| ${serverdefchan} | The default channel of the server     | The default channel is ${serverdefchan} | The default channel is #general   |

## Mention tags

| Tag               | Description                               | Example Usage                  | Example Out                                            |
|-------------------|-------------------------------------------|--------------------------------|--------------------------------------------------------|
| ${mentionname}    | The mentioned users username              | Hi, ${mentionname}             | Hi, Mackan                                             |
| ${mentionid}      | The mentioned users ID                    | ID: ${mentionid}               | ID: 141610251299454976                                 |
| ${mentiondiscrim} | The mentioned users discriminator         | Disc: ${mentiondiscrim}        | Disc: 7196                                             |
| ${mentionstatus}  | The mentioned users Status                | Status: ${mentionstatus}       | Status: idle                                           |
| ${mentionbot}     | If the mentioned user is a bot            | Bot check: ${mentionbot}       | Bot check: false                                       |
| ${mention}        | The mentioned user                        | Hi, ${mention}                 | Hi, @Mackan                                            |
| ${mentionjoined}  | When the mentioned user joined the server | You joined at ${mentionjoined} | You joined at Wed Apr 20 2016 19:26:23 GMT+0300 (EEST) |

## Other tags

| Tag        | Description                                               | Example Usage                         | Example Out       |
|------------|-----------------------------------------------------------|---------------------------------------|-------------------|
| {choose()} | Chooses a random item from the list separated by ``|``    | I choose {choose(cats|dogs|turtles)}! | I choose turtles! |
| {rint(()}  | Randomizes a number between two values separated by ``,`` | I rolled ${rint(1, 6)}                | I rolled 3        |