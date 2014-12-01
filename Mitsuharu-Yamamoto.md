## Author
YAMAMOTO Mitsuharu
## System
[SSReflect Proof]  
Coq-8.4pl5 + SSReflect 1.5 + MathComp 1.5  
[HOL4 Proof]  
HOL4, Kananaskis-10  
## Proofs
[Coq Proof](https://github.com/KyushuUniversityMathematics/TPP2014/blob/master/MitsuharuYamamoto/tpp2014.v)  
[HOL4 Proof](https://github.com/KyushuUniversityMathematics/TPP2014/blob/master/MitsuharuYamamoto/tpp2014.sml)  

## Abstract
[Coq Proof]  
The lemma "forall a:nat, sqrmod3P a" is equivalent to "forall (a:nat)
(b:bool), b = 3 %| a /\ m = a^2 %% 3 <-> (b = true /\ m = 0) \/ (b =
false /\ m = 1)".  But the (Co)Inductive form is more convenient to
work with the case tactic.  

[HOL4 Proof]  
Actually, I mainly used the HOL system in 1990's (HOL90 at that time),
and I'm not so familiar with its recent progress.  So this proof may
look rather awkward.  

## Return to [[Home]]
