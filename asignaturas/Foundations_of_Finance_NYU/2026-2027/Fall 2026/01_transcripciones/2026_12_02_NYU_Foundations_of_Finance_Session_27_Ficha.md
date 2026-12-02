---
titulo: "Foundations of Finance – Session 27: Final Review – Bonds, Portfolio Theory, CAPM and Options"
fecha: 2026-12-02
curso: "Foundations of Finance (Fall 2026)"
sesion: 27
asignatura: Foundations of Finance
institucion: NYU Madrid
tipo: sesion
estado: impartida
---
# Foundations of Finance – Session 27

## Final Review – Bonds, Portfolio Theory, CAPM and Options

**Date:** December 2, 2026  
**Course:** Foundations of Finance – Fall 2026  
**Institution:** NYU Madrid

---

## 1. Session Overview

Session 27 was a final review class centered on the **Sample Finals A and B** and on the type of reasoning expected in the exam.

The main areas reviewed were:

- Present value and perpetuities.
    
- Bond pricing.
    
- Holding Period Return.
    
- Interest-rate changes and bond prices.
    
- Forward rates.
    
- Equity valuation.
    
- Beta, CAPM and the Security Market Line.
    
- Systematic versus idiosyncratic risk.
    
- Portfolio Theory.
    
- Risk-free asset combinations.
    
- Binomial option pricing.
    
- Replicating portfolios.
    

The recurring instruction was:

> **Try to solve the problem before looking at the solution.**

Understanding the mechanics matters more than reproducing a memorized answer.

---

## 2. Present Value Remains the Foundation

The session again returned to the fundamental valuation principle:

$$
\boxed{  
Value=PV(Future\ Cash\ Flows)  
}
$$

For a perpetuity:

$$
\boxed{  
PV=\frac{C}{r}  
}
$$

The same logic appears throughout the course:

- bonds;
    
- stocks;
    
- projects;
    
- derivatives.
    

The financial instrument changes, but the valuation architecture does not.

---

## 3. Bond Pricing Review

A bond is valued as the present value of:

1. Future coupons.
    
2. Face value.
    

Thus:

$$
\boxed{  
P_0=  
\sum_{t=1}^{T}\frac{C}{(1+y)^t}  
+  
\frac{FV}{(1+y)^T}  
}
$$

For an annual coupon bond, students should be able to calculate the remaining bond price when market yields change.

This is essential for HPR problems.

---

## 4. Bond HPR and Changes in Yield

One Sample Final question considered a 10-year 5% coupon bond purchased at par.

One year later, immediately after the first coupon, the yield on comparable 9-year bonds falls to:

$$
4\%
$$

The key reasoning comes before the calculation.

If yields fall:

$$
\boxed{  
Yield\downarrow  
\Rightarrow  
Bond\ Price\uparrow  
}
$$

Therefore the investor receives:

- the coupon;
    
- plus a capital gain.
    

So:

$$
\boxed{  
HPR\gt 5\%  
}
$$

before performing any detailed arithmetic.

This is an important exam technique:

> **Use economic intuition to eliminate impossible answers before calculating.**

---

## 5. Calculating the Sale Price

After one year, the original 10-year bond has:

$$
9
$$

years remaining.

Therefore its sale price is based on the present value of nine remaining coupons and the face value using the new market yield.

$$
\boxed{  
P_1=  
C\left[  
\frac{1-(1+y)^{-9}}{y}  
\right]  
+  
\frac{FV}{(1+y)^9}  
}
$$

The Holding Period Return is then:

$$
\boxed{  
HPR=  
\frac{Coupon+P_1-P_0}{P_0}  
}
$$

The important distinction is that we are calculating the **sale price one year later**, not the original purchase price.

---

## 6. Heuristics Before Exact Calculation

The class also discussed using a rough rule of thumb to understand the direction and approximate magnitude of a bond-price movement.

The exact answer should ultimately come from proper valuation.

But before using the calculator:

$$
\boxed{  
Rates\ Down  
\Rightarrow  
Prices\ Up  
}
$$

and longer remaining maturity generally means greater sensitivity to interest-rate changes.

This gives a useful reasonableness check.

---

## 7. Forward Rates

The session briefly reviewed the Expectations Hypothesis.

If the one-year spot rate and two-year spot rate are known, the implied one-year forward rate one year from now satisfies:

$$
\boxed{
(1+r_2)^2 = (1+r_1)(1+f_{1,1})
}
$$

Therefore:

$$
\boxed{
f_{1,1} = \frac{(1+r_2)^2}{1+r_1}-1
}
$$

Again, the formula is simply an application of **no-arbitrage across time**.

---

## 8. Equity Valuation and Beta

The class reviewed the relationship between beta, required return and price.

CAPM gives:

$$
\boxed{
k=
R_f+\beta(E[R_M]-R_f)
}
$$

If beta increases:

$$
\beta\uparrow  
\Rightarrow  
k\uparrow
$$

For a constant-growth stock:

$$
\boxed{  
P_0=\frac{D_1}{k-g}  
}
$$

Therefore, holding dividends and growth constant:

$$
\boxed{  
\beta\uparrow  
\Rightarrow  
k\uparrow  
\Rightarrow  
P_0\downarrow  
}
$$

This also tends to reduce valuation multiples such as the P/E ratio.

---

## 9. Total, Systematic and Idiosyncratic Risk

Another Sample Final problem reviewed the decomposition of risk.

Total variance can be expressed conceptually as:

$$
\boxed{
Total\ Variance =
Systematic\ Variance
+
Idiosyncratic\ Variance
}
$$

Under the single-index/CAPM framework:

$$
\boxed{
Systematic\ Variance = \beta^2\sigma_M^2
}
$$

Therefore:

$$
\boxed{
Idiosyncratic\ Variance = \sigma_i^2-\beta_i^2\sigma_M^2
}
$$

If the question asks for the **fraction** of total variance that is idiosyncratic:

$$
\boxed{  
\frac{\sigma_i^2-\beta_i^2\sigma_M^2}{\sigma_i^2}  
}
$$

An important exam warning:

> **Variance and standard deviation are not the same thing.**

If the question asks about variance, square the standard deviations.

---

## 10. Portfolio Theory: Look for Structure

One problem compared two portfolios containing risky assets A, B and C.

Portfolio 1 invested:

- 40% in A;
    
- 40% in B;
    
- 20% in C.
    

Portfolio 2 invested:

- 20% in A;
    
- 20% in B;
    
- 10% in C;
    
- 50% in the risk-free asset.
    

The important observation is that the risky portion of Portfolio 2 has exactly the same proportions as Portfolio 1:

$$
40:40:20
$$

Therefore Portfolio 2 can be understood as:

$$
\boxed{  
50\%\ Portfolio\ 1  
+  
50\%\ Risk\text{-}Free  
}
$$

The problem becomes much simpler once this structure is recognized.

---

## 11. Risk-Free Asset and Correlation

Combining a risky portfolio with the risk-free asset does not create a new source of risky movement.

The risky component remains the same underlying portfolio.

Therefore returns on the two portfolios move perfectly together in the simplified structure discussed:

$$
\boxed{  
\rho=1  
}
$$

The lesson is broader:

> **Before doing algebra, identify what the portfolio actually contains.**

Many apparently complicated questions become simple once the economic structure is recognized.

---

## 12. Security Market Line and Alpha

The Security Market Line gives the CAPM-required return:

$$
\boxed{
E(R_i) = R_f+\beta_i(E[R_M]-R_f)
}
$$

If a stock offers an expected return greater than the CAPM-required return for its beta, it lies:

$$
\boxed{\text{Above the SML}}
$$

and has:

$$
\boxed{\alpha\gt 0}
$$

Economically, this corresponds to an asset that is **underpriced** relative to the CAPM benchmark.

Why?

Because a lower current price implies a higher expected return.

Thus:

$$
\boxed{  
Underpriced  
\Rightarrow  
Expected\ Return\ Too\ High  
\Rightarrow  
Above\ SML  
}
$$

---

## 13. Portfolio Theory: What Students Must Know

The final review again emphasized three levels.

### Level 1 — Mechanics

Know how to calculate:

$$
E(R_P)
$$

and:

$$
\sigma_P^2
$$

### Level 2 — Diversification

Understand the role of:

$$
\rho
$$

especially:

$$
\rho=1
$$

and:

$$
\rho=-1
$$

### Level 3 — Risk-Free Asset

Understand combinations of:

- a risky portfolio;
    
- the risk-free asset;
    

and the logic behind the highest Sharpe-ratio portfolio.

The objective is not merely formula manipulation.

Students should understand what each portfolio represents economically.

---

## 14. Binomial Option Pricing Review

The final major exercise returned to options.

Suppose a stock currently trades at:

$$
S_0=40
$$

and in one year it can become:

$$
S_u=50
$$

or:

$$
S_d=30
$$

A call option has an exercise price such that its future payoffs can be calculated directly.

The objective is to calculate the option value today.

---

## 15. Replicating Portfolio

The call can be replicated using:

$$
\boxed{  
Stock+Bond  
}
$$

Choose the portfolio weights so that its future payoff equals the call payoff in **both states**.

If:

$$
C_u
$$

and:

$$
C_d
$$

are the option payoffs, solve:

$$
\boxed{  
C_u=hS_u+B_u  
}
$$

$$
\boxed{  
C_d=hS_d+B_d  
}
$$

or the equivalent stock-minus-bond formulation used in class.

Once the stock and bond positions have been found:

$$
\boxed{
Call\ Price\ Today = Value\ of\ Replicating\ Portfolio\ Today
}
$$

---

## 16. The Hedge Ratio

The stock weight can be obtained from:

$$
\boxed{  
h=  
\frac{C_u-C_d}{S_u-S_d}  
}
$$

This is the hedge ratio.

Conceptually it tells us how many units of the underlying are required to replicate the change in the option payoff.

However, the main exam objective is not the terminology.

The important point is:

> **Build a stock-and-bond portfolio with the same future payoff as the call.**

---

## 17. Why the Binomial Model Works

The entire exercise comes back to the Law of One Price:

$$
\boxed{  
Same\ Future\ Payoffs  
\Rightarrow  
Same\ Price\ Today  
}
$$

If the option and the replicating portfolio had different prices today despite producing identical future payoffs, an arbitrage opportunity would exist.

Therefore:

$$
\boxed{
Option\ Price = Replicating\ Portfolio\ Price
}
$$

This links the options block directly with the no-arbitrage ideas studied earlier in the semester.

---

## 18. How to Answer the Final

The class gave a useful practical instruction regarding written work.

If the numerical answer is correct and the method is evident, a long explanation is unnecessary.

But if a calculation goes wrong, showing the reasoning allows partial credit.

For example, writing that the option is being valued through:

$$
\boxed{  
\text{a replicating portfolio of stock and bond}  
}
$$

shows conceptual understanding even if an arithmetic error appears later.

Therefore:

> **Show enough work to demonstrate that you understand what you are doing.**

---

## 19. Do Not Memorize the Sample Finals

The Sample Finals are important practice material, but they should not be memorized.

The correct workflow is:

1. Attempt the problem independently.
    
2. Build the economic reasoning.
    
3. Perform the calculation.
    
4. Only then compare with the solution.
    

The key warning was:

$$
\boxed{  
Memorizing\ Solutions  
\neq  
Understanding\ Finance  
}
$$

The actual final may be simpler in some respects, but it will still require understanding.

---

## 20. Five Ideas to Remember

1. **Start every valuation problem by identifying the future cash flows and when they occur.**
    
2. **For bonds, falling yields mean rising prices; use that intuition before doing the arithmetic.**
    
3. **CAPM links beta to required return, and required return links directly to valuation.**
    
4. **In Portfolio Theory, identify the economic structure of the portfolios before using formulas.**
    
5. **Option pricing through the binomial model is another application of the Law of One Price:**

$$
\boxed{  
Same\ Future\ Payoffs  
\Rightarrow  
Same\ Price\ Today  
}
$$

---

## 21. Final Exam Checklist

Before the exam, students should be comfortable with:

### Time Value of Money

- Present value.
    
- Perpetuities.
    
- Discounting.
    

### Fixed Income

- Bond pricing.
    
- Yield-price relationship.
    
- HPR.
    
- Reinvestment.
    
- Sale before maturity.
    
- Basic forward-rate calculations.
    

### Equity Valuation

- Gordon Growth Model.
    
- Required return.
    
- Relationship between beta, $k$, price and P/E.
    

### Portfolio Theory

- Portfolio expected return.
    
- Portfolio variance.
    
- Covariance and correlation.
    
- Systematic versus idiosyncratic risk.
    
- Risk-free asset combinations.
    
- Minimum Variance Portfolio.
    
- Sharpe ratio.
    

### CAPM

- Beta.
    
- SML.
    
- Alpha.
    
- Underpriced versus overpriced assets.
    

### Options

- Call and put payoffs.
    
- Put-call parity.
    
- Replicating portfolios.
    
- One-period binomial pricing.
    

The final message of the session was methodological:

$$
\boxed{  
Understand\ First  
\rightarrow  
Calculate\ Second  
\rightarrow  
Check\ the\ Solution\ Last  
}
$$

---

# Transcription
2 de diciembre de 2026, 5:07 p.m.
58 min 52 s
Okay, I'm recording.  
What else?  
Yeah, you see that in August. I mean, I haven't seen it today. I was going to talk about that.  
So capitalization about 1 million.  
Let, let me look, let me look.  
when you go quick, because not just also in big, it's crazy. Worked out 1.49.  
It's crazy.  
I like it.  
Yeah.  
Yeah.  
This first download and we'll find out.  
Oh.  
Alright.  
I don't want to download it. Solutions. I will then build solutions and upload them.  
Yeah, yeah.  
So, it then also you.  
Yes, sir, there was a group.  
I have sent 2 times the same, sorry.  
Yeah, I have said I have said with you sample final A&B with solutions, and I want to...  
No.  
Yes, then.  
One month.  
There.  
110, Grace.  
Yeah, just one moment.  
I understand. What is my view regarding this?  
That what we have seen during this is October March, if we start the course.  
More or less September, yeah? When we start the course in video world, Friday, around Friday, a factory, yes?  
And we have seen how so.  
Went down, went down, four, more down.  
From this point, we can say more than...  
More than one, percent is, and in the meanwhile.  
Anthropic Ukraine public.  
And they both.  
Exactly about that more than 9090 this.  
Not only they got all this money, they are gonna borrow, they are gonna borrow this money, those problems, they are less gonna borrow the money they go.  
What I want you to see?  
On one hand, we have all things, we have all things we have here in the house.  
How do you calculate the price?  
by figuring out what dividends are going to be and calculating the set value of future cash flow. Yes?  
What is going to be in the near future, the dividends of and of entropy?  
We know, we know, and see it.  
Is entropy going to have dividends? We don't know. Is entropy going to work, going to grow?  
Group me.  
Good girl.  
We are talking about 1 billion companies.  
You understand what I mean? How much of this future growth is inside the price now?  
You understand what I'm saying? What I'm saying is that...  
What would I say?  
Capital Global Capital.  
This is our, this is for this.  
Great, yes.  
One point forty-five billion. Let me just look for, for example, Colgate.  
Forget it.  
Seventy total cut, total cut, 77 billion, 77.  
Is anthropic going to sell as an amount of money it was worth to pass to pass and to brass that whole country sell?  
But you understand a bit, they sell an incredible amount of 2 pass and two brats. Yes.  
Let me look for another company that is, I'm looking for aristocrats. We talk about this. Let me look for.  
Four 100.  
Yes.  
We have said that.  
Tropic is more than three times Coca-Cola.  
More than three times.  
Is anthropic going to serve?  
In terms of AI licenses.  
More than Coca-Cola, more than three times Coca-Cola.  
I will finish with PND. Do you know Brock?  
All of you know program number? Yes. Okay, perfect. Because it's a must. The company, all of you should know.  
Similar, similar to Coca-Cola, yes?  
Similar to.  
I'm talking about huge table phone banks.  
Control B.  
Which one of a small to bake? Yes, which one of you pay a close to?  
Two, which one, 20 or 200?  
Very.  
100.  
Very well.  
And what are the probabilities if you find something better to change subscription? Which one of you used to pay the GPP one? Yeah.  
I pay 20, 20 and 20.  
So, um...  
No, put you, put you, put you. Maybe not. Yes, put you.  
Gemini, GPT, and club, because each one will need something different, yes?  
And.  
I don't want to pay more, because with this, I've got enough, but probably, people that have group, they say it's amazing.  
Two 100.  
Yeah, constantly, 200 means.  
One 1400 yearly, yearly.  
But personally, I did that.  
Market cap includes an important part of future growth, yes?  
Whatever, what we have seen is something incredible, because at the same time, at the same time that we have seen, we have seen NVIDIA.  
Right, going down.  
They have put these in the market, drop it in the market.  
And personally.  
I think that everything is alive.  
Everything is out. Yes? What is going to happen tomorrow at 4 Panistan?  
Yes, and one going to be the Congress.  
Tomorrow, Jensen Juan is gonna be in the country.  
What wrong has said yesterday?  
The US government was going to invest in Nvidia, and because of that, yesterday the price of Nvidia went a little bit down.  
But what I want you to say, or to think, what I want you to...  
Yeah, we think about it.  
And we are talking about something that is absolutely complex. In all the evaluations, we are including...  
Let me look for...  
There's not.  
Is back.  
Regarding this, I want you to see this number.  
That is earnings ratio 400. What I'm saying is that we are talking about incredible numbers. Yes, we are talking about crazy things. Once I have say all these things, let me here.  
I will find out: one, two.  
Oh.  
Final. Do you have any particular questions regarding temple finals?  
Let me go, yeah.  
What is the value today of a perpetuity that pays 100?  
Yeah, this one.  
Blues.  
Then you buy a 10 year 5% annual coupon bond one year later, just after the first coupon.  
As fallen, what is the one year HPR if you sell the the on the people?  
One port, I think we got in this.  
You buy a big year, 5%, one year, later as a third year, you buy.  
Five percent at part, yes, and with you, you have all these.  
At least, you have both this. Yeah, one year later, just after the first coupon.  
The yield on nine year bonds of the same increase has fallen 4%, yes?  
Has fallen for person and.  
You sell the bomb, you immediately sell the bomb, yes?  
If the deal has four or person, the deal has four or person.  
New budget, the new budget is going to get a 4%. Make sense? So I was expecting to get a 5% and the new budget is going to get a 4%.  
So I will get more than expected. expect to get 5%, so the HDR should be higher. Make sense?  
Another way, in order to think about this, is that what happened in the best?  
Go up, so you are selling a higher price on the state.  
So, H.E.R. will be.  
Higher than 5%.  
So, B is not correct, A is not correct, and now...  
We should think about, we should think between 7% and  
Well, person, yes.  
How can we get the number? We can do the number and calculate it, yes, and the heuristic would be...  
The heuristic, heuristic, yes, a rule of thumb.  
How can I approach which one is correct?  
Five, 4.  
I was expecting it.  
Five 10 years.  
Instead of five in the years, like nine years, sorry, instead of five in the years, the new buyer is going to get a 4%, nine years, yes, so I will get instead of...  
Five.  
101.  
The new body is going to get 49 years, so it's going to seize or see it's going to lose.  
One for one percent in nine years, so I will get...  
Of one person, but we compounded in nine years.  
Rule of thumb.  
Black, black.  
Five plus 9, remember, personally, I don't know if it is correct, yes, but personally I would say 12 person.  
Yes, we can do the number, take the numbers. Yeah, you want me to make the number? OK.  
Let me.  
Okay.  
Ten years and nine for 10 years is 5%, this is 4%, yes.  
Phone with coupons.  
And what I will do is...  
I'm not, because you should use X. I mean, you cannot use X, yes? And he's talking about a bond with coupons, yeah?  
How can I approach this number?  
Who can I approach this number?  
Hmm.  
We've asked you.  
I can get the approximation with a zero. I can say 65%, but I vote so.  
Those.  
1 + 5%.  
Right, the thing.  
And I'm gonna sell it one year after for...  
1000 over plus this approximation is not.  
Right, yes.  
Difference, yeah.  
A value.  
Fourteen percent, yes, because it's about pay of coupons.  
The number I would say is 12.44. Let me see the solutions.  
Because let me see not the solution, let me see how.  
It has been calculated in this one.  
They have calculate this with the.  
We gotta be, yep.  
You're not gonna find something like this, this, you understand what I mean?  
What, what is the problem with this exercise?  
What is the problem with?  
This exercise that if you don't have a calculator.  
If you don't have a calculator.  
Sorry, you don't have Excel.  
I played the play sofa.  
Let me take the marker.  
What is the difficulty of this exercise?  
That calculating the price of the zero of the bone, yes, you don't like 50 / 1.04 50 / 1.04 right to the second plus that's payment 1050 / 1.0.  
For right, yes.  
I'm doing this, I mean, sorry.  
How can you calculate this? Can we do formula? You can say 50 / 4% times 1 - 1 plus.  
Four percent rise to the nine, yeah, this is.  
The sum of all coupons, present value for coupons, yes.  
Plus.  
One 1000 / 1.04 price, yeah.  
This is a problem in order to get the price of the gold.  
On my hand, I have to read some of languages, yes.  
And then I have my face up. I like this. I like you to have this exercise.  
Sample meter on sample fire, yes, in order to think about that.  
That you are not gonna find something in this sense.  
Or, or probably just, I mean, I don't know it yet.  
But whatever. Any questions?  
One quick question: I just want to confirm, for the first half of the formula, we use 9 because you're calculating 13.  
He is mad.  
But you.  
I use mine because after one year I have bought it here. I have bought a 10 year, yes, but I'm not calculating the price at which I have bought, but the price at which I have bought it is 1000.  
I'm operating the price at which I'm going to sell it. And I'm selling this one here.  
Why I'm using 9? Because one year later, Machinity becomes 9.  
Yeah, if it if it's one year later.  
No, will be with 10 years of activity. Oh, it's a 10, yeah.  
Okay.  
Then, the one-year risk-free silo con bond yield is 3%.  
and the two year deal is 4% under the expectation hypothesis, what one year? Yeah, you know how to do this?  
With the formula, yep, with the same one plus this 4 * 1 plus the power is equal to 1 + this four price to the second.  
Okay.  
Looking for...  
I'm looking for options. Yes, all less, all less, constant earnings, payout, and growth.  
Split that rice.  
Price and information will all ends and constant.  
If affirms beta increase.  
Its price over earning ratio will.  
The.  
Billy.  
Right, over early, yes.  
Earnings.  
You better increase it, yeah.  
I don't know.  
Yeah, you better think, Chris.  
But how many bed increases?  
Cost of Capita.  
No.  
So, event increases.  
But the capital increased this.  
Thinking about...  
Constant dividend. Yes, for you complete the price. I am win dividend over. OK, invest increases.  
OK, increases, increases, price will increase.  
So, guys, every question will decrease, yeah.  
Yes.  
Can you get it from me?  
S and F, but there's a man.  
With.  
I hope we move here. This is just just all in order to work to work with.  
They go.  
In this case, do that, right?  
In this case, no, no, in this case, this is it.  
And also, I can say, price zero, imagine that the dividend will grow at a constant rate, yes? The dividend will grow at a constant rate in a linear one over K minus the growth rate, yes?  
Hey, kids.  
Athens.  
A stock has a beta of one.  
and a volatility standard deviation of 25. And the volatility of the market portfolio is 20%.  
What fraction of the stock's variance is idiosyncratic? Yes, assume that the gap in holds, yeah.  
This question has to do with...  
Understanding, in order to answer this question, you should first know the difference between idiosyncratic and systematic. Yes?  
When talking about Market Markovic, variance of the portfolio is equal. Yes, variance includes everything, both idiosyncratic.  
Yes, and the formula you got in the slides, the formula is...  
The variance, total variance, yes.  
Of the asset, it's equal to.  
variance, the idiosyncratic part of the variance plus the...  
Systematic. Yep, how do you calculate the systematic by doing variance on the market times?  
Beta square, yep.  
One.  
And volatility of twenty-five percent.  
The volatility is 25.  
Person.  
And the volatility of the market is 20%.  
Here.  
One, yep.  
Careful.  
Because what fraction of the stocks values, yes?  
We are not talking about deviation. We are talking about the violence.  
Which fraction?  
is idiosyncratic.  
We are talking about the variables, yeah?  
Simple, the idiosyncratic part.  
It's going to be.  
One minus total, which fraction we are looking for? A percentage? The fraction we are looking for is 1 minus.  
The systematic over.  
All the values, yes?  
One mind is the man over the right.  
Yeah.  
But you have all the something. I have said with you all the something.  
Okay.  
Consider 3 risky assets, A, B, and C.  
Whose pairwise correlations are all positive, but less than one?  
Portfolio one invest 40% in A.  
Forty percent in B and 20% in C.  
Portfolio 2 invest 20% in A, 20% in B, and 10% in C.  
And the remaining 50% in the risk.  
What is the correlation between the returns on portfolio? One and two.  
This question is here in order to make you think about relationships between and not only think.  
Did you see?  
Once I'm gonna answer, this will not make too much sense. Once I answer, it makes sense before answering, yes?  
Anyone can help me with this?  
Body.  
In A, 40 in B, 20 in C? Yes, how much is 40, 40, and 20?  
Hundred, yes.  
And now, portfolio 2 has 20, 20 and 10.  
If you are 20, 20, and 10, how much is this?  
Big.  
So, how much is invested in the risky asset?  
Basically.  
Okay, now.  
40 / 20.  
40 / 22 again. I'm thinking about as I see 20 / 10.  
What I want you to see?  
But I have same proportion.  
Pay proportion on asset A, B, and C.  
You understand what I'm saying?  
What only changes is the amount.  
Those you have on asset on the risk.  
Yep.  
So, you have same proportion.  
You have same proportion, and the only thing that change is the risk free asset.  
Did you see that you have the same portfolio?  
So, paperwork.  
Instead of talking about passage A, B&C.  
I can take, I can talk about portfolio.  
Thanks.  
I said X, yes?  
Are you following me?  
So, what do I have?  
I said X alone, and I said X combines with the.  
Are you following me? What you were going to say? You can go first to the last step, yeah, maybe X.  
It is, I have, I said, hey, yes.  
I'm gonna combine A.  
We never reach the asset, 50% on is this asset a 100%.  
What was it? Yes, it is both. And if I combine, I said, hey, with the wish.  
I will get here the 50% debt.  
Why all those that combines us at A with the wish we as at A on our line?  
Because all of these assets has perfect correlation.  
Again, what are, what are you doing here?  
What I'm doing here, I'm not combining 2 portfolios. I'm combining a stock along with the same stock and the risk we have. The correlation is.  
Perfect. Wow.  
Same store, but yeah.  
The rest of the questions, sorry, the rest of the answers would be between zero and one, yes?  
But one important thing.  
Have no, we have not done one single exercise with three.  
The program set with their work or with three assets.  
Here, currency portfolio week to week. I'm going to ask.  
If you were learning for a portfolio with three assets, the most complicated thing you can get is 2 assets and a wish.  
Yeah, but this is here in order, make you think.  
Yeah, if you combine, if the remaining 50% for portfolio 2 was like just a different stock completely, would it still be 1? No, it has to be risky. I mean, if this, what is the problem in case this is risky?  
That the correlation between the and all assets in zero.  
And the correlation of all stocks that combine with the risky asset is better.  
If you were using a different asset, if you will be the risky asset, then you will be diversified.  
The only exception is in case the correlation between the...  
There, the four assets, the portfolio will be perfect.  
Correlation among them is perfect, then you cannot diversify.  
In which case, you cannot diversify.  
What means the correlation to be one? What does this mean?  
Then you penalty version.  
Why you cannot differ away Greece?  
You know we will be using a paper message.  
It would be lower than one. Main that instead of this being reached, it would be an asset that has positive correlation, but less than one. Yes?  
Then the answer would be between zero and one.  
Between 0 and what?  
And since.  
Okay.  
I said A has an expected return of 8% and standard deviation, I said B, but it's expected return on my portfolio. This is simple to do. Yeah, this is just putting the numbers and getting.  
If a stock is under priced relatively to its value under the capital, where does it plot relative?  
To the SML, let me do this one, yeah.  
If you want me to go, we are not going to have time in order to go through all. If you want me to go, anyone, particular destiny.  
Okay, maybe, yes.  
This is the SML. Yeah, this line.  
For an event.  
Is that?  
The SML tells me this is on A, we are on A, yes, and the SML.  
We don't A is with.  
Right, that's.  
Yeah, A times we thought of the market minus the risk.  
In for beta one, the return on the.  
Now.  
I have a boy.  
If there is a...  
For City Alpha.  
What is the point if there is a positive of this?  
We don't, the stuff should be a.  
But.  
We have.  
a positive alpha. If we have a positive alpha, if this gap is positive, it means that the cabin.  
That is not whole, yes?  
Let me stop, let me drop, let me stop.  
Reprise.  
The price of the stock?  
If these were, well, that is the price of the stroke should be.  
Are you there?  
Over.  
Return on it. Make sense?  
You should take the breaths.  
For example.  
You are at the time, and this is 10%, yes?  
The price of the stock should be.  
But, except.  
What if there is a positive difficult one?  
If there is a P alpha, we exaggerate this, yes.  
They will be then gonna eat with.  
So, if there is a positive part.  
There is alpha 2 over.  
Yes.  
What are you using?  
But the price is 10.  
And we know that the price will be 20 in this cabin hall.  
If the price is 10, it should be 20, or is the price of the slope compared with the slope?  
Drives to be 20 and this step would be bye.  
Yes, because it's under price.  
So, I mean, here.  
If I stop these underprises.  
Where does it go?  
It lies about the accent.  
Make sense?  
You understand that they're very reasonable.  
Okay.  
The expected return on the market portfolio is 9%, the standard deviation is 18, the cap and hold is, this is simple, this is just applying the formula, the SML formula, yes.  
The expected return on the market portfolio is 9%, the standard data issue is 80%, and we free assume that, but at least the standard is efficient.  
Portfolio.  
With a beta of 8.8.  
That the record is 9, standard deviation target is 80%, and the rate is.  
Yes.  
Oh, thanks.  
Final album.  
We did it in class, not this exercise, we did one like this, and I prefer, and I can do at least on.  
Do you remember adding the whole the binary envelope?  
How can we calculate the price of a call? By first, a portfolio that consists of one stock and all.  
Yeah.  
People.  
A stock currently sells for 40 at the end of one year; it will be worth 50 or 30, yes?  
Let's go.  
Body.  
Fifty or 6, 60 or 50, make sense?  
Then.  
Risk rate is 5%.  
You can forget about the head ratio. I'm going to tell you now what is the head ratio, but with an exercise.  
This is the store, yes.  
Let me calculate the ball.  
The bone is 100.  
One 105 and 105, yes.  
Are you following me?  
Now, I am asked to play.  
The value of the price of a call with an exercise price of volume, yes?  
What is the price? I don't know the price of the ball.  
What are expected cash flows?  
If the strike is falling.  
Here, I will bed.  
This, oh, 50, yes, alright.  
Yeah, 50.  
Are you following me?  
I mean, it should, that should not care.  
You can assume it's 100 because at the end.  
Did you use you think?  
Yeah, you think 1000?  
I don't, it does not matter how much is face value of the bone, because what matters is the relationship between 100 and 100.  
We are gonna use, let me draw the question, the point is, you use 1000.  
Here, you will have 1000 again, and at the end, the FA will cancel, because we are just interested in the proposal.  
40, 50, 30, yes.  
What is cash flow at the end?  
Yeah.  
Then, and see, yes.  
Let me.  
First, calculate the question, yes.  
General equation.  
The call will come see.  
In a portfolio.  
Wait, one, thanks.  
Stop minus weight 2 * 0, yeah?  
Did it?  
Let me start here, 50 is equal to weight one times the stock minus.  
For one times the stock, the stock is 50.  
Minus.  
With 2 * 100, yes.  
And then, Betty.  
Okay.  
Sorry, weight one times 50, 9 weight 2 times 105 is.  
Okay.  
Zero.  
East.  
Weight one times 30 minus.2 times.  
One 100, yeah.  
And then, thanks to these two equations, we can calculate weight one, weight two, and once we times to these equations, we can calculate weight one, weight two, yes, and once we know this, we can calculate 4 is going to be equal to weight one times.  
Forty.  
Minus.2 times.  
Yeah.  
Overly.  
What I have done is first, I have been solving this.  
I have calculated the portfolio in the future.  
I think the best.  
Knowing payoffs in the future, I can say that if these two portfolios will have same payoff,  
In the past, the price should be the same, and payoffs in the future, same price today, yeah.  
What is H ratio? I have not gone through that in class. H ratio is this low.  
Of the like and some formula.  
When you calculate the derivative over the underlying.  
And raise you.  
This, you know, black control formula.  
This ratio.  
It has this way.  
You calculate this weight and this weight is reference. But you don't know, you don't need to know. You just need to know that a portfolio, combining a portfolio, and the volume.  
When you can calculate the address, yeah?  
Then we calculate things and we calculate.  
I'm gonna, this, this one, yes.  
Then gonna be equal to.  
Twenty times with one, yes?  
So.  
With one is going to be equal to 50%, yeah?  
And if I know that this is 50%...  
We, from here, I say that.  
By 2 is gonna be equal to over 105.  
Yes.  
Fifty percent 25, 9 is 10, 50.  
Is it waiting?  
Yeah.  
And once we know with two, we can say that the call is gonna be equal to 250 * 40.  
Fifty times 40, 20 minus.  
Andre.  
Nine 100.  
Times 15 / 100.  
Yeah.  
Yeah.  
Ready number.  
Do you want us to just explain our work, or should we also include a sentence?  
And how much? In this case, in this case, yes, if you just...  
I mean, I would like to know that you understand that what you are doing is combining a stroke and a bone with an alcohol.  
I'm glad we write that in.  
By doing the maths, if you do that maths in this way, I will understand that you understand.  
Bye.  
I want you, I mean, if you get the perfect number, I will not look for anything.  
But if you...  
Get a crazy number, at least I would like to see something.  
You just write the number, I would think that you are playing.  
The more you don't need to write.  
Something long, yes, and combining a stock and a ball with Singapore.  
And then if you write anything.  
So they work, but there are times that you can or you should do some work.  
There is a lot of work to do.  
Again, it's simple if you answer.  
It depends if you do things perfectly.  
I will not look for it.  
Is you?  
make a little mistake, I will take into account a little mistake.  
But if you make a disaster for some.  
I will try to more things you have with them and more extra, extra point you again.  
What were nothing?  
things that you would write would be juice against.  
So, I will try to, and I didn't have any problem me writing all of you.  
And how many people?  
I see people, and I can do.  
I far from.  
In this morning.  
Minister.  
Let me tell you.  
You could see how things work, yeah?  
There's.  
My piece of advice.  
Thank you.  
I should go to back. Oh, OK, sure. No, I thought you were going to take the.  
May it be of a place?  
Trying to understand, yes, this first one is a little bit more.  
People.  
This second one.  
Works over, so in first sample meter one.  
Is great, for example, final one is great for review.  
For example, Finance 2, page U2.  
Thanks, sir.  
Did you know how to do perfectly both?  
No, I understand. How to do it perfectly, you are not going to have any problem with the plan.  
But if you memorize this, you would be like parallel solution really. The point is in understanding. If you compare why you know the solutions, finally it's going to be more simple than this.  
The problem with this is that I have I have you the solution.  
Exactly.  
Any questions?  
No.  
Today is Wednesday.  
Finally is Friday.  
Cortana, really?  
Or, I will try my best to be here as sooner as possible, but I need also to make photographs.  
I have a meeting. Do you have, Olivia, any question or question, any exercise do you want me to go through?  
OK, then I think we are done.  
Try to solve it by yourself.  
Before looking at the solution, yes?  
And see you on Friday.  
When?  
You can make, you can send me a WhatsApp 5 minutes before. Next Wednesday. OK, next Wednesday.  
I no, I think it's at 4.  
At 4, and...