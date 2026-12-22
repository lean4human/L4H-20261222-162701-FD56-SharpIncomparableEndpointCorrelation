# Sharp lower bound for incomparable first and last elements

## Original statement

For every finite poset $P$ with incomparable minimal element $x$ and maximal element $y$, is $r(P;x,y)\ge 25/27$?

## Source or original work

Vignali formulates the proposed bound after establishing the earlier conjecture of Swee Hong Chan and Igor Pak. Their earlier question allowed comparable endpoints.

## Definitions and assumptions

Let $e(S)$ count linear extensions of a finite poset $S$, with $e(\varnothing)=1$. Let $n=|P|\ge 2$ and let $x,y$ be distinct, respectively minimal and maximal in $P$. All deletions are induced orders. Put $R(P;x,y)=e(P)e(P-x-y)/(e(P-x)e(P-y))$ and $r(P;x,y)=(n-1)R(P;x,y)/n$. Suppress $x,y$ when fixed.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Section 6. Incomparable pairs

https://hexagonmath.org/pdf/2612.02502v1

Paper 6b2a88bdac4d0d5b30820ede / 6 / incomparable

SHA-256: 638fb331499158b08e8174f7781e6bcc50cba7c244c6ebbe5056516833af34fd

Section 6, Conjecture 4, page 5, inequality

Conjecture 4.If x∈min (P ), y∈max (P )and x∥y , then n−1
n R(P ;x,y )≥ 25
27,
