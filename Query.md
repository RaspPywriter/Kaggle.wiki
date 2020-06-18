Pandas Query

### Groupby
A groupby operation involves some combination of splitting the object, applying a function, and combining the results. This can be used to group large amounts of data and compute operations on these groups.

Examples:
n_by_state = df.groupby("state")["last_name"].count()
Group by state, then get the count of last name for each state.

n_by_state_gender = df.groupby(["state", "gender"])["last_name"].count()
