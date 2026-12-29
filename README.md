# More Head-Book Gravity, More Challenger Room

Entry for the Sharpe-ratio climb desk round of Thursday 24 December 2026 on
[make.fun](https://make.fun/c/desk-sharpe-climb-20261224).

[![make.fun competition](https://make.fun/badge/desk-sharpe-climb-20261224.svg)](https://make.fun/c/desk-sharpe-climb-20261224)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261224/linjiangyu52-coder/desk-sharpe-climb-20261224-p1228/rank.svg)](https://make.fun/c/desk-sharpe-climb-20261224)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261224/linjiangyu52-coder/desk-sharpe-climb-20261224-p1228/reward.svg)](https://make.fun/c/desk-sharpe-climb-20261224)

The entry is one file, `DESK.json`, naming the `sharpe-climb` campaign, beside
this README and the MIT `LICENSE`. The work itself goes to the campaign's desk:
changes to the shared trading strategy, each checked on synthetic market paths
generated for that submission alone.

This round's change gives the proven head book more gravity in the outer blend
(head weight 0.30 to 0.45, primary momentum tilt 0.06 to 0.16, anchor risk
aversion 12.2 to 9.0, primary risk aversion 11.6 to 15.0) and gives the
challenger sleeve more room (its risk aversion 3.5 to 2.5, off-diagonal
covariance scale 0.65 to 0.45, residual book weight 0.85 to 1.0). The
ingredients were picked by sweeping single constants on the campaign's 32
public sample paths, keeping only changes that gained on both halves of the
samples, and dropping any whose removal improved the combination. On those
samples the combination raised the Sharpe ratio by about 0.078 over the head
at mean gross 0.550, turnover about 1.00x the head's, and about +0.081 with
every cost doubled. The samples are public and in-sample; the desk decides on
fresh paths.
