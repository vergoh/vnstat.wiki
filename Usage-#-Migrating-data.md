This page describes how to migrate vnStat data from one host to another or keeping the data when doing operating system upgrades or reinstalls.

For all vnStat 2.x versions, all data stored by vnStat exists in the single database file `vnstat.db` that can found in the `DatabaseDir` directory (`/var/lib/vnstat` by default). The file is a regular SQLite database file and is cross-platform compatible as a result (for more details, see "Stable Cross-Platform Database File" section in [Distinctive Features of SQLite](https://sqlite.org/different.html)):

> *The SQLite file format is cross-platform. A database file written on one machine can be copied to and used on a different machine with a different architecture. Big-endian or little-endian, 32-bit or 64-bit does not matter. All machines use the same file format. Furthermore, the developers have pledged to keep the file format stable and backwards compatible, so newer versions of SQLite can read and write older database files.*

As long as vnStat and SQLite library versions are equal or greater on the destination system, simply moving the database file is enough to move all the data.

If the interface names don't stay the same, interfaces in the database can be renamed using the `vnstat --rename` command while the daemon isn't running.

For vnStat 1.x versions, the existing data needs to first be exported **for each interface** using `vnstat --exportdb -i interface1 >interface1.txt` to a plain text file and then imported back on the destination system using `vnstat --importdb interface1.txt`. Note that versions 2.x don't support importing data from an exported text file and as a result, it is not possible to upgrade vnStat version from 1.x to 2.x while moving the database between systems / installations.
