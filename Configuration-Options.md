#Configuration Options

### Treatment Options

- **treatment**: `String`

    The type of interface that should be shown to the subject. This can be any
    one of the following values:

    - text
    - bar
    - bar-height
    - bar-inverted
    - pie
    - pie-height

- **rowOrder**: `[Number]`

    Determines which rows/decisions are presented, and their order. Row 1 is
    considered the first row.

    For example, if `rowOrder` is `[7, 6, 4, 8, 3]`, then the rows will be
    presented with row 7 at the top, followed by row 6, then 4, 8, and 3.

    To show just one row in a period, set `rowOrder` to an array with a single
    element. For example, if `rowOrder` is `[4]`, then only the 4th row is
    shown.

- **lotteryFile**: `URL`

    A URL referring to a json file containing the lotteries to be used for the
    experiment. If no URL is provided (or lotteryFile is set to `null`), then
    the original Holt-Laury lotteries are used.

    *Lottery File format*

    The lottery file is an array of rows/decisions. Each row is an array that
    consists of 2 choices, which are both arrays. Each choice contains 2 objects
    which represent the possible lottery results. Each result has 2 keys:
    `"chance"` and `"payoff"`, which are the probability and payoff,
    respectively.

    *Example Lottery File*
    ```json
    [
        [
            [
                {"chance": 0.1, "payoff": 1.41},
                {"chance": 0.9, "payoff": 1.26}
            ],
            [
                {"chance": 0.1, "payoff": 1.96},
                {"chance": 0.9, "payoff": 0.32}
            ]
        ],
        [
            [
                {"chance": 0.1, "payoff": 1.41},
                {"chance": 0.9, "payoff": 1.26}
            ],
            [
                {"chance": 0.1, "payoff": 1.96},
                {"chance": 0.9, "payoff": 0.32}
            ]
        ],
    ]
    ```

### Visual Options

- **showProbability**: `Boolean`

    If true, the probability text is displayed in each choice view.
    Otherwise, the text is not shown.

    Example probability text: `"3/10 chance"`
    Example probability text with payoff text: `"3/10 chance of $5.00"`

- **showPayoff**: `Boolean`

    If true, the payoff text is displayed in each choice view.
    Otherwise, the text is not shown.

    Example payoff text: `"$5.00"`
    Example probability text with payoff text: `"3/10 chance of $5.00"`

- **keyColor1**: `String`

    The primary color used in the views of the first choice for each row.
    Should be a CSS color string.

- **tintColor1**: `String`

    The secondary color used in the views of the first choice for each row.
    Should be a CSS color string.

- **keyColor2**: `String`

    The primary color used in the views of the second choice for each row.
    Should be a CSS color string.

- **tintColor2**: `String`

    The secondary color used in the views of the second choice for each row.
    Should be a CSS color string.
