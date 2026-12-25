## Historical CME Holidays Reconstruction

### Description
A Python-based reconstruction of historical holidays observed by CME. Models early closes, late opens, trade halts, entire closes and trade-date adjustments using dataclass objects, containing an effective interval in which changes apply.

Contains the following classes, objects and functions:

* `holiday_actions`: Enumeration for early close, late open, entire close etc.
* `CME_holiday`: Dataclass for holiday objects
* `holidays`: List of CME_holiday instances for the period 2010-2025
* `holiday_override`: Function to append the columns `status_holiday` and `trade_date_holiday` to a dictionary with reindexed dataframes

All holidays represented in `holidays` relate to CME Equity Futures; minor adjustments for other product classes might be needed.

### Prerequisites
Ensure that the following libraries are installed in the correct Python environment:

* zoneinfo
* pandas
* numpy
* datetime
* dataclasses
* enum
* typing

### How to use
`holiday_override` expects a dictionary with dataframes, where each dataframe is already reindexed (i.e. no missing timestamps) and contains the columns `status` and `trade_date`. These come from [another repository](https://github.com/lewinhafner/Historical-CME-Equity-Futures-Session-Reconstructor).

`holiday_override` further expects `holidays`, a list of CME_holiday instances. Each instance is associated with an `effective_start` and `effective_end`, i.e. an interval in America/Chicago time within which changes defined by `action` apply. Multiple holiday instances can reference the same interval, e.g. needed when CME (1) closes early and (2) shifts the trade-date. 

Example <br />
On 2020-07-03, CME Equity Futures trading halted between 12:00 and 17:00 PM CT. In addition, the associated trade-date, which started in the prior evening at 17 PM CT, is shifted to end on the next trade-date, 2020-06-06 16:00 PM CT. These two changes can be modeled using the following two holiday objects:

```Python
CME_holiday(
    holiday_name='Fourth of July',
    action=holiday_actions.TRADE_DATE_OVERRIDE,
    trade_date=pd.Timestamp('2020-07-06', tz=CME_TZ),
    effective_start=pd.Timestamp('2020-07-02 17:00', tz=CME_TZ),
    effective_end=pd.Timestamp('2020-07-06 16:00', tz=CME_TZ)
),

CME_holiday(
    holiday_name='Fourth of July',
    action=holiday_actions.TRADE_HALT,
    trade_date=None,
    effective_start=pd.Timestamp('2020-07-03 12:00', tz=CME_TZ),
    effective_end=pd.Timestamp('2020-07-03 16:00', tz=CME_TZ)
)
```

### Future directions
Future versions will likely make minor adjustments to ensure the accuracy of holiday objects.