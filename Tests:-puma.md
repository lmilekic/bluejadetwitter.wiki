These are tests done after switching from the default WEBrick server to puma, which can handle concurrency and threading.

note: please perform each test 3 times, and write the 3 test results in like so:

`1234ms, 0.0%`

## GET / ##

#### continuous 1-time loads ####
1 minute, clients per test

test | clients | trial 1 | trial 2 | trial 3 | average
---- | ---- | ---- | ---- | ---- | ----
a | 250 | x | x | x | x 
b | 500 | x | x | x | x 
c | 1000 | x | x | x | x 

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

## GET /user/Bonnie ##

#### continuous 1-time loads ####
1 minute, clients per test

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