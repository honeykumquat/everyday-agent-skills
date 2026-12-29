---
name: "bazi-trading-day-backtest"
description: "Backtest which BaZi (八字) day pillars a person wins or loses money on against their full trade P&L history, rate upcoming trading days as favorable, neutral or caution (有利/一般/小心), and review the rule. Use when someone asks which day pillars suit their trading. Do not use for general BaZi readings, trading advice, or without trade history."
metadata:
  version: "1.0.1"
  updated: "2026-12-29"
---

# BaZi trading-day backtest

Reply in the user's language; keep Chinese BaZi terms. Don't trust textbook favorable elements (喜用神) alone: a theory-only list (e.g. "favors Metal and Water 喜金水, so 申酉亥子 days are good") can be flatly wrong against real P&L. Test day pillars on the person's trades over the longest history, then set the rule.

## 1. Birth chart
- Need birth date and time (true solar time if possible) or four pillars; sex only for luck pillars (大运).
- If found elsewhere, say where; ask before using it.
- Short read: day master (日主), strong or weak (身强/身弱), frame (three-way combinations 三合, pair combinations 六合, clashes 冲), favorable and unfavorable elements (喜/忌). Hypothesis only.

## 2. Pull the FULL trade history (always first)
- Before any rating, statistic or review, read broker data fresh, not memory or old tables.
- Robinhood MCP: `get_pnl_trade_history`, `span: "all"`, EVERY traded account, `next_cursor` until empty; don't stop at week/month: short samples can reverse.
- Other brokers: ask for a CSV of realized P&L per trade (date, symbol, gain), plus price, time, side. Without those, expiries can't be spotted; report one set, possibly including them.
- If a trade file may not reach back to the user's first trade (e.g. it covers only this year), ask whether earlier trades exist and wait for the answer before rating. Skip the question if the user already said it holds their whole trading history.
- Drop crypto rows (coin tickers or crypto asset type) unless traded on purpose; if kept, date in the user's local time zone, weekends separately. Ask about empty-symbol rows first.
- Flag option EXPIRIES: price 0, timestamp exactly on the hour at close (20:00 or 21:00 UTC, earlier on half days), empty side. They land on Friday expiry dates, not decision day. Report results without and with them; set and score without; with-expiry is comparison only.
- Merge accounts into one daily P&L unless asked otherwise; note any trades an AI agent placed for the person.

## 3. Group daily P&L by day pillar
Anchor: 2000-01-01 = 戊午 (index 54; 甲子 = 0). Index = (54 + days since 2000-01-01) mod 60; stem = 甲乙丙丁戊己庚辛壬癸[i mod 10], branch = 子丑寅卯辰巳午未申酉戌亥[i mod 12]. Cross-check: 2024-02-10 = 甲辰.

Date trades by exchange local date (America/New_York for US stocks), not UTC: after-hours trades from 19:00 ET winter or 20:00 ET summer are next UTC date. Convert UTC times via `local_date`.

```python
import datetime as d, collections as c
from zoneinfo import ZoneInfo
S='甲乙丙丁戊己庚辛壬癸'; B='子丑寅卯辰巳午未申酉戌亥'
def gz(x):
    i=(54+(x-d.date(2000,1,1)).days)%60
    return S[i%10], B[i%12]
def local_date(utc_iso, tz='America/New_York'):  # '2024-01-03T00:30:00Z' -> '2024-01-02'
    t=d.datetime.fromisoformat(utc_iso.replace('Z','+00:00'))
    return t.astimezone(ZoneInfo(tz)).date().isoformat()
# rows: list of (date_str 'YYYY-MM-DD' in the exchange's local date, gain float, is_expiry bool)
# one row per closing fill; partial closes and several trades a day each count on their own closing date
def table(rows, include_expiry=False):
    day=c.defaultdict(float)
    for ds,g,e in rows:
        if e and not include_expiry: continue
        day[ds]+=g
    out={}
    for key in ('stem','branch'):
        grp=c.defaultdict(list)
        for ds,v in day.items():
            v=round(v,2)          # to the cent, so float noise can't fake a win or loss
            if v==0: continue     # flat day: neither win nor loss, not in the day count
            s,b=gz(d.date.fromisoformat(ds))
            grp[s if key=='stem' else b].append(v)
        out[key]={k:(sum(x>0 for x in v),len(v),sum(v)) for k,v in grp.items()}  # round only when displaying
    return out  # {key: {gz: (win_days, days, total)}}
```

Win: summed realized P&L > 0; loss: < 0; exactly 0: log "-", excluded from win rates and counts.

## 4. Set the rule
- Judge stems/branches only with >= 4 days; fewer = neutral (一般, "small sample").
- Favorable (有利): win rate ≥ 75% and total > 0. Caution (小心): win rate ≤ 35% and total < 0. Else neutral (一般).
- Conflicts: stem or branch 小心 → 小心; else either 有利 → 有利; else 一般. State it; user may change it.
- Check against the chart briefly (e.g. an Eating God (食神) day gives a strong day master an outlet; a pair combination (六合) tying up an unfavorable (忌神) branch calms the chart). If data and theory disagree, follow data, say so.
- Show best/worst stems/branches (win/days/total, standout dates), proposed rule, earlier-rule changes.

## 5. Rate upcoming trading days
- List weekdays minus exchange holidays (look up, don't assume); mark half days.
- Give ~2 weeks as: 有利 / 小心 / 其余一般.
- For a morning plan or other channel, send rule, anchor, dated examples to compute any day; only if asked.

## 6. Rules that always hold
- Ratings are hints; never change position limits, risk rules, sizing, stop-losses.
- Always caveat: sample size, regime dominance (e.g. one strong rally), gains counted on sell day not buy day, any trades an AI agent placed for the person.
- If new data contradicts the rule, propose revision, don't defend it.
- A fitted rule nearly always looks good on its own past trades; many stems and branches get tried. Only days rated pre-open after the rule was set are evidence; say so when quoting backtest win rates.
- Reflection and fun, not financial advice; never advise placing, sizing up or holding trades for a rating.
- Trend vs chop explains much of one day; say so.
- Don't store or repeat account numbers.

## 7. Regular review
Keep the rule only while it beats a plain baseline on new days.

**Log** (`bazi-trading-log.csv`), one row per trading day:
`date, 干支, rule_version, rating_given_before_open, realized_pnl, pnl_with_expiries, win(Y/N/-), hit(Y/N/-), note`
- Rate BEFORE the open, never after seeing results.
- hit: 有利 + win = Y; 有利 + loss = N; 小心 + loss = Y; 小心 + win = N, any size ("traded small": user-defined, notes only). No trades, flat, 一般 = "-".
- Baseline = win rate of non-zero P&L trading days in the period, without expiries. Helps only if 有利 days beat it and 小心 days trail it.
- Version and date rule changes; score periods against the rule live then.

**Daily (after close):** read today's P&L and positions fresh, every account, noting any orders an AI agent placed for the person; write the row; in 1–2 lines say if the rating matched and what the market did (trend, chop, news); rate the next trading day (skip weekends/holidays).

**Weekly (Friday after close or weekend):** table (date, 干支, rating, P&L, hit); hit rate and P&L by rating (有利/一般/小心) vs baseline; did it help? Next week's ratings.

**Monthly:** re-pull FULL history (span all), re-run section 3; flag stems/branches whose win rate moved 15+ points or newly reached 4 days; score hit rate, 有利 vs 小心 vs baseline, P&L by rating; note the month pillar (流月) and market regime. Propose revisions with evidence; change only on the person's yes, bump version.

**Yearly (first trading days of January):** all rule versions and accuracy, year and all-time tables, best/worst pillars, the current year pillar's (流年) context, regime caveat (one rally or crash can carry a year). Decide together: keep, revise, drop.

**Scheduling:** if possible, offer four runs (daily, Friday, first trading day of month, early January), each reading broker data fresh and posting its review; else say when to ask. Report misses as plainly as hits; say how many days support a judgment.

## Don't / Stop conditions
- No birth date/time or four pillars: stop and ask; never guess.
- Incomplete trade history (missing accounts, span, P&L): stop, ask for the export; never rate from memory or partial data.
- Never change the live rule without the person's yes, or treat a rating as a trade reason.
