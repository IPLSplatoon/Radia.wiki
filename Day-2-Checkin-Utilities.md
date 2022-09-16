## Checkin List
To list all teams checked in or list by bracket you can use the following command.

```
!checkin list {bracket}
```
#### Bracket *Optional*
- `a`: Alpha
- `b`: Beta
- `g`: Gamma
- `d`: Delta

## Manual Team Checkin
Manually check in a team as staff.

```
!checkin {name/~~mention~~}
```

- *Team names need to be encapsulated `"` if the team name has spaces*
- ~~*Discord Mentions are for the assigned captain with the bracket role*~~ (Currently Broken)

## Remove team's ability to check-in
Unassign the role from a team and remove their bracket role
```
!checkin unassign "{team name}"
```

*Team names need to be encapsulated `"` if the team name has spaces*

## Purge check-in channel
Remove all messages from check-in channel
```
!checkin purge
```

## Clear bracket roles
Clears all bracket roles from all users 
```
!checkin clear
```
