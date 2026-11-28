# I Ching, BaZi & 2027 Ding Wei Calendar Reference (`易經與八字曆法邊界參考庫`)

Open, deterministic reference datasets for two of the most common calendrical and structural questions in I Ching and BaZi (Four Pillars) calculation:

1. **2027 Ding Wei (Fire Goat / 丁未年) Two New Year Cutoffs** — why people born in late January or early February often see conflicting zodiac signs across calculators.
2. **I Ching Three-Coin 6 / 7 / 8 / 9 Line Mapping** — standard bottom-to-top line order, changing-line polarity flips, and links to classical multi-line reading rules.
3. **23:00 Late Zi Hour (晚子時換日) Day Pillar Boundary** — why charts for births between `23:00` and `00:00` differ across software.

---

## 1. 2027 Ding Wei (丁未火羊年) Cutoffs

| System | 2027 Boundary | Used For |
|---|---|---|
| **Solar Li Chun (立春)** | `2027-02-04 01:46:18 UTC` (`09:46 UTC+8`) | BaZi Four Pillars (`八字四柱`), Xuan Kong Flying Stars (`玄空飛星`) |
| **Lunar New Year (農曆正月初一)** | `2027-02-06` (through `2028-01-25`) | Folk Chinese Zodiac (`民俗生肖`) |

Machine-readable JSON: [`data/2027-boundaries.json`](data/2027-boundaries.json)

### Interactive Free Lookups (No Signup Required)
- **English 2027 Chinese Zodiac & Cutoff Checker**: https://yiinsight.com/tools/chinese-zodiac-2027
- **繁體中文 2027 丁未羊年十二生肖與立春／春節查詢**: https://yiinsight.com/tw/tools/chinese-zodiac-2027
- **Free BaZi Calculator (EN)**: https://yiinsight.com/bazi-calculator
- **免費八字排盤（繁體中文，標註早晚子時口徑）**: https://yiinsight.com/tw/bazi-calculator
- **免費紫微斗數本命盤（繁體中文）**: https://yiinsight.com/tw/ziwei-calculator

---

## 2. I Ching Three-Coin Line Values (6, 7, 8, 9)

Standard recording order is **bottom to top** (first toss = Line 1 / 初爻, sixth toss = Line 6 / 上爻):

| Value | Three Coins (`H=3, T=2`) | Line Type | Changing? | Relating Line |
|---|---|---|---|---|
| **6** | 3 Tails (`2+2+2`) | Old Yin (`老陰`, broken `-- x --`) | Yes | Yang (`—`) |
| **7** | 2 Tails, 1 Head (`2+2+3`) | Young Yang (`少陽`, solid `———`) | No | Yang (`—`) |
| **8** | 1 Tail, 2 Heads (`2+3+3`) | Young Yin (`少陰`, broken `-- --`) | No | Yin (`--`) |
| **9** | 3 Heads (`3+3+3`) | Old Yang (`老陽`, solid `— o —`) | Yes | Yin (`--`) |

Machine-readable JSON: [`data/three-coin-lines.json`](data/three-coin-lines.json)

### Interactive Tools & Guides
- **I Ching Coin Calculator (Enter 6/7/8/9 lines)**: https://yiinsight.com/tools/i-ching-coin-calculator
- **How to Read Multiple Changing Lines**: https://yiinsight.com/guides/i-ching-multiple-changing-lines
- **64 Hexagrams Classical Reference**: https://yiinsight.com/hexagrams
- **繁體中文八字與易經結構指南（47 篇）**: https://yiinsight.com/tw/guides
- **晚子時 23:00 換日口徑白話拆解（繁體中文）**: https://yiinsight.com/tw/guides/bazi-midnight-day-pillar

---

## Contact & License

- **General & Partnerships**: [hello@yiinsight.com](mailto:hello@yiinsight.com)
- **Support**: [support@yiinsight.com](mailto:support@yiinsight.com)
- **Website**: https://yiinsight.com

MIT — maintained by [YiInsight](https://yiinsight.com) for cultural study, deterministic chart verification, and open reference.
