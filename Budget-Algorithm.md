# Ordering of envelopes
The envelopes should be ordered by priority, i.e. the top envelope will be filled first, and any shortfall in income will affect the lower envelopes.

# Income distribution
    while income is not empty:
        i := date of next income, or end of period
        ds := list of demands until i, ordered by envelopes from top to bottom
        if i is end of period and ds is empty:
            fill _balance envelope with remainder of income
            return
        for d in ds:
            fill d from income (as much as possible)
            if income is empty and any of ds are not filled:
                begin clawback
    

# Clawback
Clawback fills demands by retrieving money from fills that have already been made.

    ds := list of outstanding demands for current income period
    if _balance envelope is not empty:
        try to satisfy ds using _balance envelope
        if ds are satisfied:
            return
    t := end of period
    while t > date of next income and ds are not satisfied:
        d2s := list of demands for income period prior to t, ordered by envelope from bottom to top
        try to satisfy ds using cushions from fills of d2s
        if ds are satisfied:
            return
        try to satisfy ds using fills of d2s
        if ds are satisfied:
            return
        t := date of income immediately prior to t