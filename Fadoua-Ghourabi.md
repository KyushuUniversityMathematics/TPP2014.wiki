## Author
Fadoua Ghourabi
## System
Isabell/HOL
## Proofs
[Proof](https://github.com/KyushuUniversityMathematics/TPP2014/tree/master/FadouaGhourabi)
## Abstract
I use Isar (Wenzel, 1999), which is an extension of Isabelle/HOL, in an attempt to write structured proofs. The proofs use rules from Isabelle/HOL theories for semi-ring and ordering. In the proofs of (i) and (ii), I apply algebraic simplifications that are allowed in a semi-ring. In order to prove (iii), I first show that c = 0, then the rest is straightforward. I assume that c is not null. I define a set S = {c. c > o /\ Exists a b. a^2+b^2 = 3*c^2} and obtain its minimal element cmin since relation < is well-founded over the natural numbers. Furthermore, using (ii), I prove the intermediate lemma asserting that if a^2+b^2=3*c^2 then (a div 3)^2 + (b div 3)^2 = 3*(c div 3)^2. Hence, (cmim div 3) is in S which leads to a contradiction ((cmim div 3) < cmim).  

## Return to [[Home]]
