- [Player Commands](#player-commands)
  - [`/lottery`](#lottery)
  - [`/lottery help`](#lottery-help)
  - [`/lottery list`](#lottery-list)
  - [`/lottery buy <amount>`](#lottery-buy-amount)
  - [`/lottery stats [player]`](#lottery-stats-player)

- [Admin Commands](#admin-commands)
  - [`/alottery help`](#alottery-help)
  - [`/alottery restart`](#alottery-restart)
  - [`/aloterry draw`](#alottery-draw)
  - [`/alottery add <amount>`](#alottery-add-amount)

----
# Player Commands
These commands are intended to be used by players. <br>
Player needs to have permission `lottery.use` to use any of these.

----
#### `/lottery`
**Permission**: <br>
lottery.use

**Description**: <br>
Opens the main GUI.

**Example**:
`/lottery`

----
#### `/lottery help`
**Permission**: <br>
lottery.help

**Description**: <br>
Displays help message.

**Example**:
`/lottery help`

----
#### `/lottery buy <amount>`
**Permission**: <br>
lottery.buy

**Description**: <br>
Command for buying Lottery tickets.

**Arguments**: <br>
`<amount>` - Number of tickets you want to buy.

**Example**: <br>
`/lottery buy 1`

----
#### `/lottery list`
**Permission**: <br>
lottery.list

**Description**: <br>
Opens GUI with current player in Lottery.

**Example**: <br>
`/lottery list`

----
#### `/lottery stats [player]`
**Permission**: <br>
lottery.stats <br>
lottery.stats.others

**Description**: <br>
Displays Lottery statistics of Player.

**Arguments**: <br>
`[player]` - Name of the Player, who you want to see statistics of.

**Example**: <br>
`/lotters stats` <br>
`/lottery stats 9hx`

----
# Admin Commands
These commands are intended to be used by admins. <br>
Player needs to have permission `alottery.use` to use any of these.

----
#### `/alottery restart`
**Permission**: <br>
alottery.restart

**Description**: <br>
Stops current and starts a brand new lottery.

**Example**: <br>
`/alottery restart`

----
#### `/alottery help`
**Permission**: <br>
alottery.use

**Description**: <br>
Displays admin help message.

**Example**: <br>
`/alottery help`

----
#### `/alottery draw`
**Permission**: <br>
alottery.draw

**Description**: <br>
Ends the lottery and selects winner.

**Example**:
`/alottery draw`

----
#### `/alottery add <amount>`
**Permission**: <br>
alottery.add

**Description**: <br>
Adds money to the Lottery.

**Arguments**: <br>
`<amount>` - Number of money, that will be added to Lottery.

**Example**: <br>
`/alottery add 150`
