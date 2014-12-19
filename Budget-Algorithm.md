# Ordering of envelopes
The envelopes should be ordered by priority, i.e. the top envelope will be filled first, and any shortfall in income will affect the lower envelopes.

# Income distribution
    while income is not empty:
        i = date of next income, or end of period
        ds = list of demands until i, ordered by envelopes from top to bottom
        if i is end of period and ds is empty:
            fill "balance" envelope with remainder of income
            return
        for d in ds:
            fill d from income (as much as possible)
            if income is empty:
                break

# Trackback
  - Balance
  - Cushions
  - Most distant demands from envelopes, ordered from bottom to top