---
titulo: "Foundations of Finance – Session 26: Final Review – Time Value of Money, Bonds, Equity Valuation and Portfolio Theory"
fecha: 2026-11-30
curso: "Foundations of Finance (Fall 2026)"
sesion: 26
asignatura: Foundations of Finance
institucion: NYU Madrid
tipo: sesion
estado: impartida
---

# Foundations of Finance – Session 26

## Final Review – Time Value of Money, Bonds, Equity Valuation and Portfolio Theory

**Date:** November 30, 2026  
**Course:** Foundations of Finance – Fall 2026  
**Institution:** NYU Madrid

---

## 1. Session Overview

Session 26 was primarily a **final-exam review session**.

The class returned to the fundamental structure of the entire course:

$$
\boxed{
Future\ Cash\ Flows
\rightarrow
Discounting
\rightarrow
Present\ Value
}
$$

From that foundation, the session reviewed:

- Time Value of Money.
- Perpetuities and annuities.
- Bond pricing.
- Holding Period Return.
- Reinvestment of coupons.
- Equity valuation.
- CAPM and the cost of equity.
- Multistage dividend valuation.
- Portfolio expected return.
- Portfolio variance.
- Correlation and diversification.
- Minimum Variance Portfolio.
- Combining risky portfolios with the risk-free asset.
- Sharpe ratio.

The central message was simple:

> **Almost everything studied during the course can be reconstructed from a small number of fundamental principles.**

---

## 2. The Most Important Formula in the Course

The class returned to the Time Value of Money.

A future cash flow has present value:

$$
\boxed{
PV=\frac{FV}{(1+r)^t}
}
$$

This formula is the foundation for:

- bonds;
- stocks;
- projects;
- perpetuities;
- annuities;
- corporate valuation.

The key intuition is:

$$
\boxed{\text{Time Matters}}
$$

and:

$$
\boxed{\text{The Discount Rate Matters}}
$$

As the discount rate increases:

$$
PV\downarrow
$$

For the same amount of money invested today, a higher required return implies a larger future value.

---

## 3. Perpetuities and Annuities

A level perpetuity has present value:

$$
\boxed{
PV=\frac{C}{r}
}
$$

An annuity can be understood as the difference between two perpetuities:

- one beginning today;
- another beginning after the final annuity payment.

The important message was not to memorize every formula independently.

Instead:

> **Understand how the formulas are constructed from present value.**

---

## 4. Bond Pricing

A bond is simply a collection of future cash flows.

Therefore:

$$
\boxed{
P_{Bond}
=
PV(Coupons)
+
PV(Face\ Value)
}
$$

For a bond paying coupon $C$, face value $FV$, yield $y$, and maturity $T$:

$$
P_0
=
\sum_{t=1}^{T}
\frac{C}{(1+y)^t}
+
\frac{FV}{(1+y)^T}
$$

Again, the logic is the same:

$$
\boxed{
Price
=
PV(Future\ Cash\ Flows)
}
$$

---

## 5. Coupon Rate and Yield

The session reviewed the relationship between coupon rate and yield.

If:

$$
Coupon\ Rate=Yield
$$

then the bond trades approximately at:

$$
\boxed{\text{Par}}
$$

Thus, for face value:

$$
100
$$

the price is:

$$
100
$$

when coupon rate and yield are equal under the standard conditions discussed.

---

## 6. Holding Period Return

A major review exercise involved buying a bond, receiving coupons, reinvesting them and selling the bond before maturity.

The general idea is:

$$
\boxed{
HPR
=
\frac{Ending\ Wealth}{Beginning\ Wealth}-1
}
$$

Ending wealth may contain several elements:

- reinvested coupons;
- coupons received at the selling date;
- sale price of the bond.

Therefore:

$$
\boxed{
Ending\ Wealth
=
Reinvested\ Coupons
+
Current\ Coupon
+
Sale\ Price
}
$$

This exercise integrates several parts of fixed income into one problem.

---

## 7. Reinvestment Risk

The review again highlighted that bond return does not depend only on the yield observed when the bond is purchased.

If coupons are received before the investment horizon, those coupons must be reinvested.

Therefore realized return depends partly on:

$$
\boxed{\text{Reinvestment Rate}}
$$

This is why:

$$
\boxed{
YTM
\neq
Automatically\ Realized\ HPR
}
$$

if coupons are reinvested at different rates or the bond is sold before maturity.

---

## 8. Selling the Bond Before Maturity

If a bond is sold before maturity, its sale price depends on the yield prevailing at that time.

The remaining future cash flows must be discounted using the new market yield.

Therefore:

$$
\boxed{
Yield\uparrow
\Rightarrow
Bond\ Price\downarrow
}
$$

and:

$$
\boxed{
Yield\downarrow
\Rightarrow
Bond\ Price\uparrow
}
$$

The session again reinforced the central bond mantra:

> **If interest rates go up, bond prices go down.**

---

## 9. Equity Valuation

The next review block moved from bonds to stocks.

The principle remains unchanged:

$$
\boxed{
Stock\ Price
=
PV(Future\ Cash\ Flows)
}
$$

For equity, those cash flows may be represented by dividends.

For a constant-growth stock:

$$
\boxed{
P_0=\frac{D_1}{k-g}
}
$$

where:

- $D_1$ = next dividend;
- $k$ = required return on equity;
- $g$ = growth rate.

---

## 10. Multistage Equity Valuation

The class reviewed a company that pays no dividends during an initial high-growth period.

Suppose:

- no dividends are paid during years 1–5;
- the first dividend appears in year 6;
- from year 6 onward dividends grow at a constant rate.

At year 5:

$$
\boxed{
P_5=\frac{D_6}{k-g}
}
$$

The value today is then:

$$
\boxed{
P_0=\frac{P_5}{(1+k)^5}
}
$$

If dividends existed during the first five years, their present values would also be added.

This illustrates a fundamental principle:

> **A company can have value today even if it pays no dividends today.**

What matters is the present value of future cash flows.

---

## 11. CAPM and the Discount Rate

To value equity, we need the required return:

$$
\boxed{k}
$$

The session reviewed CAPM:

$$
\boxed{
k
=
R_f
+
\beta(E[R_M]-R_f)
}
$$

For example, if:

$$
R_f=2\%
$$

$$
\beta=3
$$

and:

$$
Market\ Risk\ Premium=5\%
$$

then:

$$
k=2\%+3(5\%)
$$

$$
\boxed{k=17\%}
$$

This required return becomes the discount rate used in equity valuation.

Thus:

$$
\boxed{
Risk
\rightarrow
Required\ Return
\rightarrow
Discount\ Rate
\rightarrow
Price
}
$$

---

## 12. Portfolio Expected Return

The session then returned to Portfolio Theory.

For two assets:

$$
\boxed{
E(R_P)
=
w_AE(R_A)
+
w_BE(R_B)
}
$$

The expected return of a portfolio is simply the weighted average of the expected returns of its components.

This part is straightforward.

Risk is where diversification appears.

---

## 13. Portfolio Variance

For two risky assets:

$$
\boxed{
\sigma_P^2
=
w_A^2\sigma_A^2
+
w_B^2\sigma_B^2
+
2w_Aw_BCov(A,B)
}
$$

and:

$$
\boxed{
Cov(A,B)
=
\rho_{AB}\sigma_A\sigma_B
}
$$

Therefore:

$$
\boxed{
\sigma_P^2
=
w_A^2\sigma_A^2
+
w_B^2\sigma_B^2
+
2w_Aw_B\rho_{AB}\sigma_A\sigma_B
}
$$

Students should be able to work with this formula and understand the economic meaning of each term.

---

## 14. Correlation and Diversification

Correlation determines how much diversification can reduce portfolio risk.

### Perfect Positive Correlation

If:

$$
\rho=1
$$

the assets move perfectly together.

Diversification benefits are minimal.

$$
\boxed{
\rho=1
\Rightarrow
Maximum\ Portfolio\ Variance
}
$$

for the given individual volatilities and weights.

### Lower Correlation

As correlation decreases:

$$
\boxed{
Portfolio\ Risk\downarrow
}
$$

### Perfect Negative Correlation

If:

$$
\rho=-1
$$

it may be possible to construct a portfolio with:

$$
\boxed{\sigma_P=0}
$$

for the appropriate weights.

The key lesson is:

$$
\boxed{
Diversification\ Depends\ on\ Correlation
}
$$

not simply on the number of securities.

---

## 15. Investment Opportunity Set and Minimum Variance Portfolio

Combining risky assets generates an:

$$
\boxed{\text{Investment Opportunity Set}}
$$

Among these portfolios is the:

$$
\boxed{\text{Minimum Variance Portfolio}}
$$

which provides the lowest possible volatility available from the particular combination of risky assets.

The efficient part of the opportunity set contains portfolios offering the highest expected return for a given level of risk.

---

## 16. Adding the Risk-Free Asset

The next level of Portfolio Theory is to combine:

- a risky portfolio;
- the risk-free asset.

This produces a straight line in expected-return/volatility space.

Among all possible risky portfolios, the most desirable one is the portfolio with the highest:

$$
\boxed{\text{Sharpe Ratio}}
$$

where:

$$
\boxed{
Sharpe
=
\frac{E(R_P)-R_f}{\sigma_P}
}
$$

The Tangency Portfolio therefore maximizes expected excess return per unit of total risk.

---

## 17. Three Levels of Portfolio Theory to Master

The session summarized Portfolio Theory in three levels.

### Level 1 — Calculate a Portfolio

Students should know how to calculate:

- expected return;
- variance;
- standard deviation.

### Level 2 — Understand Correlation

Students should understand what happens when:

$$
\rho=1
$$

and when:

$$
\rho=-1
$$

and why diversification depends on correlation.

### Level 3 — Add the Risk-Free Asset

Students should understand:

- the risk-free/risky portfolio combination;
- the Tangency Portfolio;
- the Sharpe ratio.

---

## 18. Final Exam Priorities

The class emphasized several topics that students should be able to solve confidently.

### Fixed Income

- Bond pricing.
- HPR.
- Reinvestment of coupons.
- Selling a bond before maturity.

### Equity

- Equity valuation.
- Gordon Growth Model.
- Multistage valuation.
- CAPM as the required return.

### Portfolio Theory

- Expected portfolio return.
- Portfolio variance.
- Covariance and correlation.
- Diversification.
- Minimum Variance Portfolio.
- Risk-free asset.
- Sharpe ratio.

### Other Post-Midterm Topics

Students should also review:

- Market efficiency.
- Arbitrage.
- Law of One Price.
- Capital structure.
- Options.

---

## 19. The Architecture of the Course

The entire course can now be compressed into a relatively small conceptual structure.

### Time

$$
PV=\frac{FV}{(1+r)^t}
$$

### Cash Flows

Assets are worth the present value of the cash they generate.

### Risk

Greater uncertainty requires greater expected return.

### Diversification

Not all risk needs to be borne.

### CAPM

Systematic risk determines required return.

### No-Arbitrage

Equivalent future payoffs require equivalent prices.

### Valuation

$$
\boxed{
Value
=
PV(Future\ Cash\ Flows)
}
$$

This same architecture applies to:

- bonds;
- stocks;
- projects;
- companies;
- derivatives.

---

## 20. Five Ideas to Remember

1. **The Time Value of Money is the foundation of almost everything in the course.**

$$
\boxed{
PV=\frac{FV}{(1+r)^t}
}
$$

2. **Bond prices and stock prices are both present values of future cash flows.**

3. **Realized bond return depends on coupons, reinvestment rates and the price at which the bond is eventually sold.**

4. **Portfolio diversification depends fundamentally on correlation.**

5. **The course can be understood as one continuous chain:**

$$
\boxed{
Future
\rightarrow
Uncertainty
\rightarrow
Risk
\rightarrow
Required\ Return
\rightarrow
Discounting
\rightarrow
Value
}
$$

---

## 21. Before the Final

Students should be able to solve, without relying mechanically on memorized formulas:

- basic present-value problems;
- perpetuities and annuities;
- bond-pricing problems;
- HPR problems involving reinvested coupons;
- equity valuation problems;
- CAPM calculations;
- multistage dividend models;
- portfolio expected return;
- portfolio variance;
- covariance from correlation;
- diversification cases with $\rho=1$ and $\rho=-1$;
- combinations of risky portfolios and the risk-free asset.

The most important instruction from the session was:

> **Understand the mechanics. Do not simply memorize formulas.**

Almost every problem in the course comes back to the same principle:

$$
\boxed{
Move\ Cash\ Flows\ Through\ Time
}
$$

and then ask:

$$
\boxed{
What\ Risk\ and\ Return\ Are\ Required?
}
$$

---

# Transcription
November 30, 2026, 5:20 p.m.
57m 17s
Yes.
Now, I'm asking about, I'm asking you to fulfill first feedback, because you are just six people and people need test.
OK, the most important thing from this course, if you have a...
Most important, I think.
Okay.
Can you call your dad, your mom, mom, hey?
OK, now go out of class, go with me, and then load them. This is the most important thing, once I have said it.
Come back.
Time, every morning, what we have been doing during the course.
Adding many that you have.
You are going to have in three years, one, two, three payments. Today, in one, two, three. Yes, you are going to have.
Repayments of 100, yes?
Because.
Internet rates would be 0, or life would be so, so simple, but because what we will be doing is, yes.
Calculating.
Net present value, calculating net present value will be just the sum.
The other sound, 300, yes?
What is the point? That time matters.
Time matters, all months, time matters.
The rate, yes, and as the rate, the rate increases.
Money worth less the longer. Or on the other hand, as the rate increases, we can get more return for the same amount of money we pay today. Yes?
What we have been doing during the whole course?
What we have been doing during the whole.
We have, yes.
Time.
Calculating discounting free cash flows is yes, sum, yes. How do you calculate the price of the stock by summing future cash flow? We are going to see one.
We are going to take a perpetuity, this is the price, we are going to change the rate, yet how do we calculate the price of a loan? By selling your chart as well.
So, most important formula from this course is present value equals to face value over 1 + r twice to be.
With that formula, we can play.
Time to have on with that formula, we calculate the type of stock with this formula we calculate, we can calculate almost everything. Make sense?
Okay.
There.
Select.
Here we go.
On.
Bye now.
Hey.
And both final B.
Congrats.
Any information regarding that?
And also, no.
Okay.
I forgot about the duty.
I got a perpetuity. How do we how do we calculate price of opportunity? How do we calculate present value of opportunity?
The perpetuity is C.
Or do we calculate it?
When present value is equal to C over, make sense?
Here it is, is anybody? Yeah.
And how can we, how can we have this by leaving?
One 100 * 5%, for example, we will get 5555 whatever. Make sense?
Yeah.
Ben.
We have Ann and with me.
An annuity that has still a fixed amount of...
Payments, I think among both, or I think some.
Ahh.
A close number of fixed payments, yeah.
How can we calculate this annuity by doing?
The difference between 1 perpetuity that will last forever and a negative perpetuity that will start with t + 1, that is 1 perpetuity, 1 plus, right? Make sense?
What is that formula? Anna Louis.
Do you need to know the formula to memorize the formula? No. What I want you is to understand that what we are doing is playing with that. One thing we're learning about perpetuity is C over R, yes?
What if, because we have something, what if R would be 0?
Ah, we'll miss you.
Who kind of calculate for the value of the?
AB.
Makes sense.
Now.
Phone.
I'm gonna buy a bomb, yes?
Wait.
Yeah.
That one. I have a bone.
With coupon rate, Olivia, pay value 100 or 1000.
Oh. Hold on.
Hey, Anastasia.
Already go.
Bye.
Right, we know that person, yeah, so if face value is 100.
Five percent coupon rate.
One 105, yes.
I'm going, bye.
I'm going to buy this one today.
At that zero of 5%, the zero of 5%.
How should I calculate the price? By doing present value, future custom. All of you are with me.
So, the yield is the same as the in this case, yes.
In these cases.
How are we gonna calculate the price by doing price is equal to?
First coupon, first coupon.
Plus, present value of...
Say, call, yes.
Plus.
Yeah.
What I'm doing?
I am calculating.
That's it.
We love.
That person makes sense.
One year, two year, 10.
I'm going to rainbest.
I'm going to reinvest.
First coupon.
At the rate of...
Three percent, yes.
I'm going to remiss this first football.
At the rate of 3%, yes?
That's the first one.
Yes, because I'm gonna sell the volume here soon.
I'm gonna sell it.
Devon, get true.
At the yield of 4%, yes.
Make sense?
I want you to calculate HPM.
water. See you.
Two or three hours, yes.
Please calculate HPR.
Are you selling it after you've already received a second before?
Both.
Definitely really care, but I will.
It tends just one minute.
Immediately after I said, I will see, I will see, I will see the second coupon immediately after I said.
But we'll see that that's not really matter.
HPR, yes.
I'm gonna calculate it.
Hey CR, I will name.
It's your value.
Yeah.
Over person back.
First thing I need to come with is the price at which I have bought.
At which price I have bought home?
All of you?
All of you see that this is a parallel? Why? Because Google rate, same as the GO.
Who?
So.
100, yeah.
Enough.
I need to take into account these three payments, yes?
First payment being reinvested. Yes, I have received 5 and I'm going to reinvest this at that 3% rate for one year.
Yeah.
This is the first payment being read this.
Then.
I have received the second coupon.
I'm immediately after we're still in this, yeah?
I have four.
I have sore.
I've got four persons here, so...
And when you receive, I will have received, in case I didn't have solid, have received 105, yes, because I have solid.
I should be on this one plus four percent.
Makes sense.
This would be, yeah.
Makes sense.
Correct. Yeah. Yeah. No, I mean.
Correct, it is.
What should be the price?
Of the ball that we have received.
And immediately after, I have sold it. I have sold it at this price. Yes? What could be the price if instead of having sold it?
Sorry, having received and then said it, I will have said it.
You start to be ruling address.
What is the difference?
Between before and after.
I think I said it after.
These 5 are in my pocket.
Bye, you have solid before receiving this time.
This guy would be included in the price.
You understand what I'm saying?
But either way, it would just be the same, be the same, yeah, no, you don't have to discount it.
I mean, what you are doing is...
If you have received the coupon necessary, these five are in your pocket, and this came from the buyer on the other hand.
If you will have selling, yes, before being paid, you will be paying this. In fact, all this amount of money will came from the.
Absolutely.
Yeah.
The.
This will work for three years.
What I, what this exercise, why this exercise is important for me? Because at the end, you understand this exercise, you know, hold the world with a better one.
You know that is the amount of money, 100, what I have left this.
Then.
I have received this one year ago, and it's working for one year, then I'm receiving this today.
Of course, I believe in HPR within two years.
Make sense?
I don't think of it.
But you see that I have one, two, 3 payments.
And what I'm doing is just coming.
One, two, three payments.
But even that laps.
What I'm doing is playing.
Good morning.
In the drastic.
The transcripts, I think that, no, I think no. Transcripts include our formulas.
Marthas.
We have talked about fixing gold.
Are we because you can have zero combo, our bones, yes?
Imagine that.
Yeah, so...
Glasgow at Will.
You remember the video and all this stuff?
Present value of global opportunities.
Yeah.
Do you remember?
That is, we have seen video the first part of it, no, in quarterly.
Yeah.
We have seen in the second part of the.
But what I want you is to remember.
Imagine.
Welcome back.
That will grow.
For five years.
In five years, in five years.
The company will not pay dividend. Why? Because flow back ratio will be 100% and all money will be kept inside the company. Yes?
During 5 years.
Oh.
Five.
No.
It is.
Yeah.
And year 6.
You will receive a limited love.
Five.
And from year 6, this dividend will grow at a constant rate of...
Five person, yes?
See then.
This is going to be.
Five percent, dividend 7.
For 5%, no, but let me write 6.
Then 6 is going to be 6, then 7 is going to be 6 * 1 + 5 percent.
Dividend A, gonna be his dividend T.
Gonna be 6 * 1 + 5% price to be.
My moves.
I lose 6. Yep.
Follow me.
Then.
I am told.
All the information in order to get the discount break, and so, and I'm told that the risk rate is.
Two percent, yes.
And so, that beta of the company.
Peace.
I am told that the market premium, we don't know the market name, we rate this market premium is.
Person, what's 3?
Beta 3 risky rate 2% and market premium 5%.
I can clearly need the difference between it.
This information?
This information?
Is there? Yes, calculate that cost of equity, yes.
What's perfect with this in person?
Plus.
Is that?
Three times market premium, that is 5%, yes.
What I have to say is just SNL.
Hey, Shubi.
Is it working that you is right plus beta times?
Marcus, pretty good.
Yeah, this is a return, right? Yes.
And, yes, I write the numbers here. I will get that is 15 + 2, 70%.
Have got 17%.
And how do I calculate?
How do I calculate?
Knowing that old, like, ugly.
The price.
Zero.
I would calculate the price in zero by calculating.
Price with five over.
One plus the cost of equity price to the fees, yes?
In case I would have had dividends there.
I should include dividends.
and then calculating price in year 5 because there are no videos. Are you following me?
And then, I would like a great price in year 5.
By doing.
And what?
Six.
Over.
A - G.
So, what is the price today of that of that is 6 over?
Speaks over.
One plus 17 percent.
Price to the 5th times a 70%.
My knee is bad.
Person.
David.
Okay.
Yeah, so the return on equity is just the same as the...
It does market it.
Yes, it was market expect the company.
You don't know everything.
No.
What we have just seen?
One hand.
Fixing code.
The other hand.
Thank you.
You can call. Thank you.
And, dear, what are we doing?
A wedding present, are you a future?
You are working with that matter.
Call.
I agree, yeah.
Makes sense.
We are gonna move into.
Portfolio here.
We are going to move into portfolio here.
I know.
Have you got this option? I just go download option for next.
Also, if you have any questions, you can ask or question people.
But what I want you today?
Disco.
fully understand how to calculate a ball.
Polish understand how to calculate the price of a stock.
And then fully understand portfolio theory.
The bar before, yeah.
Big question regarding this.
The.
Gary.
I, I, I want to take it easy.
You have to ask with the constructor this one.
What was that?
I, yes, that's, I mean.
Oh.
And next Wednesday.
Most of us, we will see each other.
Next Wednesday.
We have an appointment, we're getting worse.
But getting worse with what I said, you know who is getting worse?
But, getting worse, for outside.
Is the name of the class race? Yeah.
We have.
A portfolio.
That combines 2 stocks.
And we call them.
So, hey, we have returned off by percent.
And.
Deviation of.
This percent, yes.
Anne.
Don't read it with a return of 10%.
And...
Under the radiation.
Or we.
Equals to 9%, yes.
And.
Covariance between A&B.
Covariance equals two.
Or better than this.
Correlation coefficient between A&B equals to 25.
Perfect, yes.
I'm going to combine.
I'm going to construct a portfolio that combines.
Wait A.
Fifty percent.
Fifty percent, yeah.
with you. What is the return of the portfolio?
Yes.
presenter, presenter, we from the portfolio.
We calculate it.
We don't on the portfolio is.
Fifty and 50 is weight A, return A plus weight B times return B. Make sense?
It weighs up and have.
Half plus half.
2.5, that's 5%, 2.5%.
No.
Variance.
On the portfolio.
Variants on the portfolio.
It's going to be...
Oh.5.
Square, right square times.
Oh.06 work, yeah.
Wait, they were thanks.
By the ends, one at 8, are you following me?
That's 0.54 times.
Oh boy, ohh 9.
Right, yeah.
That's 2 times way day.
Weight B covariance between A&B, yes.
And for variance between A&B would be calculated by saying correlation coefficient between A&B times deviation A deviation B Make sense?
Yeah.
You should know how to get that number.
This is no, how to get that number? I'm not gonna get that number now. I'm gonna get that number now, 'cause it just getting a number, but I want to play with that number, not with that number, with that one in particular. I want to play with relation, variance, and all this. Make sense?
Yep.
It is.
We start with asset A, but...
No, a six and nine.
Thanks.
Person.
Nine percent, yes.
And then 5, and then.
By person.
And...
Yeah, yeah.
Hey.
I miss you as it.
Make sense?
I have complained.
On reported that has been employed by a person, some work there, yeah.
And what is the standard reason of that?
In case it would be alive, standardization for this return because of diversification will be somewhere. Make sense?
Have you understood this?
When?
When I will be in Dubai.
When I will be in the line?
A correlation will be perfect.
I will move.
There, not necessarily there, yes, but...
Correlation, this one.
I will be there. Yeah.
But, because this person.
Is within that one open?
Do you understand that?
Can you explain why?
Yeah.
But what now? We understand that there will be there, no?
Yeah.
Return on the portfolio is when A.
Return A.
Plus, way B.
Return B. Make sense?
We turn on the portfolio.
No.
Variables on the portfolio is weight A times deviation A.
Make sense? Correct? Yeah, I think I can get it. No, that worked.
Wave B.
Plus.
Two times.
Way day.
Wave B, deviation B.
Correlation coefficient between A&B.
If correlation coefficient.
Would be or would be one.
A is where this were two times AB.
Are you following me?
The correlation coefficient would be one.
Right. I will be there.
The correlation coefficient is lower than one.
This will become smaller.
As correlation coefficient is lower than one, yes.
So, which one is the highest?
Value, possible.
For correlation coefficient equals to one, and if correlation coefficient would be equal to 1, I could say. Finance on the portfolio is...
Weight A, deviation A, plus weight B, deviation B, right to the square, then.
Correlation.
The correlation coefficient would be of 1.
I can say this is equal to that.
Make sense?
And if I say this is equal to 1 if both assets are perfectly correlated,
You both assets are perfectly correlated.
I can take out this.
And if you see, you combine this equation.
We got the question, you got the question of a line.
So, if correlation coefficient is 1.
Variance of the portfolio is the highest.
Variants possible.
What means the highest variance possible? I cannot diversify.
relation is perfect, I cannot diversify. Yes?
Eve.
Angelina.
And Olivia, or better, Angelina and Will.
would be same.
The class would be more boring.
Thank you, then more.
All of you do the same.
The less opportunities, the less I can diversify.
In both assets, in hate, same, I cannot diversify.
I cannot take any advantage by combining both of them.
You are the same, you make same space and the more the best you are.
The more it bears what?
Okay.
or reverse. Folio. I am not only
For the America there.
Yeah.
OK, there are more things.
Do you understand that?
The correlation is perfect.
This is hello.
Do you understand also that the correlation is negative?
Perfect negative correlation.
I can construct that.
Yeah.
For relation is, in a department, they can construct these people for all of them.
And now.
I wanna play movies.
If we did, that didn't take for that.
I have the investment of what, yes?
Please, I want you all of you to understand this. I have the.
I have.
One portfolio.
I have the reset.
What can I do?
I can't combine the risk, yes it.
In this case, with the highest ratio portfolio, any portfolio, you like, yes?
And here we have infinity number of possible for.
At the end, this is the equation of a lie.
But what I want you to say is that have one portfolio.
For one, I have one store.
I have a second, yes.
This is the investment opportunities. Here I go, the minimum variance portfolio.
Um, I have already, yes it.
No matter.
Oh, Max, I like this for this one. I would always prefer one portfolio that will combine.
And they?
More on the highest ratio for work. Make sense?
Try to fully understand.
Be Savior.
Try to fully understand how to come. First, let me go step by step. Yes? And I'm going to say it with you to try. Yes?
As what we have seen today, a salary of what we have seen during the whole course, most important things of what we have seen here today.
Bones.
Knowing how to calculate the price.
Of that, and knowing how to calculate the price of a volume.
Then, knowing how to work with HP apps. Also, you will have an example, meter one, example meter two. You will see that sample final one, sample final two. You will see that they are simple, not too much.
But please go to them. We'll have a PR. If you can order it, just review it and understand it. Yes, but focus fixing code, how to calculate the press model, how to calculate it, also working with HPR and I buy the phone.
Sell it the deal and all this. Make sense?
Next step from, from, calculating the.
Equity return, calculating the expected return, calculating the capital formula, the SML.
And then applying this idea to calculate the price of it.
Example, the second example that we have, yes?
And from they also blessing portfolio here.
But I want you to understand from portfolio field.
Three different letters.
Very blue.
Knowing how to calculate.
The return on my portfolio and the balance number.
Perfect. Yes.
Second letter, try combine two tops within a portfolio.
Knowing what will happen, correlation is perfect or if correlation is perfect, negative, if the structure are perfect, negative, correlation, yes?
You have the slides, I think, are the slides of portfolio theory.
Review, that's like, that also probably said.
Hey.
Review.
Also, in example, you have a lot of information, but first idea: 3 letters, yes, first level knowing how to calculate a portfolio.
Second level is knowing what happened in both the stocks in the portfolio are perfect correlated or perfect negative correlated. Yeah.
And last level is combining A portfolio with the risk-free asset.
General.
And then understanding and knowing that the highest start ratio for volume is the most desirable.
Yeah.
Any questions?
From today.
Please, for this Wednesday, for coming.
Then.
See you in Wednesday, and most of you, except a man.
Vasir.
See you this Friday at 4 in this room.
Natalia was closing to me.
because this Friday was really late or something like this.
They were.
Beating that.
The problem.
This Friday, we will see. So, here for Amanda and Anastasia.
And I think that you guys, one second, but you will came a little bit early, then I will came a little bit late.
Because you can, you should start before normal, you have received an e-mail and I will get here and I will.
Excess.
****.
Enjoy!
Yes, what are you doing?
Saturday, Sunday.
Thanks.
So, in these days, ohh.
I don't really know all these maskings are installed or not, but you should go to Plaza Mayor.
The Christmas market is open in Pahalo.
Yeah.
In this case, no, no, no, no, but let me open it and.
Give me no.
Mm.
There you go.
You didn't go away.
Professor. Yes. When does who actually take office? When does take off of Alex? Who? Me. Alberto. When does he take office? No. Yeah, Alberto. We had one fellow.
In January, in January, and...
Look.
This is in Plaza Mayor.
In Plaza Mayor.
Whatever it should be.
Let me ask more AI.
Yeah, he's better.
It's open. It's open. Plaza Mayor. Do you know what is Plaza Mayor? Do you know what is a bell?
Let me show you, Belen, because you can.
No, the Lennis.
It's A Christmas representation.
And there are incredible, let me just search Belen.
A lot of people, there is a tradition in all Marlenian houses, people put avelin. Yes, kids make the figures or you can buy them. And in La Plaza Mayor, you can find a lot of stands where you can buy the figures. I'm not telling you to buy anything.
I'm just telling you to go and see. It's open and it's lovely. A lot of figures, handmade.
It's one interesting part of our culture, of our culture. Yes, this is called Valet. For example, look this one.
Hey, he's no, what I'm going to say is a disaster. Yes, it's like EPA 6 badly in general 7.
I'm looking, what is Berlin? Whatever, somewhere there. Yeah. Welcome. See you. See you.
