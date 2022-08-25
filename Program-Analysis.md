> This document contains various notes about program analysis techniques. They are mostly used to help students in my class to understand these topics better. 

# Hoare logic
Method to verify that an imperative program is correct with respect to a given specification.

## Summary

-   **Goal**: to prove that a program `S` is correct with respect to a
    given precondition `P` and postcondition `Q`.
-   **Method**: proving Hoare tripple
    -   Computing **weakest precondition** of `S` with respect to `Q`,
        i.e., `wp(S, Q)`
    -   If for every loop in `S`, need to provide a **loop invariant**
    -   Form **verification condition** (**vc**): `P` $\implies$
        `wp(S, Q)`
        -   If this vc is true, then the Hoare tripple is valid, i.e.,
            `S` is correct wrt to `P` and `Q`
        -   Else, Hoare tripple is invalid but we cannot conclude that
            `S` is incorrect wrt to `P` and `Q` (it could be that we
            picked a weak loop invariant)

## Hoare Tripple: `{P} S {Q}`:

-   **S**: a program (a list of statements)
-   **P**: precondition (a **formula** that *holds* before the execution
    of **S**)
-   **Q**: postcondition (a **formula** that *holds* after the execution
    of **S**)

## Partial and Total Correctness

-   **Partial**: assume P holds, if S *successfully* executes, then Q
    holds

    -   Here, we **assume** the program terminates (S successfully
        executed)

-   **Total**: assume P holds, S *successfully* executes and Q holds

    -   Here, we **require** S terminates
    -   Dififcult because have to ensure the termination of **S**

-   We often just use partial correctness because total correctness
    requires us to also prove that S would terminate, which is a
    difficult problem (theoretically undecidable).

-   Examples:

    ``` txt
    {True} x := 5 {x=5 or x= 6 or x > 6}  *valid tripple*
    {True} x := 5 {x > 1}  *valid tripple*
    {True} x := 5 {x = 5}  *valid tripple* , also the strongest postcondition (i.e., x=5 is more precise than x > 1 or (x=5 or x=6 or x > 6)

    {True} x := 5 {x > 6}  *invalid tripple* ,  because after executing x:=5 , we cannot have x > 6


    {x = 1 & y = 2} z:= x/y  {z < 1}  *Valid*  
    {x = 2 & y = 4} z:= x/y {z <1} *valid*
    {0 < x < y & y != 0} z:= x/y {z <1} *valid*   also the weakest precondition (i.e., it is the least constraint precondition) 

    {x < y} z:= x/y  {z < 1}   *Invalid triple*, counterexample input x=-1, y=0 , because after executing z:=x/y, we do not have z < 1 (we got a div-by-0 exception)
    {x = 0} z:= x/y  {z < 1}   *Invalid triple*, counterexample input x=0, y=0 
    {y != 0} z:= x/y  {z < 1}  *Invalid triple*, counterexample input x=2 , y=1  
    {x < y & y != 0} z:= x/y {z <1} *invalid triple*, counterexample input   x=-2,  y=-1


    ```

## Computing Weakest Preconditions

-   To show the (partial) correctness of a program `S` wrt to the
    specification `P,Q`, we need to prove the Hoare tripple
    `{P}  S  {Q}` is valid. To do so, we check if `P =>  WP(S, Q)`
    -   **WP**: a function returning the weakest precondition allowing
        the execution of `S` to achieve `Q`
    -   Thus, to show the validity of `{P} S {Q}, we show that ~P`
        implies (`=>`) the WP of `S` wrt to `Q`
    -   Hoare defines rules to obtain the WP of different kind of
        (imperative) program statements as shown below.

### Rules to compute WP of various types of S

-   S is an **ASSIGNMENT** statement

        WP(x := E, Q) = Q[x/E]

    -   That is, we substitute all occurences of `x` in **Q** with the
        expression `E`

    -   Example

            WP(x:=3, x + y = 10)
            = 3 + y = 10 
            = y = 7
            Thus, we have {y=7} x := 3 {x + y = 10}

            WP(x:=3, {x + y > 0) 
            = 3 + y > 0  
            = y > -3
            Thus, we have {y > -3}  x := 3 {x + y> 0}

-   S is a **LIST of Statements**

        WP([S1; S2; S3 ...;]  Q) = WP(S1, WP(S2;S3;.., Q))
        WP([], Q) = Q

    -   Example

            WP([x:=x+1; y:=y*x], y=2*z) 
            =   WP(x:=x+1, WP([y:=y*x], y=2*z))
            =   WP(x:=x+1, y*x=2*z)
            =   y*(x+1)=2*z
            Thus, we have {y*(x+1)=2*z}  x:=x+1; y:=y*x {y=2*z}

-   S is a **CONDITIONAL** statement

        WP(if b then S1 else S2, Q)  =  (b=> WP(S1,Q))  &  (!b => WP(S2, Q))

    -   Example


            WP(if x > 0 then y := x + 2  else y:= y + 1,  y > x) 
            = (x>0 => WP(y:=y+x, y>x) & (x<=0 => WP(y:=y+1, y>x))
            = (x>0 => y+x>x)  &  (x <= 0  =>  y+1>x)
            = x>0 => y>0  & x<=0 => y+1>x


            WP(if x > 0 then y :=x  else y:= 0,  y > 0) 
            = (x>0 => WP(y:=x, {y >0})) & (x<=0 => WP(y:=0, y>0))
            = (x > 0 => x > 0)  &  (x <= 0  =>  0 > 0)
            = True & x > 0   
            = x > 0 # (0> 0 is false,  and so !(x<=0) or false is !(x<=0) = x>0)
            This WP ~x > 0~ shows that we can only use the first branch and discard the second branch (which always violate the postcondition).

    -   Instead of using `=>` (imply), which might be confusing to some,
        we can use strictly `!` (not) and `||` (or)

        -   WP(if b then S1 else S2, Q) = (b=\> WP(S1,Q)) & (!b =\>
            WP(S2, Q)) = !((b & !WP(S1,Q)) \|\| (!b & !WP(S2, Q)))

-   S is a **LOOP**

    -   *Important*: unlike other statements where we can compute WP
        automatically, for loop, we (the user) need to supply a *loop
        invariant* to obtain the WP of loop

    -   **Loop invariant** `I`: captures the meaning of the loop
        (manually provided by you)

        -   property that holds when the loop entered

        -   is preserved after the loop body is executed (inductive loop
            invariant)

        -   Where is the loop invariant **I**?

            -   loop entrance (note: does not mean the location AFTER
                you enter the loop)

            -   This transformation can help you visualize \*I:

                    while (b){
                      //loop body
                    }

            this loop is equivalent to

                while (True){
                  [I]      // loop invariant I is right here
                  if (!b) break
                  //loop body
                }

                WP(while [I] b do S, Q) =  I & (I & b => WP(S,I) & (I & !b)  => Q)

    -   where `I` is a loop invariant

    -   the wp is a conjunction
        `I & (I & b => WP(S,I) & (I & !b)  => Q)`, which consists of 3
        conjuncts:

        1.  `I` : the loop invariant (should hold when entering the
            loop)
        2.  `(I & b)  =>   I` : (entering the loop because `b` is true)
            `I` is preserved after each loop body execution
        3.  `(I & !b) =>  Q` (exiting the loop because `b` is false),
            when exiting the loop, the post condition holds

        -   Example

                {N >= 0}   // precondition

                i := 0 ;

                 while(i < N)
                   i := N;

                 {i = N} // post condition

    -   many possible loop invariants

            - i <= N
            - i>=0 
            - N >= 0
            - TRUE  (very weak and trivial)

        -   but need to use a loop invariant that is sufficiently
            strong, otherwise we cannot prove the program (so unless the
            postcondition we want to prove is very weak (e.g., `TRUE`),
            then unlikely we want to use `TRUE`, even though it is a
            loop invariant).

-   Example 1 (*sufficiently* strong invariant): attempt to use `i <= N`
    to prove program

        WP([i := 0; while[i<=N] i < N do i:= N], i = N) 
        = WP(i := 0; WP(while[i<=N] i < N do i:=N], i = N) 
        = 
        // Let's first compute WP(while[i<=N] i < N do i:=N, {i = N}). According to the WP rule for LOOP, we will have 3 conjuncts 
          1. i <= N

          2. (i <= N & i < N) => WP(i:=N, {i<=N})
             = i < N          =>  N <= N 
             = i < N          =>  True   
             = True     // because !(i<N) | True  is True (anything or with True is True)

          3. (i <= N & !(i<N)) => i = N
             = i = N           => i = N
             = True     // because !(i=N) | i = n  is True (a or !a is True)

          =  i <= N & True & True
          =  i <= N

        //after obtaining the WP i<=N for the while loop, we continue with the statement i:=0
        // WP([i := 0; while[i<=N] i < N do i:= N], i = N)  = WP(i := 0, i<=N)
        WP(i := 0, i<=N)
        = 0<=N  //we obtain this by applying the WP rule for assignment

        //now we construct a "verification condition" (vc) to check that the given precondition implies the WP 0<=N
        P => WP([i := 0; while[i<=N] i < N do i:= N], {i = N}) 
        = N>=0 =>  0<=N   // N>=0 is the given precondition and 0 <= N is the WP we obtain above for the program
        = True
        //the given precondition N>=0 implies 0<=N, and thus the the Hoare tripple is valid, i.e., the program is correct 
        //Thus using this loop invariant i<=N we can prove the validity of the Hoare tripple.
        // The loop invariant i <= N is *sufficiently strong* to let us prove the program satisfy the specifications.

```{=html}
<!-- -->
```
-   Example 2 (*insufficiently* strong): attempt to use `N >= 0` to
    prove program

        WP(while[N >= 0] i < N do i:=N, {i = N})
        =
          1. N >= 0
          2. (N >=0 & i < N) => WP(i := N, N >= 0) = 
             (N >=0 & i < N) => i >= 0   // we can't simplify much, so just leave as is

          3. N >=0 & !(i<N) => i =N
             (N >= 0 & i >= N) => i = N
             i>= 0  => i = N  // we can't simplify much, so just leave as is

          =  N >=0 & (N >=0 & i < N) => i >= 0 & (i>= 0  => i = N)

        WP(i:=0; {N >=0 & (N >=0 & i < N) => i >= 0 & (i>= 0  => i = N)})
          = (0 >= 0) & (0 >= 0 & 0 < N => 0 >= 0) & (0>=0 => 0 = N)  //apply WP for assignment and simplify
          =  TRUE    &      TRUE                  & 0 = N
          = 0 = N

        // The vc is then
         P => 0 = N  // the given precondition implies 0 = N
         (N >= 0) => 0 = N   (Not simplified to TRUE, i.e., invalid Hoare tripple)
         // Thus using this loop invariant is not sufficiently strong as we cannot use it prove the validity of the Hoare tripple.
         // *Important*: not being able to prove simply means we cannot prove it using this loop invariant.  It *does not* mean that you disprove it or show that the Hoare triple is invalid.  (in fact, we know the Hoare tripple is valid if we used a different loop invariant, e.g., i <= N )



# Delta Debugging

Many students get confused when asked about the complexity of the Delta
Debugging (DD) algorithm discussed in my Software Testing class.
Hopefully this note, which focuses on illustrating the complexity of DD
using examples, can help.

## Best-case Complexity

DD has a $O(\lg N)$ (where `N`{.verbatim} is the input size) *best case*
complexity when its binary search-like approach is effective, i.e., can
reduce the input by half each time.

**Example**: Consider the oracle or test that returns **F** on either
(i) inputs containing the string `5`{.verbatim} or (ii) the input
`1,2,3,4,5`{.verbatim}, which for simplicity we will just write as
`12345`{.verbatim} below.

  test   input   result   comment
  ------ ------- -------- -----------------------------------------------------------------------------------------------------------------
  1      12345   **F**    starting DD with original input 12345, which is a fail (**F**)
                          `n=2`{.verbatim} 12/345
  2      345     **F**    we can remove 12 from 12345, restart DD on input 345
                          `n=2`{.verbatim} 34/5
  3      5       **F**    we can remove 34 from 345, since 5 can nolonger be splitted, DD stops and return 5 as the minimal failure input

## Worst-case Complexity

DD has a **quadratic** *worst case* complexity, i.e., $O(N^2)$. That is,
for some oracle (and sequence of splits), we can make DD perform
$O(N^2)$ tests. The idea is that for an input of size `N` we
would have to run $O(N)$ tests to reduce to a smaller input of size
`N1` that is `N-1`{.verbatim}. Then from the new input of
size `N1`, we would have to run `O(N1)`{.verbatim} tests to
reduce to a smaller input of size `N2`{.verbatim} that is
`N1-1`{.verbatim}. This keeps going until we reach an input of size 1.
In total, we perform `N + N-1 + N-2 + .... + 1 =
1/2*(N+1)*N` tests, causing the quadratic $O(N^2)$
complexity.

**Example**: We use an example to illustrate this worst-case complexity.
In fact, we will construct the oracle causing this complexity directly
from this process. Consider the input `1,2,3,4,5`{.verbatim}, which for
simplicity we will just write as `12345` below.

  test   input   result   comment
  ------ ------- -------- ------------------------------------------------------------------------------------------
  1      12345   **F**    starting DD with original input 12345, which is a fail (**F**)
                          `n=2`{.verbatim} 12/345
  2      345     P        cannot remove 12
  3      12      P        cannot remove 345
                          `n=4`{.verbatim} 1/2/3/45
  4      2345    P        cannot remove 1
  5      1345    P        cannot remove 2
  6      1245    P        cannot remove 3
  7      123     P        cannot remove 45
                          `n=5`{.verbatim} 1/2/3/4/5
  8      2345    P        cannot remove 1 (same as test 4)
  9      1345    P        cannot remove 2 (same as test 5)
  10     1245    P        cannot remove 3 (same as test 6)
  11     1235    P        cannot remove 4
  12     1234    **F**    we can remove 5 from 12345, restart DD with input `1234`{.verbatim}
                          `n=2`{.verbatim} 12 / 34
  13     34      P        cannot remove 12
  14     12      P        cannot remove 34 (same as test 3)
                          `n=4`{.verbatim} 1234
  15     234     P        cannot remove 1
  16     134     P        cannot remove 2
  17     124     **F**    we can remove 3 from 1234, restart DD with input `124`{.verbatim}
                          `n=2`{.verbatim} 1/24
  18     24      P        cannot remove 1
  19     1       P        cannot remove 24
                          `n=3`{.verbatim} 1/2/4
  20     24      P        cannot remove 1 (same as test 18)
  21     14      **F**    we can remove 2 from 124, restart DD with input `14`{.verbatim}
                          `n=2`{.verbatim} 1/4
  22     4       P        cannot remove 1
  23     1       P        cannot remove 4. (same as test 19). DD stops and returns 14 as the minimal failure input

Thus in this example where we have an input of size `N=5`{.verbatim}, we
perform DD on `23`{.verbatim} tests, i.e., $O(N^2)$. Note that we redo
many tests (e.g., test 8 is the same as test 4), but in general we do
`O(N^2)`{.verbatim} unique tests.

**Constructing the oracle**: From the above worst case execution, we can
reconstruct the oracle or test that results in this execution. This is
done by simply making the oracle return **F** on input having values
`12345`{.verbatim}, `1234`{.verbatim}, `124`{.verbatim}, or
`14`{.verbatim} and returns **P** on every other inputs:

``` python
def test(s):
    return s in {'12345','1234','124','14'}
```

> pay attention to test 17 where we have 124 as F
instead of P. The reason is because if we have 124 as P, then we would
now test 123, which must be a P because 123 was a P in test 7 (i.e., we
cannot have 123 as a P in one test and as an F in another). And if
that\'s the case then we stop DD at 17 tests and return 1234. But if we
make 124 as F, then we can continue DD as shown above (i.e., we make DD
work a bit harder to achieve higher complexity). This is similar for
test 19, we make input 14 F so that we can continue DD with 14 instead
of stoping (because 12 is P).

