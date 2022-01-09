# Table  

```py
Table(players, dealer, suits, ranks)

```

## Arguments:
- **players**: A tuple of player tuples, where a player tuple is as `(name: str, bet: int)` (Min. 1 player, Max. 5 players)
- **dealer**: Name of the dealer as a string (Default: "Dealer")
- **suits**: A tuple of 4 suits (Default: ("Hearts", "Diamonds", "Spades", "Clubs"))
- **ranks**: A tuple of 13 ranks ace to king (Default: ("A", "2", "3", "4", "5", "6", "7", "8", "9", "10", "J", "Q", "K"))

## Attributes:  

- **players**: A tuple of PlayerSuper objects
- **dealer**: Dealer object
- **deck**: A list of Card objects
