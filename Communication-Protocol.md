This page gives an overview of the packets vCom uses for communication. Each packet consists of an identifier (32 bit signed integer) followed by the packets data. Currently the security packages are missing, they are coming soon.

### ConnectionRequest
<table style="width:100">
  <tr>
    <td><b>Usage</b></td>
    <td colspan="2">Initial package that requests to open a connection. Send after a secure connection has been established.</td>
  </tr>
  <tr>
    <td><b>Direction</b></td>
    <td colspan="2">C -> S</td>
  </tr>
  <tr>
    <td><b>Identifier</b></td>
    <td colspan="2">256</td>
  </tr>
  <tr>
    <td colspan="3"><b>Packet data</b></td>
  </tr>
  <tr>
    <td><b>Name</b></td>
    <td><b>Type</b></td>
    <td><b>Notes</b></td>
  </tr>
  <tr>
    <td>Length of the User Identifier</td>
    <td>32 bit signed integer</td>
    <td>-</td>
  </tr>
  <tr>
    <td>User Identifier</td>
    <td>array of 8 bit signed integers (Java style bytes)</td>
    <td>The length is given by the previous field.</td>
  </tr>
  <tr>
    <td>Device Identifier</td>
    <td>32 bit signed integer</td>
    <td>-1 if connected for the first time, signals the server to generate a new device identifier.</td>
  </tr>
  <tr>
    <td>Length of server password</td>
    <td>32 bit signed integer</td>
    <td>0 if none is present.</td>
  </tr>
  <tr>
    <td>Server password</td>
    <td>array of 8 bit signed integers (Java style bytes)</td>
    <td>-</td>
  </tr>
</table>

### ConnectionAccept
<table style="width:100">
  <tr>
    <td><b>Usage</b></td>
    <td colspan="2">Notifies the client that the connection attempt made using <a href="#connectionrequest">ConnectionRequest</a> has been accepted.</td>
  </tr>
  <tr>
    <td><b>Direction</b></td>
    <td colspan="2">S -> C</td>
  </tr>
  <tr>
    <td><b>Identifier</b></td>
    <td colspan="2">257</td>
  </tr>
  <tr>
    <td colspan="3"><b>Packet data</b></td>
  </tr>
  <tr>
    <td><b>Name</b></td>
    <td><b>Type</b></td>
    <td><b>Notes</b></td>
  </tr>
  <tr>
    <td>Device Identifier</td>
    <td>32 bit signed integer</td>
    <td>If the client connects for the first time using this device: The (per server) unique device identifier to use in future.<br>If not: The same value as send with <a href="#connectionrequest">ConnectionRequest</a>.</td>
  </tr>
</table>

### ConnectionDeny
<table style="width:100">
  <tr>
    <td><b>Usage</b></td>
    <td colspan="2">Denies a connection request made using <a href="#connectionrequest">ConnectionRequest</a>. The socket is closed after this package is sent.</td>
  </tr>
  <tr>
    <td><b>Direction</b></td>
    <td colspan="2">S -> C</td>
  </tr>
  <tr>
    <td><b>Identifier</b></td>
    <td colspan="2">258</td>
  </tr>
  <tr>
    <td colspan="3"><b>Packet data</b></td>
  </tr>
  <tr>
    <td><b>Name</b></td>
    <td><b>Type</b></td>
    <td><b>Notes</b></td>
  </tr>
  <tr>
    <td>Error code</td>
    <td>8 bit signed integer (Java style byte)</td>
    <td>See below for a list of error codes.</td>
  </tr>
</table>

#### Error codes

| Error code | Meaning |
| ---------- | ------- |
|          0 | The send User Identifier is blacklisted on this server. |
|          1 | The used IP is blacklisted on this server. |
|          2 | The User Identifier / IP is not whitelisted on this server. |

### RequestUserListsSync
<table style="width:100">
  <tr>
    <td><b>Usage</b></td>
    <td colspan="2">Requests the synchronisation of the user lists (friendlist, blocklist).<br>
        <b>Note</b>: This packet requests the client to compare the timestamps of its own lists to
        the ones send by the server and if there are differences to either download the servers
        list(s) or upload its own list(s).</td>
  </tr>
  <tr>
    <td><b>Direction</b></td>
    <td colspan="2">S -> C</td>
  </tr>
  <tr>
    <td><b>Identifier</b></td>
    <td colspan="2">259</td>
  </tr>
  <tr>
    <td colspan="3"><b>Packet data</b></td>
  </tr>
  <tr>
    <td><b>Name</b></td>
    <td><b>Type</b></td>
    <td><b>Notes</b></td>
  </tr>
  <tr>
    <td>Friendlist timestamp</td>
    <td>64 bit signed integer (Java style long)</td>
    <td>The value represents the milliseconds since January 1, 1970, 00:00:00 GMT.</td>
  </tr>
  <tr>
    <td>Blocklist timestamp</td>
    <td>64 bit signed integer (Java style long)</td>
    <td>The value represents the milliseconds since January 1, 1970, 00:00:00 GMT.</td>
  </tr>
</table>

### UserListsSync
<table style="width:100">
  <tr>
    <td><b>Usage</b></td>
    <td colspan="2">Either: Response to a RequestUserListsSync package. Or: Initiative send when
        the friend-/blocklist changed.</td>
  </tr>
  <tr>
    <td><b>Direction</b></td>
    <td colspan="2">C -> S</td>
  </tr>
  <tr>
    <td><b>Identifier</b></td>
    <td colspan="2">260</td>
  </tr>
  <tr>
    <td colspan="3"><b>Packet data</b></td>
  </tr>
  <tr>
    <td><b>Name</b></td>
    <td><b>Type</b></td>
    <td><b>Notes</b></td>
  </tr>
  <tr>
    <td>Synchronize friendlist flag</td>
    <td>8 bit signed integer (Java style byte)</td>
    <td>The possible values are listed in the table below.</td>
  </tr>
  <tr>
    <td>Friendlist length</td>
    <td>32 bit signed integer (Java style int)</td>
    <td>Only present if the sync flag indicates that the clients version is newer.</td>
  </tr>
  <tr>
    <td>Friendlist entries</td>
    <td>Each consists of a 32 bit signed integer for the length, followed by a 8 bit signed integer array that encodes an UTF-8 string representation of the identifier.</td>
    <td>Only present if the sync flag indicates that the clients version is newer.</td>
  </tr>
  <tr>
    <td>Synchronize blocklist flag</td>
    <td>8 bit signed integer (Java style byte)</td>
    <td>The possible values are listed in the table below.</td>
  </tr>
  <tr>
    <td>Blocklist length</td>
    <td>32 bit signed integer (Java style int)</td>
    <td>Only present if the sync flag indicates that the clients version is newer.</td>
  </tr>
  <tr>
    <td>Blocklist entries</td>
    <td>Each consists of a 32 bit signed integer for the length, followed by a 8 bit signed integer array that encodes an UTF-8 string representation of the identifier.</td>
    <td>Only present if the sync flag indicates that the clients version is newer.</td>
  </tr>
</table>

#### Synchronization flag values

| Flag value | Meaning |
| ---------- | ------- |
|          0 | The lists are synchronized, no data is send. |
|          1 | The servers list is newer and the client wants to receive it, no data is send. |
|          2 | The clients list is newer and this flag is followed by the clients list data. |

### FriendlistSync
<table style="width:100">
  <tr>
    <td><b>Usage</b></td>
    <td colspan="2">Transferes the identifiers of the users friends from server to client.</td>
  </tr>
  <tr>
    <td><b>Direction</b></td>
    <td colspan="2">S -> C</td>
  </tr>
  <tr>
    <td><b>Identifier</b></td>
    <td colspan="2">261</td>
  </tr>
  <tr>
    <td colspan="3"><b>Packet data</b></td>
  </tr>
  <tr>
    <td><b>Name</b></td>
    <td><b>Type</b></td>
    <td><b>Notes</b></td>
  </tr>
  <tr>
    <td>Number of friendlist entries</td>
    <td>32 bit signed integer (Java style int)</td>
    <td>-</td>
  </tr>
  <tr>
    <td>UserIdentifier entries</td>
    <td>Each consists of a 32 bit signed integer for the length, followed by a 8 bit signed integer array that encodes an UTF-8 string representation of the identifier.</td>
    <td>-</td>
  </tr>
</table>

### BlocklistSync
<table style="width:100">
  <tr>
    <td><b>Usage</b></td>
    <td colspan="2">Transferes the identifiers of the users blocked users from server to client.</td>
  </tr>
  <tr>
    <td><b>Direction</b></td>
    <td colspan="2">S -> C</td>
  </tr>
  <tr>
    <td><b>Identifier</b></td>
    <td colspan="2">262</td>
  </tr>
  <tr>
    <td colspan="3"><b>Packet data</b></td>
  </tr>
  <tr>
    <td><b>Name</b></td>
    <td><b>Type</b></td>
    <td><b>Notes</b></td>
  </tr>
  <tr>
    <td>Number of blocklist entries</td>
    <td>32 bit signed integer (Java style int)</td>
    <td>-</td>
  </tr>
  <tr>
    <td>UserIdentifier entries</td>
    <td>Each consists of a 32 bit signed integer for the length, followed by a 8 bit signed integer array that encodes an UTF-8 string representation of the identifier.</td>
    <td>-</td>
  </tr>
</table>

### BroadcastMessage
<table style="width:100">
  <tr>
    <td><b>Usage</b></td>
    <td colspan="2">Broadcasts an <b>unencrypted</b> message to all online clients.</td>
  </tr>
  <tr>
    <td><b>Direction</b></td>
    <td colspan="2">S -> C</td>
  </tr>
  <tr>
    <td><b>Identifier</b></td>
    <td colspan="2">263</td>
  </tr>
  <tr>
    <td colspan="3"><b>Packet data</b></td>
  </tr>
  <tr>
    <td><b>Name</b></td>
    <td><b>Type</b></td>
    <td><b>Notes</b></td>
  </tr>
  <tr>
    <td>Number of message bytes</td>
    <td>32 bit signed integer (Java style int)</td>
    <td>-</td>
  </tr>
  <tr>
    <td>Message data</td>
    <td>8 bit signed integer array</td>
    <td>Encodes an UTF-8 string representation of the message.</td>
  </tr>
</table>

### UnicastMessageSC
<table style="width:100">
  <tr>
    <td><b>Usage</b></td>
    <td colspan="2">Sends a message for one user from the server to the client.</td>
  </tr>
  <tr>
    <td><b>Direction</b></td>
    <td colspan="2">S -> C</td>
  </tr>
  <tr>
    <td><b>Identifier</b></td>
    <td colspan="2">264</td>
  </tr>
  <tr>
    <td colspan="3"><b>Packet data</b></td>
  </tr>
  <tr>
    <td><b>Name</b></td>
    <td><b>Type</b></td>
    <td><b>Notes</b></td>
  </tr>
  <tr>
    <td>Length of the senders user identifier</td>
    <td>32 bit signed integer (Java style int)</td>
    <td>-</td>
  </tr>
  <tr>
    <td>Senders user identifier data</td>
    <td>8 bit signed integer array</td>
    <td>Encodes an UTF-8 string representation of the user identifier.</td>
  </tr>
  <tr>
    <td>Read</td>
    <td>8 bit signed integer</td>
    <td>0 means false, everything else means true (boolean value).</td>
  </tr>
  <tr>
    <td>Mailing date</td>
    <td>64 bit signed integer (Java style long)</td>
    <td>The value represents the milliseconds since January 1, 1970, 00:00:00 GMT.</td>
  </tr>
  <tr>
    <td>Is text message</td>
    <td>8 bit signed integer</td>
    <td>0 means false, everything else means true (boolean value). Specifies whether the transferred data is text or image data.</td>
  </tr>
  <tr>
    <td>Length of the data</td>
    <td>32 bit signed integer (Java style int)</td>
    <td>-</td>
  </tr>
  <tr>
    <td>Data</td>
    <td>Array of 8 bit signed integers (Java style bytes)</td>
    <td>-</td>
  </tr>
</table>

### MulticastMessageSC
Usage: Sends a message for a group of users from the server to one of the adressed clients.

Direction: S -> C

Identifier: 265

Package Data:
- sender identifier
- recipient (group) identifier (32 bit signed integer)
- sender identifier
- read (boolean)
- send timestamp (timestamp)
- is text message (boolean)
- data length (32bit signed integer)
- data (byte array)

### UnicastMessageCS
Usage: Sends a message for one user from the client to the server.

Direction: C -> S 

Identifier: 266

Package Data:
- recipient identifier
- send timestamp (timestamp)
- is text message (boolean)
- data length (32bit signed integer)
- data (byte array)

### MulticastMessageCS
Usage: Sends a message for a group of users from the client to the server for redistribution.

Direction: C -> S

Identifier: 267

Package Data:
- recipient (group) identifier (32 bit signed integer)
- send timestamp (timestamp)
- is text message (boolean)
- data length (32bit signed integer)
- data (byte array)

### RequestFileTransfer
Usage: Requests to transfer a file from one client to another. A user may not make a second request before the server answered his first request.

Direction: C -> S

Identifier: 268

Package Data:
- recipient identifier
- file size in bytes (32bit signed integer)
- file name (string)

### FileTransferID
Usage: Sets the ID for a requested file transfer.

Direction: S -> C

Identifier: 269

Package Data:
- file transfer identifier (32bit signed integer)

### AbortFileTransfer
Usage:

S -> C: Aborts a file transfer if the file transfer violates the server settings or one of the users connection was dropped.

C -> S: Notifies the server that the user doesn't want to receive the offered file.

Direction: S -> C / C -> S

Identifier: 270

Package Data:
- file transfer identifier (32bit signed integer)
- reason (32bit signed integer)

### AskForFileTransfer
Usage: Questions a user if he/she wants to begin a file transfer for the given file.

Direction: S -> C

Identifier: 271

Package Data:
- sender identifier
- file size in bytes (32bit signed integer)
- file name (string)
- file transfer identifier (32bit signed integer)

### AcceptFileTransfer
Usage:

C -> S: Notifies the server that the client wants to receive the offered file.

S -> C: Notifies the client that it may begin transferring the file now.

Direction: C -> S / S -> C

Identifier: 272

Package Data:
- file transfer identifier (32bit signed integer)

### FilePart
Usage: Transferes a piece of a file.

Direction: C -> S / S -> C

Identifier: 273

Package Data:
- file transfer identifier (32bit signed integer)
- data length (32bit signed integer, <= 1024)
- data (byte array)

### FileTransferFinished
Usage: Notifies the receiver, that the file has been successfully transferred.

Direction: S -> C / C -> S

Identifier: 274

Package Data:
- file transfer identifier (32bit signed integer)