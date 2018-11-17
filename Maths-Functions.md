# pow
`ensconcer:mathfunc/pow` calculates `$ensconcer.mathfunc.pow.base` raised to the power of `$ensconcer.mathfunc.pow.exp`. These two numbers are assumed to be integers, and the exponent is in the range `0..31`. Numbers outside this range will set `$ensconcer.mathfunc.pow.success` to 0 and not calculate the power. The result is stored in `$ensconcer.mathfunc.pow.result`

# sine and cosine
The sine and cosine of `RecordItem.tag.ensconcer.mathfunc.angle` can be calculated with a few different functions.
- `ensconcer:mathfunc/cos_nbt` gets the cosine of the angle, and returns it in `RecordItem.tag.ensconcer.mathfunc.cos`
- `ensconcer:mathfunc/cos_score` gets the cosine of the angle, and returns it in `$ensconcer.mathfunc.cos temp` with a scale of 2147483647
- `ensconcer:mathfunc/sin_score` gets the sine of the angle, and returns it in `$ensconcer.mathfunc.sin temp` with a scale of 2147483647. There is no NBT equivalent because internally a negation is needed; if you need it in NBT use `ensconcer:mathfunc/neg_sin_nbt`
- `ensconcer:mathfunc/neg_sin_nbt` gets the negative sine of the angle, and returns it in `RecordItem.tag.ensconcer.mathfunc.neg_sin`
- `ensconcer:mathfunc/neg_sin_score` gets the negative sine of the angle, and returns it in `$ensconcer.mathfunc.neg_sin temp` with a scale of 2147483647
- `ensconcer:mathfunc/sin_cos_score` gets the sine and the cosine of the angle, and returns them in `$ensconcer.mathfunc.sin temp` and `$ensconcer.mathfunc.cos temp` respectively, with a scale of 2147483647
- `ensconcer:mathfunc/cos_neg_sin_nbt` gets the cosine and negative sine of the angle, and returns them in `RecordItem.tag.ensconcer.mathfunc.cos` and `RecordItem.tag.ensconcer.mathfunc.neg_sin` respectively

# arctan2
- `ensconcer:mathfunc/atan2_nbt` calculates the arctan2 of the two inputs. This function stores the result in `RecordItem.tag.ensconcer.mathfunc.angle`. The first input is `RecordItem.tag.ensconcer.mathfunc.neg_y`, which corresponds to the negative of the y input to the normal atan2 function. The second input is `RecordItem.tag.ensconcer.mathfunc.x`, which corresponds to the x input of the normal atan2 function.
- `ensconcer:mathfunc/atan2_score` is the same as `ensconcer:mathfunc/atan2_nbt` except the result is stored in `$ensconcer.mathfunc.angle` with a scale of 11930464