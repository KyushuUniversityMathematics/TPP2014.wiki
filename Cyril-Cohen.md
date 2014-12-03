## Author
Cyril Cohen
## System
Coq 8.4pl4 + ssreflect 1.5.0 + mathcomp 1.5.0
## Proofs
[Proof](https://github.com/KyushuUniversityMathematics/TPP2014/tree/master/CyrilCohen)
## Abstract
We prove Lemma 1, Lemma 2 (without using Lemma 1) and Lemma 3 (using Lemma 2, and not Lemma 1) directly, using the mathcomp libraries (mostly ssrnat, div and prime). The formal proofs follow closely the following informal proofs:

Lemma 1 is a simple case analysis over the three possible values that a %% 3 can take, so we first introduce the proof that a %% 3 < 3 and we do three cases on a %% 3.

For Lemma2 it suffices to show that a and b are divisible by 3. Indeed, then 3 divides c² and by Euclid's lemma, 3 divides c. Then, since a² + b² = 0 modulo 3, we prove by case analysis on (a %% 3) and (b %% 3) that the only possible values they can take is 0. (We do not use Lemma 1 as it seems shorter to redo directly the case analysis we did in the proof of Lemma 1).

In Lemma 3, we begin with a strong induction on c (i.e. we prove the statement for c = 0 and then we prove it for any c smaller than n+1, with the induction hypothesis saying the statement is true for any c smaller than n). Indeed:
- When c is 0, then a² + b² is 0, which means a is 0 and b is 0.
- If c is smaller than n+1, we show that (a / 3)² + (b / 3)² = 3 (c / 3)², and apply the induction hypothesis to this identity.

NB: The induction scheme is generated on the fly using the ssreflect elim command.

## Return to [[Home]]
