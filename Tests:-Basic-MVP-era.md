These are tests done on the basic versions of bluejade that haven't had specific scaling platforms utilized (puma, REDIS, caching, etc.)

note: please perform each test 3 times, and write the 3 test results in like so:

`1234ms, 0.0%`

#### continuous 1-time loads ####
1 minute, clients per test
test | clients | trial 1 | trial 2 | trial 3 | average
---- | ---- | ---- | ---- | ---- | ---- |
a | 250 | x | x | x | x | x
b | 500 | x | x | x | x | x
c | 1000 | x | x | x | x | x

#### continuous non-stop loads: light ####
3 minutes, maintain client load
test | clients | trial 1 | trial 2 | trial 3 | average
---- | ---- | ---- | ---- | ---- | ---- |
a | 250 | x | x | x | x | x
b | 500 | x | x | x | x | x
c | 1000 | x | x | x | x | x

#### continuous non-stop loads: medium ####
2 minutes, maintain client load
test | clients | trial 1 | trial 2 | trial 3 | average
---- | ---- | ---- | ---- | ---- | ---- |
a | 250 | x | x | x | x | x
b | 500 | x | x | x | x | x
c | 1000 | x | x | x | x | x

#### continuous non-stop loads: heavy ####
1 minute, maintain client load
test | clients | trial 1 | trial 2 | trial 3 | average
---- | ---- | ---- | ---- | ---- | ---- |
a | 250 | x | x | x | x | x
b | 500 | x | x | x | x | x
c | 1000 | x | x | x | x | x