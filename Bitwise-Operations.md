The bitwise operations take two parameters, `$bitwise.a` and `$bitwise.b` which are both fakeplayers on the `temp` objective, and may be modified by the function. The result of the operation is put in `$bitwise.result`

Functions:
* `ensconcer:bitwise/and`, perform a bitwise and between the two parameters
* `ensconcer:bitwise/lshift`, shift `$bitwise.a` left by `$bitwise.b` bits, filling in the right bits with 0
* `ensconcer:bitwise/not`, perform a bitwise not on `$bitwise.a`
* `ensconcer:bitwise/or`, perform a bitwise or between the two parameters
* `ensconcer:bitwise/rshift_sign_propagating`, shift `$bitwise.a` right by `$bitwise.b` bits, filling in the left bits with the sign of `$bitwise.a`
* `ensconcer:bitwise/rshift_zero_filling`, shift `$bitwise.a` right by `$bitwise.b` bits, filling in the left bits with zeroes
* `ensconcer:bitwise/xor`, perform a bitwise exclusive or between the two parameters