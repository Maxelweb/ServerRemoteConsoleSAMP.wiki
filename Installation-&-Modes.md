The installation process is pretty easy: you need to edit the file ```includes/configuration.php``` with the requested field. In order to make everything usable, you must have satisfy all the recommended requirements described above. Anyway, there are various modes to use this console.

Modes | Description | Requirements
---   | ---         | ---
**Open** | This mode is used to display only the server information and player's list. Guests are able to see everything. | (1)
**Limited** | In this mode, you need a password to access the area and you can only view server information and player's list, once logged-in. | (1)
**Only RCON** | Like the limited mode, but with the possibility to kick and ban players, stop server and send global messages. | (1) (3)
**Only SSH** | Like the limited mode, with the possibility to start the server, view and reset server_logs. | (1) (2) (4)
**Complete** | All features available. | (1) (2) (3) (4)

***

(1) = Web server

(2) SA-MP server on Ubuntu or Debian

(3) RCON password

(4) SSH access to samp-server directory

