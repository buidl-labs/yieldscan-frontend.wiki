## Inputs

### User inputs
- Stake Amount ( `stake_amount` )
- Risk preference
- Time period (`time_period_in_eras`)
- Compounding on/off

### On-chain inputs

- Total era points for given era ( `net_points` )
- Era points for given validator in that era ( `points` )
- Total rewards (in KSM) for given era ( `net_rewards` )
- Commission for given validator in % ( `commission` )
- Total stake on the validator in KSM ( `total_stake` )

## Outputs

- Expected Returns in KSM ( `expected_returns` )
- Expected Portfolio Value in KSM ( `expected_portfolio_value` )
- Expected Yield in % ( `expected_yield` )

## Logic

First, we calculate the `pool_reward` for given validator in the given era:

```
pool_reward = ( points / net_points ) * net_rewards
```

The `pool_reward` is determined for the past 4 eras for each validator and summed up. Let's call it `summation_pool_reward`.

Next, we determine the fraction of the pool which the user will hold if they stake `stake_amount` KSM on given validator. Let's call this fraction `user_stake_fraction`.

```
user_stake_fraction = stake_amount / ( stake_amount + total_stake )
```

Then, we determine `expected_returns_per_era`. For this, we subtract commission from `summation_pool_reward` and multiply it with `user_stake_fraction`:

```
expected_returns_per_era = user_stake_fraction * ( summation_pool_reward * ( 1 - ( commission / 100 ) ) )
```

From here, we have 2 cases:

1. Compounding off

- Expected Returns in KSM ( `expected_returns` )

```
expected_returns = expected_returns_per_era * time_period_in_eras
```

- Expected Portfolio Value in KSM ( `expected_portfolio_value` )

- Expected Yield in % ( `expected_yield` )

2. Compounding on

- Expected Returns in KSM ( `expected_returns` )

```
expected_returns = expected_returns_per_era
```

- Expected Portfolio Value in KSM ( `expected_portfolio_value` )
- Expected Yield in % ( `expected_yield` )