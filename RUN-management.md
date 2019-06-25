See data management for all ensembles in 
* [currently running](#currently-running)
* [data collecting](#data-collecting)
* [needs tuning](#needs-tuning)
* [on deck](#on-deck)
* [finished](#finished)

# Run status
Possible status
* web   : data is online
* done  : data is all collected 
* saved : data is saved to tape
* run   : jobs are currently running
* coll  : collecting
* tslice: data is being time-sliced and averaged

More info on all [ensembles](Ensembles)

## currently running
ens        |machine|sources|status|spec |ff   |spec4D|ff_4D |saved|copy?|
-----------|-------|-------|------|-----|-----|------|------|-----|-----|
a15m135XL_b|lassen |0-7    |run   |     |     |      |      |     |
a15m135XL_c|lassen |0-7    |run   |     |     |      |      |     |
a15m135XL_b|summit |16-23  |run   |saved|saved|      |saved |     |
a15m135XL_c|summit |16-23  |run   |     |     |      |      |     |
a15m135XL_e|summit |0-7    |run   |     |     |      |      |     |
a09m220    |summit |0-7    |run   |done |coll |saved |tslice|
a12m220    |lassen |0-7    |run   |
a12m220S   |summit |0-7    |run   |     |     |saved |tslice|     |
a12m310XL  |summit |0-7    |run   |saved|saved|concat|tslice|

## data collecting
ens        |machine|sources|status|spec|ff  |spec4D|ff_4D |located|copy?|
-----------|-------|-------|------|----|----|------|------|-------|-----|
a12m310L   |lassen |0-7    |done  |coll|coll|tslice|tslice|lassen |
a15m310L   |summit |O+A    |done  |web |web |saved |
a15m310L   |summit |indiv  |done  |web |web |NA    |tslice|Summit
a15m310L   |summit |corners|done  |web |web |
a09m310    |summit |O+A    |done  |web |web |coll  |done  |Summit |

## needs tuning
ens        |long name
-----------|----------------------------|
a12m180L   |                            |
a15m260    |
a12m260    |
a09m220    |

## on deck
ens        |machine|sources|status|spec|spec4D|ff    |ff_4D
-----------|-------|-------|------|----|------|------|------
a12m130    |       |0-31?
a12m220L   |
a15m220    |
a15m220XL  |
a15m310    |
a09m350    |
a12m350    |
a15m350    |
a09m400    |
a12m400    |
a15m400    |

## finished
ens        |machine|sources|status|spec |ff   |spec4D|ff_4D |saved |copy1|copy2
-----------|-------|-------|------|-----|-----|------|------|------|-----|-----
a15m135XL_d|summit |16-23  |done  |saved|saved|saved |saved |olcf  |
a15m135XL_e|summit |16-23  |done  |saved|saved|saved |saved |olcf |
a15m310L   |summit |O+A    |done  |web  |web  |      |
a15m310L   |summit |indiv  |done  |web  |web  |
a15m310L   |summit |corners|done  |web  |web  |
a09m310    |summit |O+A    |done  |web  |web  |coll  |done  |OLCF  |
a12m310    |lassen |0-7    |saved |saved|saved|saved |saved |lassen|c51  |