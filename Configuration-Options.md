#Configuration Options

- **treatment**: String

    The type of interface that should be shown to the subject. This can be any
    one of the following values:

    - text
    - bar
    - bar-height
    - bar-inverted
    - pie
    - pie-height

- **rowOrder**: [Number]

    Determines which rows/decisions are presented, and their order. Row 1 is
    considered the first row.

    For example, if `rowOrder` is `[7, 6, 4, 8, 3]`, then the rows will be
    presented with row 7 at the top, followed by row 6, then 4, 8, and 3.

    To show just one row in a period, set `rowOrder` to an array with a single
    element. For example, if `rowOrder` is `[4]`, then only the 4th row is
    shown.

- **showProbability**: Boolean

    

- **showPayoff**: Boolean



- **keyColor1**: String



- **tintColor1**: String



- **keyColor2**: String



- **tintColor2**: String



- **lotteryFile**: String



