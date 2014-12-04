## Author
Takashi Miyamoto
## System
Coq
## Proofs
[Proof](https://github.com/KyushuUniversityMathematics/TPP2014/tree/master/TakashiMiyamoto)
## Abstract
Induction principle for `mod 3`.

    Theorem nat_ind_3 : forall P: nat -> Prop,
      P 0 -> P 1 -> P 2 -> (forall n, P n -> P (S(S(S n)))) -> 
      forall n, P n.


## Return to [[Home]]