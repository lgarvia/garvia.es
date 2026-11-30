---
titulo: "Financial Markets – Session 18: Final Review, Financial Risk & Banking Regulation"
fecha: 2026-11-30
curso: "Mercados Financieros Internacionales (Fall 2026)"
sesion: 18
asignatura: Mercados Financieros Internacionales
institucion: ICADE
tipo: sesion
estado: impartida
---

# Financial Markets – Session 18: Final Review, Financial Risk & Banking Regulation

## 1. Session Overview

Session 18 was the final major review before the final exam.

The class did not introduce a completely new block. Instead, it reorganized the most important concepts of the semester and connected them through four central ideas:

1. **Finance manages an unpredictable future.**
2. **Financial assets are valued through future cash flows and risk.**
3. **Financial institutions exist to allocate capital and manage risk.**
4. **Good decisions require good information.**

The session particularly reinforced:

- Time Value of Money;
- bond pricing;
- duration;
- price risk and reinvestment risk;
- convexity as an extension of duration;
- financial risk categories;
- Basel I, II and III;
- forward guidance;
- final-exam preparation.

The final exam remains scheduled for:

$$
\boxed{2\ December\ 2026}
$$

with the general exam beginning at:

$$
\boxed{9{:}30}
$$

and extra-time students beginning earlier. .md

---

# PART I — THE FINAL COURSE MAP

## 2. The Central Definition of Finance

The session returned once again to the most repeated idea of the course:

$$
\boxed{
Finance = Managing\ an\ Unpredictable\ Future
}
$$

Finance is not a crystal ball.

We cannot know with certainty:

- future interest rates;
- future inflation;
- future stock prices;
- future economic crises;
- future geopolitical shocks.

But uncertainty does not make decision-making impossible.

It creates the need for finance.

$$
Uncertainty
\rightarrow
Risk
\rightarrow
Financial\ Decisions
$$

---

## 3. The Financial System as a Bridge

The financial system connects:

$$
Savers
$$

with:

$$
Borrowers
$$

or, more generally:

$$
Economic\ Agents\ with\ Excess\ Resources
$$

with:

$$
Economic\ Agents\ with\ Financing\ Needs
$$

This connection is made through:

- institutions;
- markets;
- financial instruments.

The purpose of the financial system is therefore not merely to move money.

It allocates:

$$
Capital
+
Risk
+
Information
$$

across the economy.

---

# PART II — TIME VALUE OF MONEY

## 4. Present Value

The fundamental mathematical principle remains:

$$
\boxed{
PV=\frac{FV}{(1+r)^t}
}
$$

For several cash flows:

$$
\boxed{
PV=
\sum_{t=1}^{n}
\frac{CF_t}{(1+r)^t}
}
$$

This formula appears throughout finance.

It is the basis for:

- bond valuation;
- annuities;
- perpetuities;
- equity valuation;
- many derivative-pricing relationships.

---

## 5. The General Valuation Principle

The theoretical value of a financial asset is based on the present value of its expected future cash flows.

Therefore:

$$
\boxed{
Value
=
PV(Expected\ Future\ Cash\ Flows)
}
$$

For bonds:

$$
Cash\ Flows
=
Coupons + Principal
$$

For stocks:

$$
Cash\ Flows
\approx
Expected\ Future\ Distributions
$$

The mathematics is similar.

The uncertainty surrounding those cash flows is different.

---

# PART III — PERPETUITIES & ANNUITIES

## 6. Perpetuity

For a constant cash flow $C$ continuing forever:

$$
\boxed{
PV=\frac{C}{r}
}
$$

This formula can also help derive the annuity formula.

---

## 7. Annuity

For a constant payment $C$ for $T$ periods:

$$
\boxed{
PV=
\frac{C}{r}
\left[
1-\frac{1}{(1+r)^T}
\right]
}
$$

One intuitive derivation is:

$$
Annuity
=
Perpetuity
-
Deferred\ Perpetuity
$$

This again reinforces the course philosophy:

> Understand where formulas come from instead of simply memorizing them.

---

# PART IV — FIXED INCOME

## 8. Interest Rates and Bond Prices

The fundamental relationship is:

$$
\boxed{
Rates\uparrow
\Rightarrow
Bond\ Prices\downarrow
}
$$

and:

$$
\boxed{
Rates\downarrow
\Rightarrow
Bond\ Prices\uparrow
}
$$

This is one of the most important relationships in the entire course.

---

## 9. Bond Price

The price of a coupon bond is:

$$
\boxed{
P=
\sum_{t=1}^{n-1}
\frac{C}{(1+y)^t}
+
\frac{C+FV}{(1+y)^n}
}
$$

The bond price is simply the present value of all contractual payments.

---

# PART V — DURATION

## 10. What Does Duration Measure?

The class again reinforced that duration should not simply be described as "time".

Its financial meaning is:

$$
\boxed{
Duration
=
Interest\ Rate\ Sensitivity
}
$$

Higher duration means that the bond price reacts more strongly to interest-rate changes.

---

## 11. Macaulay Duration

Macaulay duration is:

$$
\boxed{
D_M=
\frac{
\sum_{t=1}^{n}
t\cdot PV(CF_t)
}{P}
}
$$

The method is:

1. calculate the present value of each cash flow;
2. divide each present value by the bond price;
3. obtain the weight of each payment;
4. multiply the weight by the payment time;
5. add the results.

---

## 12. Why Coupon-Bond Duration Is Below Maturity

For a zero-coupon bond, the only cash flow occurs at maturity.

Therefore:

$$
\boxed{
D_M=Maturity
}
$$

For a coupon bond, some cash flows arrive earlier.

Therefore:

$$
\boxed{
D_M\lt Maturity
}
$$

because the weighted average timing of the cash flows is pulled toward earlier dates.

This was one of the deeper review questions highlighted during the session.

---

## 13. Modified Duration

Modified duration is:

$$
\boxed{
D_{mod}
=
\frac{D_M}{1+y}
}
$$

for annual compounding.

It provides an approximation of price sensitivity:

$$
\boxed{
\frac{\Delta P}{P}
\approx
-D_{mod}\Delta y
}
$$

---

# PART VI — TWO OPPOSING INTEREST-RATE RISKS

## 14. Price Risk

Suppose an investor already owns a bond.

If market rates rise:

$$
Rates\uparrow
\Rightarrow
Bond\ Price\downarrow
$$

This is:

$$
\boxed{Price\ Risk}
$$

It matters particularly if the investor may need to sell before maturity.

---

## 15. Reinvestment Risk

A coupon-paying bond also produces cash before maturity.

Those coupons must be reinvested.

If interest rates fall:

$$
Rates\downarrow
$$

future coupons may have to be reinvested at lower rates.

This is:

$$
\boxed{Reinvestment\ Risk}
$$

---

## 16. Opposite Effects

The two effects move in opposite directions.

### Rates rise

Negative for current bond prices.

But favorable for reinvesting coupons.

### Rates fall

Positive for current bond prices.

But unfavorable for reinvesting coupons.

Therefore:

$$
Price\ Risk
\leftrightarrow
Reinvestment\ Risk
$$

This is an important fixed-income trade-off.

---

# PART VII — CONVEXITY

## 17. Duration Is an Approximation

The session briefly mentioned a concept beyond the strict exam requirements:

$$
\boxed{Convexity}
$$

Duration provides a linear approximation of the relationship between:

$$
Bond\ Price
$$

and:

$$
Yield
$$

But the actual relationship is curved.

---

## 18. Why Convexity Matters

Because the bond price-yield relationship is convex:

- duration alone slightly underestimates gains when yields fall;
- duration alone can misestimate losses when yields rise.

Convexity improves the approximation.

The class explicitly indicated that students do **not** need to develop convexity in depth for the exam.

The important message is simply:

$$
Duration
=
First\ Approximation
$$

$$
Convexity
=
Refinement
$$

---

# PART VIII — FINANCIAL RISKS

## 19. Credit Risk

Credit risk is the possibility that a borrower does not meet contractual obligations.

$$
Borrower\ Fails\ to\ Pay
\rightarrow
Lender\ Loss
$$

This is one of the fundamental risks in banking.

---

## 20. Interest-Rate Risk

Interest-rate risk arises because changing rates alter:

- bond prices;
- funding costs;
- asset values;
- future reinvestment opportunities.

Duration is one of the fundamental tools for measuring this exposure.

---

## 21. Liquidity Risk

Liquidity risk is the possibility that an asset cannot be sold quickly:

- at a reasonable price;
- without a large market impact.

For a financial institution, liquidity risk can also mean being unable to meet short-term cash obligations.

---

## 22. Market Risk

Market risk comes from adverse changes in market variables such as:

- interest rates;
- equity prices;
- currencies;
- commodity prices.

Interest-rate risk can therefore be considered one specific form of market risk.

---

## 23. Operational Risk

Operational risk arises from:

- failed processes;
- people;
- systems;
- external events.

Examples may include:

- fraud;
- technological failures;
- processing mistakes;
- internal-control failures.

---

## 24. Systemic Risk

Systemic risk is different.

It refers to the possibility that problems spread through the financial system.

$$
Problem\ in\ One\ Institution
\rightarrow
Contagion
\rightarrow
Financial\ System
$$

This is why banking regulation cannot focus only on individual institutions.

---

# PART IX — BASEL REGULATION

## 25. Why Basel Exists

Banks operate with leverage and perform maturity transformation.

They therefore need sufficient capital and risk controls.

The Basel framework develops international standards designed to improve bank resilience.

The key question is:

> How much capital should a bank hold given the risks it is taking?

---

## 26. Basel I

Basel I was introduced in:

$$
\boxed{1988}
$$

Its main emphasis was:

$$
\boxed{Credit\ Risk}
$$

The framework established minimum capital requirements based on risk-weighted assets.

The central idea was simple:

$$
More\ Risk
\Rightarrow
More\ Required\ Capital
$$

---

## 27. Basel II

Basel II was developed in the early 2000s, with the major framework published in:

$$
\boxed{2004}
$$

It expanded the approach significantly.

Among other things, Basel II incorporated greater risk sensitivity and explicitly included:

$$
\boxed{Operational\ Risk}
$$

alongside credit and market-risk considerations.

It also gave a larger role to:

- supervisory review;
- internal risk assessment;
- market discipline.

---

## 28. Basel III

Basel III emerged after the Global Financial Crisis.

Its objective was to strengthen the banking system after the weaknesses revealed in 2007–2008.

It increased emphasis on:

- higher-quality capital;
- leverage constraints;
- liquidity;
- systemic resilience.

Therefore, the progression can be simplified as:

$$
Basel\ I
\rightarrow
Credit\ Risk
$$

$$
Basel\ II
\rightarrow
More\ Risk\ Sensitivity
+
Operational\ Risk
$$

$$
Basel\ III
\rightarrow
Capital
+
Liquidity
+
Leverage
+
Systemic\ Resilience
$$

---

# PART X — MONETARY POLICY

## 29. Central Banks and Expectations

The course has repeatedly emphasized that central banks influence markets not only through actual changes in interest rates.

They also affect expectations.

This is where:

$$
\boxed{Forward\ Guidance}
$$

becomes important.

---

## 30. What Is Forward Guidance?

Forward guidance is communication by a central bank about the likely future direction of monetary policy.

For example, a central bank may communicate that:

- rates are likely to remain high;
- future cuts may be possible;
- inflation risks remain elevated.

This communication can influence today's financial prices.

---

## 31. Why Communication Matters

Markets price the future.

Therefore:

$$
Expected\ Future\ Rates
$$

affect:

$$
Bond\ Prices
$$

$$
Yield\ Curves
$$

$$
Currencies
$$

$$
Equities
$$

today.

Central-bank communication is therefore itself a monetary-policy instrument.

---

# PART XI — INFORMATION

## 32. Information Is the Raw Material of Finance

The class returned to an idea that connects the entire course:

> Finance manages an unpredictable future through information.

If the future were perfectly known, much of financial analysis would become unnecessary.

Instead:

$$
Uncertainty
+
Information
\rightarrow
Decision
$$

---

## 33. Better Information Improves Decisions

The better the relevant information available:

$$
Better\ Information
\rightarrow
Better\ Analysis
$$

but only if the information is:

- relevant;
- current;
- reliable;
- interpreted correctly.

More information does not automatically mean better decisions.

The investor must separate:

$$
Signal
$$

from:

$$
Noise
$$

---

# PART XII — HOW TO STUDY FOR THE FINAL

## 34. Do Not Study Isolated Chapters

The class used flashcards, difficult questions and course maps to reinforce the links between topics.

The correct preparation is not:

$$
Session\ 1
\rightarrow
Session\ 2
\rightarrow
Session\ 3
$$

as seventeen independent pieces.

Instead build one system:

$$
Financial\ System
$$

$$
\downarrow
$$

$$
Money
+
Institutions
+
Markets
$$

$$
\downarrow
$$

$$
Bonds
+
Stocks
+
Derivatives
$$

$$
\downarrow
$$

$$
Risk
+
Return
+
Liquidity
$$

---

## 35. Ask Difficult Questions

The professor deliberately requested difficult review questions.

Why?

Because a difficult question reveals whether you understand the mechanism.

For example:

> Why is the Macaulay duration of a coupon bond lower than its maturity?

A student who can answer this understands duration.

A student who only remembers a formula may not.

---

## 36. Explain, Do Not Merely Recite

For every major concept, students should be able to answer:

### What is it?

### How does it work?

### Why does it matter?

### What does it connect with?

For example:

### Duration

What?

Interest-rate sensitivity.

How?

Weighted present-value timing of cash flows.

Why?

It estimates bond-price reaction to yield changes.

Connection?

Banking risk, fixed income and monetary policy.

---

# PART XIII — CORE FINAL-EXAM CONCEPTS

## 37. Financial System

Understand:

- savers vs borrowers;
- institutions;
- markets;
- supervisors;
- financial instruments.

---

## 38. Monetary Policy

Understand:

- central banks;
- interest rates;
- inflation;
- monetary base;
- forward guidance;
- transmission mechanisms.

---

## 39. Fixed Income

Understand:

- present value;
- bond pricing;
- yield;
- inverse price-yield relationship;
- duration;
- price risk;
- reinvestment risk.

---

## 40. Banking

Understand:

- deposits;
- credit;
- confidence;
- liquidity;
- maturity transformation;
- credit risk;
- interest-rate risk;
- systemic risk;
- Basel regulation.

---

## 41. Equity

Understand:

- primary vs secondary markets;
- IPOs;
- price vs value;
- expected future cash flows;
- dividends;
- uncertainty.

---

## 42. Derivatives

Understand:

- underlying assets;
- futures;
- forwards;
- options;
- calls;
- puts;
- long vs short;
- hedging vs speculation;
- no-arbitrage relationships.

---

# 43. Final Formula Map

## Time Value of Money

$$
PV=\frac{FV}{(1+r)^t}
$$

$$
FV=PV(1+r)^t
$$

---

## Perpetuity

$$
PV=\frac{C}{r}
$$

---

## Annuity

$$
PV=
\frac{C}{r}
\left[
1-\frac{1}{(1+r)^T}
\right]
$$

---

## Bond Price

$$
P=
\sum_{t=1}^{n}
\frac{CF_t}{(1+y)^t}
$$

---

## Macaulay Duration

$$
D_M=
\frac{
\sum t\cdot PV(CF_t)
}{P}
$$

---

## Modified Duration

$$
D_{mod}
=
\frac{D_M}{1+y}
$$

---

## Approximate Bond Price Change

$$
\frac{\Delta P}{P}
\approx
-D_{mod}\Delta y
$$

---

# 44. Five Ideas to Leave the Course With

### 1. Finance does not predict the future

$$
\boxed{
Finance = Managing\ an\ Unpredictable\ Future
}
$$

### 2. Value comes from future cash flows

$$
\boxed{
Value=PV(Expected\ Future\ Cash\ Flows)
}
$$

### 3. Risk and return cannot be separated

Higher expected return generally requires accepting greater risk.

### 4. Interest rates connect almost every part of finance

They influence:

- bonds;
- banks;
- governments;
- equities;
- currencies;
- valuation.

### 5. Information matters because the future is uncertain

$$
Uncertainty
+
Information
+
Judgment
=
Financial\ Decision
$$

---

# 45. Final Course Map

$$
\boxed{FINANCE}
$$

$$
\downarrow
$$

$$
Managing\ an\ Unpredictable\ Future
$$

$$
\downarrow
$$

$$
Financial\ System
$$

$$
\downarrow
$$

$$
Institutions
+
Markets
+
Financial\ Instruments
$$

$$
\downarrow
$$

$$
Money
\quad
Loans
\quad
Bonds
\quad
Stocks
\quad
Derivatives
$$

$$
\downarrow
$$

$$
Risk
+
Return
+
Liquidity
$$

$$
\downarrow
$$

$$
Information
+
Expectations
+
Valuation
$$

$$
\downarrow
$$

$$
Decision
$$

---

# Final Takeaway

Session 18 closes the conceptual architecture of the course.

We began the semester with a very simple idea:

$$
\boxed{
Finance\ manages\ an\ unpredictable\ future
}
$$

Everything studied since then is an extension of that sentence.

Time Value of Money tells us how to move value through time.

Fixed income tells us how interest rates change that value.

Duration tells us how sensitive that value is.

Banks transform money through time and therefore assume risk.

Basel attempts to make those institutions more resilient.

Equity markets price uncertain future business cash flows.

Derivatives transfer exposure to uncertain future outcomes.

And information helps us decide what to do when we cannot know exactly what comes next.

The objective of the final is therefore not to prove that you can memorize eighteen sessions.

It is to show that you understand the map.

Once you understand the map, the individual concepts have a place.

And once every concept has a place, finance becomes much simpler.

---

# Transcription
30 de noviembre de 2026, 8:02 a.m.
1 h 15 min 17 s
Yeah.
And.
177.
Play.
No.
What is this?
Hey.
I think that.
I have a group.
After with you all transcript.
Bona.
I'm gonna put up on Christmas.
Thank you.
Hey.
Bye.
I'm gonna put all transcripts in a file and I'm gonna share it.
Where are you? Here you are.
All these ones.
Here. Now you have all transcripts all together. Yep. Also, if you press into the description of into the description of the group, you are going to find 2 links. I'm going to share also these links here.
All of you are in the WhatsApp group.
Here, if you press this one, here you've got all information, here you've got all transcripts again, all the slides.
Wednesday, December the 2nd, the final, yes?
I will start with people that need extra time at 9. Yep.
In this same room, half past nine, I will start with everyone.
Half past nine, and the exam will finish at 11, so one hour and a half.
Of exam, yep.
Any questions?
Any complaints?
Okay, then.
Here you have another link, access to the notebook LM. Also here.
You have the same link.
Let me see.
Fifteen, so two are missing.
Two are missing.
So, what?
No.
You have all, yep.
Let me.
Look for the flash cards, where are flash cards?
Glass cars.
I want all for last cards in English without anything regarding technology, just in order to study the final exam, everything regarding finance. Please.
Generate, ohh, here I've got language, so number.
Language.
Chinese, no.
Where is English somewhere?
Here, English. Yep.
Generate.
Class cards also a mental map, same thing.
English.
I don't want to see anything regarding technology. I just want to see things regarding finance in order to study the final. I want everything structured as the final is going to happen.
And examine final.
An easy, I want everything structured in order to have an easy study. Yep.
Mental map. Okay, I'm going to start with flashcards. Yes.
Here.
What is the primary? Are you familiar? Do you know Pomodoro method?
Pomodoro.
Anyone have heard about Pomoloro?
No one.
Let me, I don't know if it is Pomodoro in English.
Method technique.
Ninety-eight.
The.
Can you repeat?
Show me, OK.
Jump over if you don't know it.
And from how bad you, you know, but it's something it will be and you are improving you today.
Yes, just memory.
As time, in order to put something inside your memory, you need this time, you need to put your time, and then you will be in order to, and I don't know why is it called Pomodoro, I think is the name of someone, and I don't really care.
But here, where I was, I was here. What is the primary relationship between market interest rates and bond prices?
All of us, so now.
It's correct. Yes, happy. What is the present value formula? Simple also. Okay. How is the theoretical market price of any financial asset such a bond or calculated by calculating present value of future cash flows? Simple. Oh.
By calculating, yes, present value of future cash flows. What financial risk property does bond duration measure?
Interest rate risk, and if I would be talking about a bank, if I would be talking about a bank.
Market risk. Yes, interest rate risk has to do with market risk.
Duration measures, the sensitivity, a higher duration, yes. What financial? This is great and now.
English.
And.
Yes, in order to study the final exam, I want answer in English and I don't want anything regarding technology. I want the questions to be really, really hard. Because I am studying things and I want to have a deep understanding. Questions hard that help me understanding things in a deep way.
Generally, yes.
Now, also, I'm gonna leave this one. Oh, also, I'm gonna...
Take this out for a second, and I'm gonna create...
Spanish.
English.
Without technology, I want a video, an audio that will summarize completely the whole course.
No.
And also, I'm gonna create a video.
Blood.
English.
Okay, now these are the tricky questions.
Okay.
I like it.
Anyone?
What is the formula of opportunity?
The opera.
And how can the formula for an ordinary and with this value be the?
And do it.
The difference between two perfect.
But I think starting from now.
Again, and a second perfectly with time starting in b + 1.
We calculate difference.
So, how can we verify verify the formula? I say C / R minus.
Another perpetuity minus, another perpetuity that will be starting with that one compressing value minus.
T over R times less time. T over R over 1 plus T.
One important.
Here.
Yeah, an immediate slope.
One important.
When market interest raise price, both the focusing components of coming to the trade risk in bank.
About holder.
Ohh, OK.
It is very Greece, divided into two parts.
One bar.
To hold a ball in the refrain.
Ohh no, it is called price risk, yes, and on the other hand, if you think of the drinks, right?
You have gas or you are gonna have coupons?
Right, right, right is all we talk.
Probably in that country, yes, so there are two opposite courses.
One hand, we have the great pulling the guy down.
Telling Molly to come in order to invest, yes.
Type, please.
Right.
Base.
Being alive is one of the best things.
Last week?
Google Gemini.
Deliver new models.
Anyone is aware about that?
Last night I was using 3.8, every night 3.8.
That week, they released new models. What I'm doing now, that makes me full of joy.
What I making up?
The first time I'm using a new moment.
No, yes.
I mean, you have been transcripting, is there her day of class? I said we would do the Google Notebook, yes.
Every day of class, I'm there with you, Google, Google, Lasco.
That was the first course. I record all classes. I present with them.
That was, so I think one year and a half, more or less.
Recording classes, transcription classes, and using Google Notebook.
Oh, this is with this course the second time I'm doing this exercise.
And I think...
No, is the same.
And that's not what I mean.
No, I do.
And I am loving that, because this was you.
Are the kind of questions?
I would lie, but you.
It was, you talk perfectly, I just.
And I'm free.
Is it on?
When can you read that?
One year ago, you see Google, Google, it was there.
And it was Google, Google it was there.
And I was...
I, I gained value, yes, say we are not looking at me either.
I, I put a, I put a value, yes.
And I feel as if I can leave, then you do another bed. And yeah, and yes, I'm sorry. I have, sir, once you got this, you can have access to all these questions. Yes?
Are these questions?
From my point of view.
I can not.
Look for better questions.
If we look for questions, it should take a lot of time, remember to look for all these questions.
But this one is fantastic, and this one, whatever, let me move.
Why is the Macaulay duration of a coupon paying bond strictly less than its maturity?
Whereas, for a zero pom bomb, a cool duration equals maturity.
I am getting you fine.
I have one.
So, what is the weighted average of coupon time?
I have yes from Google.
I have more coupons.
The weighted average become lower.
Why does linear modified duration underestimate bond price gains when market yields fall and overestimate price declines when yields rise?
I have explained this in class, but you don't need to know this.
This has to do with convexity and is the second derivative. Yes, the second derivative. Convexity is there. The price is convex, yeah, but whatever. I don't want to.
We could be with this for...
Have you seen this?
Me neither. I was gonna, I have prepared a podcast, yes? And then there is written, interactive mode.
I'm happy.
Presents in Christmas, or open present in Christmas, do you feel?
I was going out.
I am.
Good.
I know you are, Alexander. I was just going to put you a podcast, your podcast, and then there is written interactive mode.
I don't know what is it. Hey, Apple, your your beers, your holding on.
OK, goodbye.
Buddies. Buddies for men and women. I have told your buddies.
It looks the same, but last week we have new models from Gemini, that week we have more and new models, yes, and normally Google when Google says things.
They say it without saying anything to anyone.
And you can find ball.
You can find goal when you, when doing this kind of exercises, you can find goal. Also, another, yes, one piece of advice.
Why did you see someone?
OK, next to me, ma'am.
Then.
Well, it happens the same with number with teachers, yes, but first time.
You can smell and be knocking.
After years.
Practice, you don't need to get closer in order to see whole wood juice.
You understand what I mean?
Well, and because AI.
Yeah, I will do the rest.
AI will do the rest.
What is your duty?
Pretty coffee.
Making this easier, working.
War people.
It with you, yes?
And how can you work intuition?
Be relaxed, then go up, eat it up, and then again, be relaxed. And then, once you see one new bottom,
Before pressing it.
Yes, taking your time, man, like it will be cool.
Yes.
No.
It were a good one.
Take your time, Mary, yeah.
There, there is a new bottle.
I am creating expectations. Let's see what happens.
So imagine you are buying a house. You shake hands on a price with a seller, but by the time you actually reach the closing table, like a few weeks later, the price is completely different.
Right, which sounds crazy. Exactly. And not because the house changed either. The foundation is the same, the roof is the same. The price changed purely because your neighbor suddenly changed their mind about what the neighborhood might look like 10 years from now. It sounds entirely irrational when you bring it like that. It really does. But welcome to today's deep dive.
We are taking on a massive mission today. We have a stack of sources here that basically represent a complete semester-long master class on international financial markets. Yeah, it's a lot of material to get through. It is. And our goal is to construct the ultimate summary of the entire course. We want to extract the absolute core foundations.
the ultimate blueprint of how global money, risk, and time interact. And we are going to do it by stripping away literally all the noise. Which is so important right now. Yeah, so no talking about technology. We are not doing any tangents about fintech apps, no digital trading platforms, nothing like that. We want an audio summary that completely breaks down the rules.
raw, structural architecture of the financial system, just the pure mechanics. I love that approach. Okay, let's unpack this. I want to start with the single most important concept from the material. The central pillar holding up this whole framework is this one definition. Finance is not about forecasting or predicting the future.
Oh, hey, welcome. What's up? Hi, hello. I was hearing all the things you were saying, and I am really interested in both information perspective and risk management perspective.
Hi, I was listening to all things you were saying and it was amazing. I'm interested into two perspective, informational analysis, what about information and also the risk management perspective. Could you help me?
Welcome to the show and thank you for tuning in with us today. We are thrilled you asked about information and risk management, because they are basically the twin engines of this whole system. Absolutely. When we talk about information and finance, we are not talking about chasing every piece of daily news or noise. Right. It is about distilling massive amounts of data.
Like central bank signals, interest rates, to map out reality.
And that directly feeds into risk management, which, as we will see, is the invisible infrastructure holding up every single financial contract. Okay, let us unpack this as we dive right back into our structural map of the financial world.
Starting with that exact definition we brought up, finance is not about forecasting or predicting the future. Oh, absolutely. People.
Yeah, go on. Yeah, I'm running out of time. Could you just tell me a list of risks, different risks the professor has talked about during the course?
But we totally hear you on wanting a quick rundown of the risks. Absolutely. Since you are pressed for time, let's lay them out right now. First up, you have credit risk, which is just the danger that someone won't pay you back.
Then there is interest rate risk, where rising rates hammer the value of fixed income assets. Don't forget liquidity risk, meaning you cannot convert assets to cash quickly without huge losses. And systemic risk, which threatens the stability of the entire financial network. Now let us tie these straight back into our map, starting with why people confuse
Finance with magic. They want winning lottery numbers when they watch financial news.
The most honest answer is almost always. Yeah. Yeah. Sorry for interrupt you again. Also, I'm interested in Basel. Basel one, two and three Basel from the from the banking perspective.
Welcome back, and I am so glad you brought up Basel. Basel regulations are absolute game changers for banking stability. Basel 1, 2, and 3 are global standards for bank capital adequacy. They dictate how much equity a bank must hold against risky assets. Basel 1 focused purely on credit risk and minimum capital requirements.
Vessel 2 brought in risk sensitivity and internal ratings.
Yes, sorry for interrupting. I want to know about Basel 1, 2, and 3. I want you to give me the dates, sorry, the dates, the year when it happened, and also I want you to talk about which risks its Basel agreement affect.
We love the dedication, so let us break down those exact volatile timelines and risks for you right now. Basel 1 was introduced way back in 1988, focusing primarily on basic credit risk. Then Basel 2 came along around 2004, expanding into operational risk and internal ratings.
And Basel 3 rolled out following the 2008 crisis, raising the bar specifically. Adding strict liquidity buffers and leverage ratios to protect the system.
It connects directly to our map of banking safety. Now let's return right back.
So imagine you are buying, which brings up something wild from the sources regarding how central banks operate today. Okay. On one hand, you have the classical.
That's what we have already seen.
Bing for BC Run.
I have been talking.
I've been talking with a computer.
And I would like to know where all this talking. This concept called forward guidance. Oh, yeah.
I would like to know.
I don't really, really like.
This thing.
I don't really like the interactive one.
You know what?
So, I have love.
Price.
I'm looking for the transcript. I like what he has told me, or she has told me, but I'm looking for the transcript. I want to have the record.
Probably the record will be somewhere. I don't know yet what it is. Yes. And if there is no transcript, if you don't record.
You don't grab whatever you are doing, that's not it. Make sense?
Whatever, personally, please.
Looks like.
It says DPT mode when you can talk with. What is the problem with that mode?
Probably, with that, no pizza, you cannot use the ball with seventy-one 7 with a full bathtub source any from.
That is being pies, that is what I'm saying.
Think about.
My personal view.
Goodnight.
Please.
It's AI.
Great.
I was looking for something like, oh, I normally use clothes.
We can all play as a complete football, yes?
No, he says your answer was perfect.
Think about that rule, a complete new box, yes? And what I'm doing with you is...
Very kindly, very together with you, then.
Just playing around.
And when I have the other discover.
Personally, I feel that it's great, but I need to find.
I need to find word transcript. Make sense?
This is new. Two weeks ago, this is the next one this. I think it has to do with new models that Google released last week.
Personally.
Oh, there is a video also. There is no interactive video, but...
All right, let's jump right in. Today we're doing a complete start to finish synthesis of the International Financial Markets course. No fluff, no day-to-day market distractions. And honestly, we're not even going to get bogged down in the latest trading hit. We are just stripping away the noise to reveal the fundamental map of how global finance actually works. Think of this explainer as your ultimate guide.
taking an entire semester of really intricate concepts and rolling them into one cohesive narrative.
We're going to build this layer by layer. We'll start with the unpredictable future, move through the financial system, the time value of money, interest rates and bonds, banks and trusts, and finally, managing risk. So section one, the unpredictable future. This is the core axiom of finance. Now, right out of the gate, we need to get one thing straight.
Finance is not a crystal ball. You're not forecasting the future. You are managing an unpredictable future. That's the crucial take away here. Actually, you know, the smartest answer a financial professional can often give is simply, I don't know. We don't know exactly what inflation is going to do next month or what geopolitical shock is around the corner.
And that's exactly why markets exist, to help us price and trade that very uncertainty. The financial system. Let's look at the infrastructure and players. At its absolute most basic level, the whole system is just a bridge. It connects savers, the folks with surplus capital, to the borrowers who actually need that financing.
This flow starts high up with major institutions like central banks, filters down into the actual markets, and is finally executed using specific financial instruments, you know, things like stocks, bonds, or loans. But here's where it gets interesting. When we talk about these markets, you absolutely have to grasp the difference between a centralized exchange
and an OTC transaction. OTC stands for over the counter. Think of it literally like walking into a pharmacy. You can grab some cough syrup right over the counter without needing a doctor to sign off on it. In finance, OTC means two parties making a decentralized trade directly with each other, completely outside of a highly regulated exchange. It is a massive, massive part of global finance that mostly just hums along behind the scenes.
Now, to understand the macro environment all this operates in, we've got to separate 2 giant levers of power, fiscal policy and monetary policy. Fiscal policy, that's the government. It's all about their choices on taxes, public spending, and managing the national deficit. Monetary policy, on the other hand,
is the central bank's territory. They're the ones pulling the levers on interest rates and the money supply. Totally distinct policies, right? But how they interact pretty much dictates the health of the entire financial system. All right, section 3, the time value of money. This is all about moving cash flows through time. This brings us to the core mathematical philosophy of
of course, because a dollar today is absolutely not the same as a dollar tomorrow. Four foundational axioms dictate every single valuation we do.
Number one, more money is always better than less, honestly. Number 2, getting money sooner is preferred insurance. So how does the system shield itself against all this chaos? Derivatives, things like futures and options. Now, these aren't magic wands for predicting the future. They are contractual tools to manage and transfer your exposure to it.
I believe it.
I am reading thing.
I have asked.
Please come.
I was going to say, don't think this is magic.
That's part of mine.
I exist in a light, man.
And...
And this is...
An important piece. Magic existence. What I have seen is magic and I feel us.
Spain.
We.
The best, hey, the year is the 5th of the night between the 5th and the 6th of January.
In Spain that Earth, we magically.
In Painted Earth, there are a lot of planning. Yes, you don't have to be.
And for me, I was doing bulls, bulls in the street and people running in front of them.
What is it?
We have two of them.
One has to do with...
Three many things.
Be present.
At home, yes, because of January.
We put water, because the water, we leave the windows open, we leave the window open.
In order to...
In order to let we comment.
Weather Ryan Gamet.
I don't know if they try or not, they are magic, they take the window.
Save this many summers, bring that one glass of water for each one.
With this glass of water, they eat, and they eat.
Baby, yes.
Will magic exist?
I know there since 30.
Maybe, yes, and sure, and my daughter, and...
Their brothers will believe.
In by comments.
But.
You ask them about, probably they don't know what you are talking about. You ask them about, they will know, yeah.
Very ignite.
And mine has nothing to do with what makes camels.
And you have nothing to do. Now you have to do that here at 8:00 in the morning, the day after. But it has to do with that. Yeah.
I'll be close.
Did they please having?
I am at the table, you are driving away.
I don't know what they are releasing.
When we say that here, have you have you heard about 12 breaks?
Well, great.
Well, great.
Do you know what he saw?
You know what it's all this term. I was at the beginning, there was a club, a big room, and there were people in there for one to close, then Alexion work on both. There were all all roads.
They, whatever you told.
31st of December, 31st of December, the whole country is looking at one group.
He's not has one better, I mean.
Pong Pong 12. I mean each one of the, what do you call it?
And things, and don'ts, and whatever, whatever the hell do.
With one way, right? There have been people, I'm not joking. There have been people that pass away because one way.
Not too much people, but probably one is here or two people is here because of whatever, that is.
That is tradition, magic.
And...
Pradision.
Magic, and please.
Help, please.
What I was gonna say is simple.
Let me just put this wiggler here.
But I was gonna say simple: one hand.
One hand like magic, yes.
Money has nothing to do with.
Really present.
I did have to do it, or I talked with you about this. How was, sorry, how was Anthony?
And it has to do with what you feel there. And you have to do with the, no matter how, I hope you appreciate this. And then, and it keeps a...
Not the 5th of January, therefore, and the kids of people of the father, the father, they do a special duty that day.
I'm thinking about it. I have asked nice. I have asked about Thanksgiving and I was talking about magic. I was thinking about the big part. So I'm going to give your family yesterday you are right back.
Probably the day after, you will discuss.
Everyone, as everyone, as everything, but a big heart.
That have magic, so on one hand there is magic.
I also.
There is experience from what I have told in order to make this video, but I have asked what was the problem I used.
The ground was I'm going to study and I want to get a simple, remember how exactly it was. But I asked about I am studying the course and I want a simple, direct tactical and specific. I want you to give the rest with this video. Yes?
And you call that a little, I also I ask, please don't talk anything regarding the know.
Okay, a word regarding technology and I want to do a complete salary. My hand is Nadi.
A lot of that is from me, and that is experiencing problem. Yes, probably you have never used this. Using this looks simple. Using this is simple, but the first time you use this kind of thing, the result will be worse than the second time. Yes, that is a learning card.
There is a learning cloud me using this.
The ring was.
Yeah, yeah.
You do things in Holocaust.
Her friend.
First time is harder, yeah, and now...
Yeah, did they call that, but what do you?
What video?
Personally, I will do this book.
And, and, and, and because the the problem with video is so video, video, and have they have you feel a change last two weeks regarding videos?
It has broken, no?
Yeah, it's because this video personally.
I don't use video, but...
One year, not one. He's going to take all videos. We're not. Let's do that. What?
From it.
We love home.
They have summarized it.
That means, but, as I am dealing with...
People.
He's working for me, and he's working better.
I am afraid.
Yeah.
Free morning on the 40th.
Is it working? And this is another important thing.
Why is this food so good with my phone? Why do I fail from this? Why? Because the information...
The best information I can.
And giving all my friends, yes?
The better information.
The better.
A.
Is that?
Do I?
Are you?
There is.
Black.
I am.
I believe, no, I understand, but you understand the word, we understand.
The.
I we go.
With all the AI we are using.
Have been great.
Release.
You listen, you bro.
Your execute meanwhile, but then.
No.
We should say.
Got it. If we're gonna put the new something away.
But the war would be.
Good.
One of the four of you.
You know, right?
Does it make sense?
The signature.
Yeah.
Are you at least discover?
I agree.
Okay, any questions?
Normally I don't use well notebook at all. Normally I don't use if I were studying.
I, I, I will tell you one of the.
Hey.
Let me, yeah, so you.
One, one use, one use, one really powerful use of Google, I use.
Ohh, I use Google Note. I have a Google Notebook LM from of all my courses, yes, and I use that.
Not too much, but one use, one thing. Let me, here it is, for example, yes.
Trump, no, Trump, Putin, Putin, and see Putin and see together this.
And they really got a good meditation.
One thing I did is, wait, Google, Google, yes, in case just for the for the meeting, and I asked that I asked Google, Google to find all.
I'm thinking about some, for example, I mean.
I'm gonna look for a new one. A new one?
New.
A new one, yep.
New sources.
I want to have all Magnificat Seven reports from SEC. Could you look for all reports from all Magnificat Seven?
Liz, I want to be sure I have last fountains. Can you give me a table, a seat that show me the report, the name of the company and the date of the report?
You see what I have your phone?
You see what I have that phone?
I told them I knew.
Who will know you?
Notebook? Yes, a new notebook. I have asked for old reports.
Alphabet Nvidia.
Here, this one is 2025. This is an old one. Yes, I have.
For us.
Personally, how would I do this in case I would be in a hurry? Probably I would take this way. But the best thing you can do this.
It's true, and I'm grabbing your or something working here is.
Betty, you, oh, this is the...
Yeah.
Microsoft.
Nvidia.
Corgi ETF now Tesla yes alphabet apple.
Amazon.
I want also the quarterly reports. I am interested, especially in last month, month of November report, the report that has been present during this last month.
Make sense? This is a good way in order to get...
Alright.
Will be, probably I will not go.
Probably, I will not go this way, yeah.
Also, another...
Another thing.
Back.
Where are you from?
Ohh, you are Canada from Canada? I didn't know it. All my kids go to Canada once a week, once I not they have.
They were.
I don't know where they were, San the oldest went to San Labrador.
And the other one went to...
No, it was not Quebec, Toronto, but whatever. I didn't know that you were in Montreal, you said, no?
I'm gonna have a trip in Montreal, and I want to know...ohh.
Right, here or not?
Here.
I'm going to have a, I'm going to go to Montreal and I'm going to, I want to say to know about food, culture and all things I should know. Also, I'm interested in bobsleigh and curling. I know all interesting Canada's facts and I want to know people, I want to...
The important famous actors and singers from Montreal.
Yeah.
To our organization at three.
What is the point of this? That normally Google itself, Google itself.
It's not designed in order to look for source. Yes, if you want to look for sources, you can use also Scholar Google, but Scholar Google has to do with academic course.
This is incredible.
This is incredible. Why? Because this is this is specifically designed in order to work for source.
What I'm talking about? I'm talking about information. Finance has to do with an unpredictable future. How do you deal? How do you manage? It's unpredictable future with information.
Then, the better information you both.
The better you can, yes.
I'm going to stay just three days in Montreal and I'm going to be located, I'm going to be in the centre of Montreal. Could you make me a schedule, thinking about what to see, what to eat, where to eat, where to go? I want this to be really comprehensive.
Crafting A Montreal plan.
Oh, I'm gonna show you.
Yes.
Forget about my calendar. I just want to see a schedule.
And also I want a CSV file with all location, not the file, just the table with a location.
Maps.
My Maps.
I'm going to my maps. Yes, I have asked for a CSV file. Do you know what is a CSV?
I don't want a CSV file because I should download it and if I download the CSV you won't see it. I just want to see, do you know what is CSV?
is like markdown, but for Excel. It's not Excel. ESV is just a file with that, yes, and a CSV file. I am asking about location, yes.
I'm going to jump into another thing. My maps. What is this? These are maps that I have created. These maps that I have created, I have been in Galicia.
And these are places.
I went to all these places. I sleep in Puerto Sanabria, then I went there, and then I come back through Astorga.
How can you put all these dots in the map?
Create a new one.
By uploading.
By uploading the CSV file, yes?
You see what I mean? What I mean is that you have different tools. I want to take this out.
You have different tools and you can combine one tool with another one as if there were Lego pieces, yes?
For example.
Um, yeah, I'm gonna do one more thing.
Morning.
Having breakfast in Crew Collective Cafe.
An impressive cafeteria located just in the Royal Bank of Canada.
Then, going to plus do arms - does this make sense?
And Notre Dame, then he recommend to eat at the Olive at Warmando.
Wait, then in the afternoon to go to be export Puerto Viejo, yep.
Okay.
I am gonna raise this. I don't want my wife to see. I am planning a trip into Canada because we will go, but...
Let me come here, yep.
I want you to give me a song, yes, in English, please, with all the names and of the students you can find in the transcripts. I want the song saying something.
A funny, interesting, lovely regarding each one of the students, but based on real facts. I don't want you to create anything new. I just want to go through real facts. Yes?
In English, please, and I want this song to be a success.
What I'm thinking about, I'm thinking about using all these tools as if there were legal pieces. Yes, I'm going to say.
The song this tool is going to give me, and I'm going to take this song into Google Flow. That is another tool that is outside Google. Personally, I love the most open source. Open source is an amazing work. But after open source, Google
Is bread.
Google is absolutely great, and Google has four windows. Google has a tool, an incredible tool in order to perform, not just music, but also...
Period, and once I got this.
He's looking for all the sources.
Let me show you.
On the Google Labs, I strongly recommend you to.
Invest, not spend. Invest.
Little bit of time.
Oh.
Yeah.
A little of time here.
In Google Labs.
What is Google Apps something?
Here, oh, for example, States. Anyone knows States?
Table top, I don't know. Table top, I know stitch. Green beans, I don't know green beans. Experiments here. I want to show you stitch.
Go see it here, you can find tons of tools. Let me...
Experiments.
The web page has changed here.
Here you can find tons of different tools. Each one of these tools.
Google AI, its foresight, each one.
Each one of these tools is great. I'm looking for sticks.
Hair, stitch, yes.
Right now.
Anyone have heard about the states?
Welcome to States.
I am with my finance students showing them stitch. I want you to create a web page for finance studying. No, a financial restaurant with all Canadian
Canalia and Canalian things I have.
Estoy.
No, a disaster of prompt. Yes, let's do a better one.
I want to have, I want the web page of a Canadian restaurant located in China that also sell fishing things.
US.
Yeah.
Then probably he will ask, tell me more things regarding how do you want the webpage. Yes, this will only hear more things. Ask him.
The Parisian.
It looks great.
But this is gonna need me.
This is just going to give me the framework, the framework images of the web page. Yes, you can take this design later and put it in quantity gravity. And if you put this in quantity gravity, you will have the complete web page. Yes, but I'm showing you.
I am showing you different Lego pieces. Yes, different Lego pieces that is up to you. Just what we want or with another one, put it together. Yep.
This.
North Bistro.
Now, ohh, whatever, let let this work, yes, and let me move here. Here is the music.
OK, and now let me go into...
Google Flow Music and Video.
Video takes too much time. Google Flow, but Google Flow video is amazing. You just take a picture and the person starts singing and it becomes real. Yes?
Let me paste.
I have, yes.
I have just copy and paste.
That, yes, I have not asked anything. I have just copy and paste. Let's see.
And let me go back to Switch here.
Potin Classico del Grec, Besal Bistro, the Great North.
These are just images. These are just images with a color.
I promise that deliver something with you, yes, I could spend more time.
Hey, Cortana, down the street, the teaching is the university shows up.
Okay.
Hey Cortana.
Saudi Arabia's Saudi Arabia.
Songs of Bhagwala.
Yeah.
Save the day.
I'm sorry, I'm sorry.
I'm looking for how to stop.
These out here.
Yeah.
So, on one hand, we have taste, taste from Canada, a water adventure. Here, you can buy fishing and eating things with a Canada Canadian table and the music.
Ready to go.
And it was new in finance.
Long.
Doing.
I want.
And it's time for now, you have the work apology.
Going to work with for the rest of your life.
I've been carrying clothes for around one year.
I need to sign.
I need to get me more ideas. Yes, normally, once you hear the first song, you should say, "No, I have this to go now."
It does not work. It's time I get more.
Time technology offer more.
The more for me, the more I feed my students.
Four days.
Song there.
The system all over, yes.
I know a lot of people that have fun.
I can say it in English properly, because there are some kind of people in here.
You can keep only there.
I'm talking about people that have been here for more than 20 years. Yes, people that has passed through the system.
Be there, man.
People are like super humans, yes? They have no there, they pass over there.
They have passed over to you, yes.
There has, there are other people that.
The jail has passed over them. They have mental disorders. They are absolutely, they hear, they hear voices. The jail has passed over them. Yes? Don't let deceased pass over you.
We are there, we are here, we can do whatever you are doing.
Yes, see you.
This Wednesday at 9 also requires extra time and not how much night.
And then I...
Notebook.
