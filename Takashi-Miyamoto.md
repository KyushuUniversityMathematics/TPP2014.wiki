## Author
Takashi Miyamoto
## System
Coq
## Proofs
[Proof](https://github.com/KyushuUniversityMathematics/TPP2014/tree/master/TakashiMiyamoto)
## Abstract
used libraries

    Require Import Arith Ring Omega Wf_nat.

induction principle for `mod3` calculation : assert `forall n, P n /\ P (S n) /\ P (S(S n))` and use it.

    Theorem nat_ind_3 : forall P: nat -> Prop,
      P 0 -> P 1 -> P 2 -> (forall n, P n -> P (S(S(S n)))) -> 
      forall n, P n.

define `mod3` function (also `div3`)

    Fixpoint mod3(n:nat):nat :=
    match n with
    | S(S(S n')) => mod3 n'
    | _ => n
    end.

lemma for case analysis

    Lemma mod3_012 : forall n, 
      (mod3 n = 0) \/ (mod3 n = 1) \/ (mod3 n = 2).

operation on `mod3`

    Lemma mod3_add_hom: forall p q, mod3 (mod3 p + mod3 q) = mod3 (p + q).
    Lemma mod3_mul_hom: forall p q, mod3 (mod3 p * mod3 q) = mod3 (p * q).

lemma for `n/3` exists if `mod3 n = 0` using `div3` function.

    Lemma mod3_0_q : forall n, mod3 n = 0 -> exists q, n = 3*q.

problem 1 : rewrite `mod3 (a*a)` with `mod3 a`, then case analysis.

    Theorem mod3_square_01 : forall a, (mod3 (a*a) = 0) \/ (mod3 (a*a) = 1).	

lemma

    Lemma mod3_sq_0_0 : forall n, mod3 (n * n) = 0 -> mod3 n = 0.

problem 2 : same as problem 1

    Theorem all_mod3_0 : forall a b c, a*a + b*b = 3*c*c ->
      (mod3 a = 0) /\ (mod3 b = 0) /\ (mod3 c = 0).

lemma for shrinking `a`, `b`, and `c` : use result of problem 2, `mod3_0_q`, and `ring` and `omega` tactics.

    Lemma shrink_by_3 : forall a b c, a*a + b*b = 3*c*c ->
      (exists a' b' c', a = 3*a' /\ b = 3*b' /\ c = 3*c' /\ 
      a'*a' + b'*b' = 3*c'*c').

lemma for infinite descent : by using `lt_wf_nat`

    Theorem infinite_descent : forall P : nat -> Prop,
      (forall n : nat, P n -> exists2 m : nat, m < n & P m) ->
      forall n : nat, ~ P n.

Problem 3 for `a`, `b`, `c` : apply `infinite_descent` and use `shrink_by_3`

    Lemma cond_of_a: forall a, ~( ~(a=0) /\ (exists b c:nat, a*a+b*b = 3*c*c)). 
    Lemma cond_of_b: forall b, ~( ~(b=0) /\ (exists a c:nat, a*a+b*b = 3*c*c)). 
    Lemma cond_of_c: forall c, ~( ~(c=0) /\ (exists a b:nat, a*a+b*b = 3*c*c)). 

Problem 3 : combine these 3 lemmas

    Theorem abc_are_0 : forall a b c:nat, a*a+b*b = 3*c*c -> 
      (a = 0 /\ b = 0 /\ c = 0).

## Return to [[Home]]