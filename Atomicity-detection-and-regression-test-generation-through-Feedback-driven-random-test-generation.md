## Abstract ##
Writing concurrency tests is enormously difficult: aside from the lack of expressiveness around parallelism and concurrency in popular testing frameworks, finding and laying-out the setup required to push a program into a state where it may violate atomicity rules is difficult. This makes a completely automated detection and generation-of-tests scheme for such a problem very attractive. 

## Introduction ##
[problems with writing concurrent code. Need for automated test generation]


## Background ##

[comment on discussion section

### 

[intruder -- mention that we didn't run down the quality of the atomicity violations themselves. Ultimately we took their number of 'violations' as final even if they didn't result in a bug.]
One of the key insites of the intruder project is that given a set of tests that directly and minimally reproduce the access patterns for a particular object under test, many of the complexities associated with detecting atomicity problems from scratch disappear.

## Implementation ##

[plugging randoop into intruder; what could go wrong! Key point: how well will randoop mimmick real access patterns to showcase potential atomicity violations]

[scripting randoop to drive intruder; 'porter']

## Experiments ##
[import problems, library problems, build problems. Build system wet-work. Ultimately correcting broken import headers was beyond the scope of this project]

[manually running tests]
_Table 1:_

Test    | Original       | Randoop
----    | --------       | -------
1       | 0              | 0
2       | 1949, 1, 1     | ERROR while running intruder
3       | 0,             | 0
4       | 1838, 1, 3     | 2321, 2, 5
5       | 0              | 0
6       | 2216, 1, 1     | 2791, 1, 1
7       | 2504, 1, 1     | Randoop Unable to Generate Test
8       | 2633, 1, 1     | 3242, 1, 0
9       | 0              | 0
10      | 0              | 0
11      | 0              | 0
12      | 0              | 0
13      | 0              | 0
Colt, `DynamicBin1D` | 159744, 9,  27 | 97559, 8, 19
Batik, `CompositeGraphicsNode` | 35959,  7,  47 | 21217, 2,  2
Batik, `CompositeGraphicsNode` | 35959,  7,  47 | 21441, 10, 7
											 
[code coverage figures?]

## Conclusion ##

[some general guidelines i've learned to avoid atomicity violations. Namely, ref-transparent programming, private locks.]

[randoop's coverage strategy doesn't necessarily map to atomicity discovery. Inherently it finds some, possibly the most common, violations but it does not find all of them.]

## References ##

[proposal: https://l.facebook.com/l.php?u=https%3A%2F%2Fcdn.fbsbx.com%2Fhphotos-xfa1%2Fv%2Ft59.2708-21%2F12726113_10153429612116046_1992673929_n.docx%2FProposal.docx%3Foh%3D2d09b7192c51c06c4a49e0c281492cf5%26oe%3D57168EBE%26dl%3D1&h=WAQH8u-0Q]
[intruder: http://drona.csa.iisc.ernet.in/~muralikrishna/publications/fse15.pdf]
[randoop: http://homes.cs.washington.edu/~mernst/pubs/feedback-testgen-icse2007.pdf] 


											 