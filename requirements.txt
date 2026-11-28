## Escape From Machine (Cross & Positional Alignment)
Compares the 5-ball Winning row against the 5-ball Machine row position by position to cancel shared digits and isolate Escaped Numbers:
- Tens / Units Cancellation: When tens or units matches vertically, e.g. 60 vs 62 shares 6, remaining digits form escape pair 02.
- Diagonal Cross Turn: When digits swap diagonally, e.g. 73 vs 37, cross is flagged and reduced via single digit rule, 7+3=10 -> 1, escape 11.

CLI Example:
python lottery_perm_calculator.py --win 60 21 43 54 73 --mac 62 01 45 34 37
