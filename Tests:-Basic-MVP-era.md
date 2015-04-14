These are tests done on the basic versions of bluejade that haven't had specific scaling platforms utilized (puma, REDIS, caching, etc.)

note: please perform each test 3 times, and write the 3 test results in like so:

`1234ms, 0.0% // 1234ms, 0.0% // 1234ms, 0.0%`

#### continuous 1-time loads ####
test | clients | time | test type | results | average
---- | ---- | ---- | ---- | ---- | ---- |
a | 1-250 | 1 minute | clients per test | |
b | 1-500 | 1 minute | clients per test | |
c | 1-1000 | 1 minute | clients per test | |

#### continuous non-stop loads: light ####
test | clients | time | test type | results | average
---- | ---- | ---- | ---- | ---- | ---- |
a | 100 | 3 minutes | maintain client load | |
b | 200 | 3 minutes | maintain client load | |
c | 300 | 3 minutes | maintain client load | |
d | 400 | 3 minutes | maintain client load | |
e | 500 | 3 minutes | maintain client load | |

#### continuous non-stop loads: medium ####
test | clients | time | test type | results | average
---- | ---- | ---- | ---- | ---- | ---- |
a | 100 | 2 minutes | maintain client load | |
b | 200 | 2 minutes | maintain client load | |
c | 300 | 2 minutes | maintain client load | |
d | 400 | 2 minutes | maintain client load | |
e | 500 | 2 minutes | maintain client load | |

#### continuous non-stop loads: heavy ####
test | clients | time | test type | results | average
---- | ---- | ---- | ---- | ---- | ---- |
a | 100 | 1 minute | maintain client load | |
b | 200 | 1 minute | maintain client load | |
c | 300 | 1 minute | maintain client load | |
d | 400 | 1 minute | maintain client load | |
e | 500 | 1 minute | maintain client load | |