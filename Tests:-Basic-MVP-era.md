These are tests done on the basic versions of bluejade that haven't had specific scaling platforms utilized (puma, REDIS, caching, etc.)

## GET / ##

#### continuous 1-time loads ####
1 minute, clients per test

test | clients | trial 1 | trial 2 | trial 3 | average
---- | ---- | ---- | ---- | ---- | ----
a | 250 | 341ms, 0.0% | 265ms, 0.0% | 277ms, 0.0% | 294ms, 0.0%
b | 500 | 2153ms, 0.0% | 3974 ms, 24.4% | 5325ms, 33.8% | 3890ms, 19.4%
c | 1000 | 4602ms, 51.8% | 5214ms, 50.2% | 4712ms, 50.7% | 4842ms, 50.9%

#### continuous non-stop loads: light ####
1 minute, maintain client load

test | clients | trial 1 | trial 2 | trial 3 | average
---- | ---- | ---- | ---- | ---- | ----
a | 250 | 6570ms, 52.3% | 5455ms, 50.0% | 4965ms, 56.0% | 5663ms, 52.8%
b | 500 | ms, 0.0% | ms, 0.0% | ms, 0.0% | ms, 0.0%
c | 1000 | ms, 0.0% | ms, 0.0% | ms, 0.0% | ms, 0.0%

#### continuous non-stop loads: medium ####
40 seconds, maintain client load

test | clients | trial 1 | trial 2 | trial 3 | average
---- | ---- | ---- | ---- | ---- | ----
a | 250 | ms, 0.0% | ms, 0.0% | ms, 0.0% | ms, 0.0%
b | 500 | ms, 0.0% | ms, 0.0% | ms, 0.0% | ms, 0.0%
c | 1000 | ms, 0.0% | ms, 0.0% | ms, 0.0% | ms, 0.0%

#### continuous non-stop loads: heavy ####
20 seconds, maintain client load

test | clients | trial 1 | trial 2 | trial 3 | average
---- | ---- | ---- | ---- | ---- | ----
a | 250 | ms, 0.0% | ms, 0.0% | ms, 0.0% | ms, 0.0%
b | 500 | ms, 0.0% | ms, 0.0% | ms, 0.0% | ms, 0.0%
c | 1000 | ms, 0.0% | ms, 0.0% | ms, 0.0% | ms, 0.0%

## GET /user/Bonnie ##

#### continuous 1-time loads ####
1 minute, clients per test

test | clients | trial 1 | trial 2 | trial 3 | average
---- | ---- | ---- | ---- | ---- | ----
a | 250 | ms, 0.0% | ms, 0.0% | ms, 0.0% | ms, 0.0%
b | 500 | ms, 0.0% | ms, 0.0% | ms, 0.0% | ms, 0.0%
c | 1000 | ms, 0.0% | ms, 0.0% | ms, 0.0% | ms, 0.0%

#### continuous non-stop loads: light ####
1 minute, maintain client load

test | clients | trial 1 | trial 2 | trial 3 | average
---- | ---- | ---- | ---- | ---- | ----
a | 250 | ms, 0.0% | ms, 0.0% | ms, 0.0% | ms, 0.0%
b | 500 | ms, 0.0% | ms, 0.0% | ms, 0.0% | ms, 0.0%
c | 1000 | ms, 0.0% | ms, 0.0% | ms, 0.0% | ms, 0.0%

#### continuous non-stop loads: medium ####
40 seconds, maintain client load

test | clients | trial 1 | trial 2 | trial 3 | average
---- | ---- | ---- | ---- | ---- | ----
a | 250 | ms, 0.0% | ms, 0.0% | ms, 0.0% | ms, 0.0%
b | 500 | ms, 0.0% | ms, 0.0% | ms, 0.0% | ms, 0.0%
c | 1000 | ms, 0.0% | ms, 0.0% | ms, 0.0% | ms, 0.0%

#### continuous non-stop loads: heavy ####
20 seconds, maintain client load

test | clients | trial 1 | trial 2 | trial 3 | average
---- | ---- | ---- | ---- | ---- | ----
a | 250 | ms, 0.0% | ms, 0.0% | ms, 0.0% | ms, 0.0%
b | 500 | ms, 0.0% | ms, 0.0% | ms, 0.0% | ms, 0.0%
c | 1000 | ms, 0.0% | ms, 0.0% | ms, 0.0% | ms, 0.0%