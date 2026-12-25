# Trading research reading list

I'm NDC4, a manual stock trader learning to use automated trading systems, built around clear rules and market techniques, to develop alpha (returns that beat the market). This is a list of papers and websites I have actually used while researching and testing trading ideas. For each one I note what it says, what I think it is good for, and what to be careful about.

Where one of my own tests of a source is already written up in [trading-strategies-tested](https://github.com/NotDerekCarr4/trading-strategies-tested), I link to it. I keep what the authors claim separate from what I found.

A few papers would not open for me at the journal or SSRN when I checked this list, so I confirmed those citations and read their abstracts through the publisher's abstract record or a journal digest instead. Those entries say "abstract only".

Listing something here is not an endorsement of the strategy or the site. Nothing here is financial advice.

## Start with these three

1. [The Deflated Sharpe Ratio](#1-the-deflated-sharpe-ratio-bailey-and-lópez-de-prado-2014), for why the number of things you tried changes how much a good backtest means.
2. [Does Academic Research Destroy Stock Return Predictability?](#4-does-academic-research-destroy-stock-return-predictability-mclean-and-pontiff-2016), for how much published strategies tend to fade after the original study and after publication.
3. [A Profitable Day Trading Strategy For The U.S. Equity Market](#7-a-profitable-day-trading-strategy-for-the-us-equity-market-zarattini-barbon-and-aziz-2024), a published intraday breakout strategy, and a good example of why costs and fills decide short-term results.

## Contents

- [Testing honestly and overfitting](#testing-honestly-and-overfitting)
- [Intraday breakouts and day trading](#intraday-breakouts-and-day-trading)
- [Momentum, trend and asset allocation](#momentum-trend-and-asset-allocation)
- [Costs, fills and stops](#costs-fills-and-stops)
- [Useful free sites and tools](#useful-free-sites-and-tools)
- [Stock-bond correlation and market regimes](#stock-bond-correlation-and-market-regimes)

## Testing honestly and overfitting

### 1. The Deflated Sharpe Ratio (Bailey and López de Prado, 2014)

David H. Bailey and Marcos López de Prado, "The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality", Journal of Portfolio Management, 2014. [PDF on David Bailey's site](https://www.davidhbailey.com/dhbpapers/deflated-sharpe.pdf).

- **What it says.** The authors argue that the most important piece of information missing from most published backtests is how many trials were attempted. Their deflated Sharpe ratio adjusts a reported Sharpe ratio for selection bias from multiple testing and for returns that are not normally distributed.
- **Good for.** Putting a number on "this looks good, but I tried a lot of versions". It is the check I use after counting every trial.
- **Careful about.** It needs an honest trial count, including the failures. If trials are not counted, the adjustment cannot be made properly.
- **My tests.** I use it on the excess return over SPY. The code is in [trading-strategies-tested](https://github.com/NotDerekCarr4/trading-strategies-tested/blob/main/backtest_tools/deflated_sharpe.py), and the habit is described in [Testing honestly](https://github.com/NotDerekCarr4/trading-strategies-tested/blob/main/docs/testing-honestly.md).

### 2. Pseudo-Mathematics and Financial Charlatanism (Bailey, Borwein, López de Prado and Zhu, 2014)

David H. Bailey, Jonathan M. Borwein, Marcos López de Prado and Qiji Jim Zhu, "Pseudo-Mathematics and Financial Charlatanism: The Effects of Backtest Overfitting on Out-of-Sample Performance", Notices of the American Mathematical Society, 2014. [PDF on David Bailey's site](https://www.davidhbailey.com/dhbpapers/backtest-pseudo.pdf).

- **What it says.** The authors show that a high backtested Sharpe ratio is easy to get after trying a relatively small number of strategy variations, and that the more variations are tried, the more likely the backtest is overfit. They define a minimum backtest length: with only 5 years of data, they say no more than about 45 independent configurations should be tried if you want to avoid an in-sample Sharpe ratio of 1 that comes with an expected out-of-sample Sharpe ratio of 0. They treat that length as necessary but not sufficient.
- **Good for.** A short, readable explanation of why "best of many" results should be discounted, and a rough sense of how much data a search needs.
- **Careful about.** The examples rely on simplifying assumptions, which the authors say themselves. Real trials are often correlated, so counting "independent" trials is not straightforward.

### 3. ... and the Cross-Section of Expected Returns (Harvey, Liu and Zhu, 2016)

Campbell R. Harvey, Yan Liu and Heqing Zhu, "... and the Cross-Section of Expected Returns", Review of Financial Studies, 2016. [NBER working paper page](https://www.nber.org/papers/w20592).

- **What it says.** Because hundreds of factors have been tested, the authors argue that the usual significance cutoff (a t-ratio above 2.0) is too low for a newly discovered factor. Using a multiple-testing framework, they conclude that a new factor needs a t-ratio above 3.0, and they argue that most claimed findings in financial economics are likely false.
- **Good for.** A reminder that a result that is "statistically significant" by the textbook rule may not be, once you count how many things have been tried.
- **Careful about.** The cutoff depends on assumptions about how many factors were tried, including ones never published. Not everyone agrees the published record is mostly false; see [Chen and Zimmermann](#6-publication-bias-and-the-cross-section-of-stock-returns-chen-and-zimmermann-2020) below.

### 4. Does Academic Research Destroy Stock Return Predictability? (McLean and Pontiff, 2016)

R. David McLean and Jeffrey Pontiff, "Does Academic Research Destroy Stock Return Predictability?", Journal of Finance, 2016. [Journal page](https://doi.org/10.1111/jofi.12365). Abstract only: I read the abstract in the publisher's Crossref record and a [CFA Institute digest summary](https://rpc.cfainstitute.org/research/cfa-digest/2016/06/does-academic-research-destroy-stock-return-predictability-digest-summary).

- **What it says.** For 97 variables shown to predict stock returns, the authors find portfolio returns were 26% lower out-of-sample and 58% lower after publication. They treat the out-of-sample drop as an upper bound on data mining, and attribute part of the further drop after publication to investors trading on the published finding.
- **Good for.** Setting a realistic prior: a published strategy will often do worse after publication than it did in the paper.
- **Careful about.** These are averages across many cross-sectional stock predictors, not a forecast for any one strategy. The abstract also notes that returns held up better in portfolios concentrated in high-idiosyncratic-risk, low-liquidity stocks, which are harder to trade.

### 5. Replicating Anomalies (Hou, Xue and Zhang, 2020)

Kewei Hou, Chen Xue and Lu Zhang, "Replicating Anomalies", Review of Financial Studies, 2020. [NBER working paper page](https://www.nber.org/papers/w23394).

- **What it says.** The authors replicate 452 anomalies (447 in the working paper). When they reduce the influence of microcap stocks by using NYSE breakpoints and value-weighted returns, they find 65% fail the usual significance hurdle, and 82% fail a higher multiple-testing hurdle. They conclude that capital markets are more efficient than previously recognized.
- **Good for.** Seeing how much a result can depend on how small, illiquid stocks are weighted.
- **Careful about.** The conclusion depends on those weighting choices. Other replication work reaches a less pessimistic view; see the next entry.

### 6. Publication Bias and the Cross-Section of Stock Returns (Chen and Zimmermann, 2020)

Andrew Y. Chen and Tom Zimmermann, "Publication Bias and the Cross-Section of Stock Returns", Review of Asset Pricing Studies, 2020. [Federal Reserve working paper PDF](https://www.federalreserve.gov/econres/feds/files/2018033pap.pdf) (2018 version).

- **What it says.** The authors estimate how much publication bias inflates published returns, using 156 published long-short portfolios. In the working paper I read, bias-adjusted returns are only about 12% smaller than in-sample returns, and the authors argue the bias is much smaller than the drop in returns after publication, which they take as evidence that mispricing plays an important role. They present this as a different perspective from papers that find most published predictors are likely false.
- **Good for.** A counterweight to entries 3 and 5. Read together, they show that careful researchers disagree about how much of the published record is data mining.
- **Careful about.** A small publication bias does not mean a strategy will keep working after publication or after costs.

## Intraday breakouts and day trading

### 7. A Profitable Day Trading Strategy For The U.S. Equity Market (Zarattini, Barbon and Aziz, 2024)

Carlo Zarattini, Andrea Barbon and Andrew Aziz, "A Profitable Day Trading Strategy For The U.S. Equity Market", first version February 16, 2024. [Paper page at Concretum Group](https://concretumgroup.com/a-profitable-day-trading-strategy-for-the-u-s-equity-market/).

- **What it says.** The authors test opening range breakout (ORB) strategies on more than 7,000 US stocks from 2016 to 2023. They focus on "stocks in play", stocks with unusually high trading activity, often because of news. For a 5-minute ORB on the top 20 stocks in play, they report a total net return of over 1,600% and a Sharpe ratio of 2.81, against about 198% for the S&P 500. They also compare 15-, 30- and 60-minute ranges and say the reason the 5-minute range did best is unclear.
- **Good for.** A clearly written set of intraday breakout rules that can be replicated and checked.
- **Careful about.** The costs in the paper are a commission of $0.0035 per share. The headline portfolio trades long and short, with leverage up to 4x. The sample ends in 2023.
- **My tests.** My replication, with more cautious fills and costs, lost money out of sample. With paper-style fills the paper's edge showed up in-sample. Details are in [What failed](https://github.com/NotDerekCarr4/trading-strategies-tested/blob/main/docs/what-failed.md). That is a result about my fill and cost assumptions, not a verdict on the paper.

### 8. Market Intraday Momentum (Gao, Han, Li and Zhou, 2018)

Lei Gao, Yufeng Han, Sophia Zhengzi Li and Guofu Zhou, "Market Intraday Momentum", Journal of Financial Economics, 2018. [Journal page](https://doi.org/10.1016/j.jfineco.2018.05.009). Abstract only: I read the abstract in the publisher's Crossref record.

- **What it says.** Using S&P 500 ETF data from 1993 to 2013, the authors find that the market's return in the first half hour (measured from the previous close) predicts the return in the last half hour. They report the pattern is stronger on volatile, high-volume, recession and major news days, and present in other actively traded ETFs.
- **Good for.** Understanding that "intraday momentum" in the academic literature mostly means a first-half-hour to last-half-hour effect, which is different from a morning breakout.
- **Careful about.** The sample ends in 2013, and the abstract does not discuss trading costs.

### 9. Paying Attention (Berkman, Koch, Tuttle and Zhang, 2012)

Henk Berkman, Paul D. Koch, Laura Tuttle and Ying Jenny Zhang, "Paying Attention: Overnight Returns and the Hidden Cost of Buying at the Open", Journal of Financial and Quantitative Analysis, 2012. [University repository record with abstract](https://bearworks.missouristate.edu/articles-cob/576). Abstract only.

- **What it says.** The authors find a strong tendency for positive overnight returns followed by reversals during the trading day, driven by opening prices that are high relative to prices later in the day. The pattern is concentrated in stocks that recently attracted retail investors' attention. They say the extra implicit cost for retail traders who buy high-attention stocks near the open often exceeds the effective half spread.
- **Good for.** Thinking about gap-up stocks and the cost of buying near the open.
- **Careful about.** It describes average behavior across many stocks, not a trading rule.

### 10. Stock Price Reaction to News and No-News (Chan, 2003)

Wesley S. Chan, "Stock Price Reaction to News and No-News: Drift and Reversal after Headlines", Journal of Financial Economics, 2003. [Journal page](https://doi.org/10.1016/S0304-405X(03)00146-6). Abstract only: I read the abstract of the SSRN version in its Crossref record.

- **What it says.** Comparing stocks after public news with stocks that had similar returns but no identifiable news, the author finds drift after news, strongest after bad news, and some reversal after extreme moves without news. The abstract says the patterns appear to apply mainly to smaller stocks.
- **Good for.** The idea that a big move with news and a big move without news may behave differently afterwards.
- **Careful about.** The returns studied are monthly, and the effect is mainly in smaller stocks, so it may not carry over to intraday trading.

### 11. Stock Returns after Major Price Shocks (Savor, 2012)

Pavel G. Savor, "Stock Returns after Major Price Shocks: The Impact of Information", Journal of Financial Economics, 2012. [Journal page](https://doi.org/10.1016/j.jfineco.2012.06.011). Abstract only: I read the abstract through Semantic Scholar and a [CFA Institute digest summary](https://rpc.cfainstitute.org/research/cfa-digest/2013/02/stock-returns-after-major-price-shocks-the-impact-of-information-digest-summary).

- **What it says.** Using analyst reports as a stand-in for information, the author finds that large price moves accompanied by information tend to be followed by drift, while moves without information tend to reverse.
- **Good for.** A second source, with a different measure of information, pointing the same way as Chan (2003).
- **Careful about.** Same limits as Chan: this is about returns after the event over longer horizons, not about what happens within one trading day.

### 12. A Tug of War: Overnight Versus Intraday Expected Returns (Lou, Polk and Skouras, 2019)

Dong Lou, Christopher Polk and Spyros Skouras, "A Tug of War: Overnight Versus Intraday Expected Returns", Journal of Financial Economics, 2019. [Accepted manuscript at LSE Research Online](https://eprints.lse.ac.uk/87481/).

- **What it says.** The authors split returns into overnight and intraday parts. Across 14 trading strategies, they find profits were earned either entirely overnight (momentum and reversal strategies) or entirely intraday, usually with the two parts having opposite signs.
- **Good for.** Seeing that when a strategy is held, overnight or only during the day, can change where its return comes from.
- **Careful about.** This is about cross-sectional stock strategies held over longer periods, and it does not include trading costs for switching every day.
- **My tests.** In [Testing honestly](https://github.com/NotDerekCarr4/trading-strategies-tested/blob/main/docs/testing-honestly.md), holding SPY overnight had a better out-of-sample Sharpe ratio than buy-and-hold before costs, but lost money after 5 bps per side.

### 13. Do Individual Day Traders Make Money? Evidence from Taiwan (Barber, Lee, Liu and Odean, 2004)

Brad M. Barber, Yi-Tsung Lee, Yu-Jane Liu and Terrance Odean, "Do Individual Day Traders Make Money? Evidence from Taiwan", working paper, May 2004. [PDF on Terrance Odean's site](https://faculty.haas.berkeley.edu/odean/papers/day%20traders/day%20trade%20040330.pdf).

- **What it says.** Studying individual day traders in Taiwan from 1995 to 1999, the authors find that heavy day traders earned gross profits that were not enough to cover trading costs, and that in a typical six-month period more than eight out of ten day traders lost money. They also find a small group with strong past performance that continued to do well.
- **Good for.** A realistic base rate for day trading by individuals.
- **Careful about.** The traders were discretionary, in one market, decades ago. It does not test rules-based systems directly.

## Momentum, trend and asset allocation

### 14. Breadth Momentum and Vigilant Asset Allocation (Keller and Keuning, 2017)

Wouter J. Keller and Jan Willem Keuning, "Breadth Momentum and Vigilant Asset Allocation (VAA): Winning More by Losing Less", 2017. The SSRN page did not open for me; the citation is confirmed by the [Crossref record](https://doi.org/10.2139/ssrn.3002624), [Allocate Smartly](https://allocatesmartly.com/vigilant-asset-allocation-dr-wouter-keller-jw-keuning/) and [Tactfolio](https://tactfolio.com/strategies/vigilant-asset-allocation).

- **What it says.** As described by Allocate Smartly and Tactfolio, the four-asset version, VAA-G4, scores SPY, EFA, EEM and AGG each month on a momentum measure weighted toward recent months. If all four scores are positive it holds the strongest one; if any score is zero or negative it holds the strongest of LQD, IEF and SHY. The authors call this use of breadth "breadth momentum".
- **Good for.** An example of a monthly strategy designed to cut drawdowns by moving to bonds early.
- **Careful about.** It holds one fund at a time, and its momentum score leans heavily on the latest month, which means more trading. Allocate Smartly notes that including AGG among the offensive assets had a large effect on the results.
- **My tests.** I did not run my own VAA backtest. [What failed](https://github.com/NotDerekCarr4/trading-strategies-tested/blob/main/docs/what-failed.md) shows Tactfolio's tracking: slightly behind SPY on return over the full period, with a much smaller worst drawdown, and well behind SPY since publication.

### 15. Time Series Momentum (Moskowitz, Ooi and Pedersen, 2012)

Tobias J. Moskowitz, Yao Hua Ooi and Lasse Heje Pedersen, "Time Series Momentum", Journal of Financial Economics, 2012. [PDF on Lasse Pedersen's site](https://w4.stern.nyu.edu/facdir/lpederse/papers/TimeSeriesMomentum.pdf).

- **What it says.** The authors find that an asset's own past return predicts its future return over one to 12 months, in each of 58 liquid equity index, currency, commodity and bond futures, with partial reversal over longer horizons. A diversified portfolio across asset classes had little exposure to standard factors and did best during extreme markets.
- **Good for.** The basic evidence behind trend following: an asset's own trend, rather than its rank against other assets.
- **Careful about.** The strategies are long/short futures portfolios across many markets, which is not the same as a long-only stock or ETF rule.

### 16. Momentum Crashes (Daniel and Moskowitz, 2016)

Kent Daniel and Tobias J. Moskowitz, "Momentum Crashes", Journal of Financial Economics, 2016. [NBER working paper page](https://www.nber.org/papers/w20439).

- **What it says.** Momentum strategies can suffer infrequent but persistent strings of negative returns. The authors find these crashes are partly forecastable: they happen in "panic" states, after market declines and when volatility is high, and at the same time as market rebounds. A dynamic version based on forecasts of momentum's mean and variance roughly doubled the alpha and Sharpe ratio of a static momentum strategy.
- **Good for.** Knowing the main risk of momentum: sharp losses in rebounds after bear markets.
- **Careful about.** The crashes described are mainly in long-short momentum portfolios, where the short side in past losers drives much of the rebound loss.

### 17. Technical Trading Revisited (Bajgrowicz and Scaillet, 2012)

Pierre Bajgrowicz and Olivier Scaillet, "Technical Trading Revisited: False Discoveries, Persistence Tests, and Transaction Costs", Journal of Financial Economics, 2012. [RePEc record of the working paper, with abstract](https://ideas.repec.org/p/chf/rpseri/rp0805.html). Abstract only.

- **What it says.** Revisiting technical trading rules on daily Dow Jones index prices, the authors use the false discovery rate to handle data snooping. They report that an investor would never have been able to pick the future best rules in advance, and that transaction costs completely offset even the in-sample performance.
- **Good for.** A skeptical check on chart-based timing rules for a stock index.
- **Careful about.** One index, daily rules, and a specific set of rules. The abstract I read is from the 2008 working paper, whose sample ends in 2008.

## Costs, fills and stops

### 18. Zeroing In on the Expected Returns of Anomalies (Chen and Velikov, 2023)

Andrew Y. Chen and Mihail Velikov, "Zeroing In on the Expected Returns of Anomalies", Journal of Financial and Quantitative Analysis, 2023. [Federal Reserve working paper PDF](https://www.federalreserve.gov/econres/feds/files/2020039pap.pdf) (2020 version).

- **What it says.** The published version looks at 204 stock market anomalies after effective bid-ask spreads, post-publication effects and the post-2000 trading era. Its abstract says the average anomaly's expected return is about 4 basis points per month, and the strongest net, at best, about 10 basis points, even before costs such as price impact. The 2020 working paper I read covered 120 anomalies and reported about 8 basis points.
- **Good for.** Seeing how little of a published long-short anomaly tends to survive spreads.
- **Careful about.** These are long-short portfolios of individual stocks, often including small ones. Costs for liquid ETFs are much lower.

### 19. Are Momentum Profits Robust to Trading Costs? (Korajczyk and Sadka, 2004)

Robert A. Korajczyk and Ronnie Sadka, "Are Momentum Profits Robust to Trading Costs?", Journal of Finance, 2004. [Journal page](https://doi.org/10.1111/j.1540-6261.2004.00656.x). Abstract only: I read the abstract in the publisher's Crossref record.

- **What it says.** Using intraday data to estimate trading costs including price impact, the authors find that equal-weighted momentum strategies do best before costs and worst after costs. They estimate that liquidity-weighted versions could take $5 billion or more before profits vanish.
- **Good for.** The point that how a portfolio is weighted changes its trading costs.
- **Careful about.** It is about how much money a strategy can absorb, not about a small trader's costs.

### 20. The Illusory Nature of Momentum Profits (Lesmond, Schill and Zhou, 2004)

David A. Lesmond, Michael J. Schill and Chunsheng Zhou, "The Illusory Nature of Momentum Profits", Journal of Financial Economics, 2004. [Journal page](https://doi.org/10.1016/S0304-405X(03)00206-X). Abstract only: I read the abstract of the SSRN version in its Crossref record.

- **What it says.** The authors find that standard momentum strategies trade often in high-cost securities, and that the stocks with the large momentum returns are the ones with high trading costs. They conclude that the profits are an illusion.
- **Good for.** Read with Korajczyk and Sadka, it shows that researchers disagree on whether momentum survives costs, and that the disagreement turns on how trading costs are measured and which stocks are traded.
- **Careful about.** Both papers are from 2004 and study long-short stock momentum.

### 21. When Do Stop-Loss Rules Stop Losses? (Kaminski and Lo, 2014)

Kathryn M. Kaminski and Andrew W. Lo, "When Do Stop-Loss Rules Stop Losses?", Journal of Financial Markets, 2014. [MIT repository record with abstract](https://dspace.mit.edu/entities/publication/bb69ca4b-0cdc-487f-831d-63b2e84fafee).

- **What it says.** The authors set out a framework for measuring what a stop-loss rule adds to or subtracts from a strategy. They show that if returns follow a random walk, a stop-loss always lowers expected return. If returns have momentum, a stop can add value. In their futures data, some stop policies at longer sampling frequencies raised expected return while cutting volatility.
- **Good for.** A clear answer to "do stops help?": it depends on whether returns tend to continue or reverse.
- **Careful about.** The evidence is on daily index futures at longer horizons, not on intraday stops.

## Useful free sites and tools

### 22. Allocate Smartly

[allocatesmartly.com](https://allocatesmartly.com/).

- **What it is.** A site that tracks published tactical asset allocation strategies with its own backtests, net of transaction costs, and explains their rules.
- **Good for.** A plain description of a published allocation strategy's rules, and an independent backtest to compare with the authors' claims.
- **Careful about.** Some content is for members only. Backtests are hypothetical, and the site's assumptions (for example how it treats short-term Treasuries) can differ from the original paper.

### 23. Tactfolio

[tactfolio.com](https://tactfolio.com/).

- **What it is.** A strategy builder and backtester that also publishes pages on classic allocation strategies, with rules, yearly results and comparisons with SPY.
- **Good for.** Seeing a published strategy's results over different periods, including since publication, in plain language.
- **Careful about.** Figures are hypothetical and change as prices update. Some history before ETFs existed is simulated. Parts of the site are paid.

### 24. Concretum Group papers

[concretumgroup.com/papers](https://concretumgroup.com/papers/).

- **What it is.** The research page of Concretum Group, where the opening range breakout paper by Zarattini, Barbon and Aziz is posted with a free PDF.
- **Good for.** Getting the full paper behind entry 7.
- **Careful about.** These are working papers by practitioners, and the pages summarize the papers' own results.

### 25. Kenneth R. French Data Library

[Kenneth R. French - Data Library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html).

- **What it is.** Free historical returns for the US market and for portfolios sorted by size, value and other characteristics, maintained by Kenneth French and Eugene Fama.
- **Good for.** Long histories of market and factor returns, including years before many ETFs existed.
- **Careful about.** The site asks users not to redistribute the data. In 2025 it switched to a new CRSP file format, and it notes that monthly returns are now compounded from daily returns, which can change figures slightly compared with older files.

## Stock-bond correlation and market regimes

These papers ask when bonds actually protect a stock portfolio, and how a strategy might tell what kind of market it is in. I read the full text of each one. I have not tested any of these ideas myself yet; one is queued for a preregistered test later in 2027.

### 26. A Changing Stock-Bond Correlation: Drivers and Implications (Brixton, Brooks, Hecht, Ilmanen, Maloney and McQuinn, 2023)

Alfie Brixton, Jordan Brooks, Pete Hecht, Antti Ilmanen, Thomas Maloney and Nicholas McQuinn, "A Changing Stock-Bond Correlation: Drivers and Implications", Journal of Portfolio Management, March 2023. [Article page at AQR](https://www.aqr.com/Insights/Research/Journal-Article/A-Changing-Stock-Bond-Correlation).

- **What it says.** Bonds were a strong diversifier for stocks when growth news dominated the market, and a weak one when inflation news dominated. The correlation between stocks and bonds was mostly positive in the 20th century, so the negative correlation investors got used to after 2000 was the exception. The authors present a simple model based on growth and inflation uncertainty, test it in six developed markets, and suggest monitoring the correlation and adding other diversifiers.
- **Good for.** Understanding why bonds failed as a hedge in 2022 but worked in 2008 and 2020.
- **Careful about.** It explains the correlation; it does not test a trading rule. The authors work at an investment firm.

### 27. Empirical Evidence on the Stock-Bond Correlation (Molenaar, Sénéchal, Swinkels and Wang, 2024)

Roderick Molenaar, Edouard Sénéchal, Laurens Swinkels and Zhenping Wang, "Empirical Evidence on the Stock-Bond Correlation", Financial Analysts Journal, 2024. [Journal page](https://doi.org/10.1080/0015198X.2024.2317333). [SSRN working paper](https://ssrn.com/abstract=4514947).

- **What it says.** With US data back to 1875, the authors find that periods of positive stock-bond correlation have been more common than negative ones. Since 1951, high inflation and high real interest rates have gone with a higher correlation, and those two variables explain much of its movement. Positive-correlation periods meant higher risk for portfolios of stocks and bonds.
- **Good for.** A long-history check on the same idea as entry 26, from a different group of authors.
- **Careful about.** Like entry 26, it explains the correlation rather than timing it.

### 28. Is the Stock-Bond Relation Positive Again? (McMillan, 2024)

David G. McMillan, "Is the stock-bond relation positive again?", working paper, April 2024. [SSRN](https://ssrn.com/abstract=4792040).

- **What it says.** After about 20 years of negative stock-bond correlation, the author argues it has turned positive again because inflation has once more become the main macroeconomic risk, as it was from the 1970s.
- **Good for.** A short, readable argument for why the bond hedge may not be as reliable as it was from 2000 to 2020.
- **Careful about.** A 12-page working paper making an argument about the present, not a long test.

### 29. The Information Content of the Stock and Bond Return Correlation (McMillan, 2018)

David G. McMillan, "The information content of the stock and bond return correlation", Quantitative Finance and Economics, 2018. [Journal article](https://doi.org/10.3934/QFE.2018.3.757).

- **What it says.** Using US data from 1900, the author finds that the stock-bond correlation helps predict later stock and bond returns, bear markets and recessions. A falling or negative correlation, read as investors moving into the safety of bonds, signalled more risk ahead. A timing rule based on it beat buy-and-hold portfolios.
- **Good for.** An example of the correlation used as a warning signal rather than as a risk measure.
- **Careful about.** It uses five-year rolling windows, which react slowly. Its reading that "negative means danger" comes mostly from an era when a positive correlation was normal, so it may not carry over to 2000-2020, when negative was normal.

### 30. Downside Risk Reduction Using Regime-Switching Signals: A Statistical Jump Model Approach (Shu, Yu and Mulvey, 2024)

Yizhan Shu, Chenyu Yu and John M. Mulvey, "Downside Risk Reduction Using Regime-Switching Signals: A Statistical Jump Model Approach", Journal of Asset Management, 2024. [arXiv version](https://arxiv.org/abs/2402.05272).

- **What it says.** A "statistical jump model" sorts market history into bull and bear regimes and adds a penalty every time the regime changes, which keeps the regimes from flipping back and forth. A strategy that stepped out of the market in bear regimes reduced volatility and drawdowns and improved the Sharpe ratio on US, German and Japanese stock indices from 1990 to 2023, after costs and trading delays, compared with buy-and-hold and a standard hidden Markov model.
- **Good for.** The idea that a regime rule should pay a price for every switch, which cuts whipsaw.
- **Careful about.** The switching penalty is chosen by cross-validation on the strategy's own performance, which is a form of tuning. It is an academic test, not an independent replication.

### 31. Anchored Identification of Market Regimes for Dynamic Asset Allocation (Allain and Kogelbauer, 2026)

Antoine Allain and Florian Kogelbauer, "Anchored Identification of Market Regimes for Dynamic Asset Allocation", working paper, November 30, 2026. [arXiv](https://arxiv.org/abs/2611.41189).

- **What it says.** The authors guide regime models with economic templates and 14 hand-picked historical example months of crisis, inflation, expansion and fragile markets, using 12 monthly indicators. From January 1990 to April 2026, their best three-asset strategy had a Sharpe ratio of 1.19, grew 9.16% a year and had a worst drawdown of 17.08%. Buy-and-hold US stocks earned more, 11.07% a year, with a worst drawdown of 50.95%.
- **Good for.** A recent example of the usual trade-off: regime strategies cut drawdowns a lot but earn less than simply holding stocks.
- **Careful about.** The authors note that the example months were chosen with hindsight, and that the model first labelled the 2022 inflation episode as a crisis. A very new working paper.

## License

The text of this repository is licensed under [Creative Commons Attribution 4.0 International](LICENSE) (CC BY 4.0), copyright 2026 NDC4. The linked papers and websites belong to their authors and publishers.
