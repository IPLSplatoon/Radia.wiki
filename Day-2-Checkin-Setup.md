## Step 1: Setup Tournament
First, you need to set up & load the tournament. To do this do the following command.

```
!checkin load
```

## Step 2: Add teams to check-in
To add a team to the check in system and to assign them their bracket roll, use the following command,

```
!checkin a {bracket} "{name of team}"
```

### Valid brackets
- `a`: Alpha
- `b`: beta
- `g`: Gamma
- `d`: Delta

*Teams names need to be encapsulated with `"` is there are spaces in the team name*

**Example Command**

This will assign the team `Kraken United` to Alpha bracket
```
!checkin a a "Kraken United"
```

## Set ID
If the bot restarts mid after a `load` has taken place you can manually set the ID to use.
```
!checkin setid
```