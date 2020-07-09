While LockSecurity is a block protection plugin, players may inevitably use this to inconvenience other users. For this reason, LockSecurity has implemented measures to let administrators do their job more effectively. This wiki will detail actions an administrator may take in order to better control LockSecurity's features.

All of these administrative settings are persistent and when enabled or disabled will be remembered across server restarts.

# Ignore Locks
Administrators are granted access to the `/ignorelocks` command such that they have the `locksecurity.command.ignorelocks` permission (see [Commands wiki](https://github.com/2008Choco/LockSecurity/wiki/Commands) for more information). Those with ignore locks have the following privileges:
- Accessing locked blocks without a key
- Destroying locked blocks (natural causes such as explosions where players cannot be associated are obviously excluded from this privilege)
- Unlocking a locked block
- Cloning a key for a locked block

# Lock Notifications
Much like GriefPrevention's sign notifications, LockSecurity provides administrators with notifications whenever a block has been locked by another player. Locks that you have created will not notify you to avoid spam.

![Notification](https://i.imgur.com/HKcO2KN.png)

Clicking on the coordinates in the chat will teleport you to the location at which the block was locked.