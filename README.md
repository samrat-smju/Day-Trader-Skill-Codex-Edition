# Day Trader Codex

**An 11-skill, Python-powered trading research toolkit for OpenAI Codex.**

I maintain this repository as a Codex-focused adaptation of the MIT-licensed [day-trader-skill](https://github.com/Jakeschincariol/day-trader-skill) by Jake Schincariol. Original copyright and license notices are retained. This repository adds shorter skill names, Codex instructions, a Windows installer, documentation, and a broker safety adaptation. It does not claim authorship of the upstream trading logic.

## Included skills

| Skill | Purpose |
|---|---|
| `scan` | Chart and opening-range scanner |
| `news` | News and filing monitor |
| `entry` | Entry setup evaluator |
| `exit` | Exit and trade-plan builder |
| `replay` | Historical and Monte Carlo replay |
| `risk` | Order and portfolio risk checks |
| `sizing` | Position sizing |
| `broker` | Local order-ticket display and logging only |
| `alerts` | Price and time alerts |
| `earnings` | Earnings and SEC company-facts analysis |
| `congress` | Public congressional-disclosure tracker |

See [SKILLS.md](SKILLS.md) and each folder's `SKILL.md` for details.

## Install globally on Windows 11

Requirements: OpenAI Codex installed and Python 3.8+ available as `python` in PATH.

1. Download this repository using **Code → Download ZIP** and extract it.
2. Open PowerShell in the extracted `Day-Trader-Skill-Codex-Edition` folder.
3. Run:

```powershell
Set-ExecutionPolicy -Scope Process Bypass
.\install-day-trader-skills.ps1
```

4. Restart Codex. Open `/skills` and try `$scan` or `$risk`.

The installer copies all 11 skill folders to `$HOME\.agents\skills\`. Existing target folders are backed up with a timestamp before replacement. For manual installation, copy the directories inside `skills/` to that destination.

## Data and configuration

The included helpers use Python's standard library. Research scripts may query public endpoints such as Yahoo Finance, Nasdaq Trader, SEC EDGAR, and House Clerk disclosure data. These sources may be delayed, unofficial, rate-limited, incomplete, or unavailable.

SEC requests may require a meaningful `SEC_USER_AGENT` environment variable with your own contact details. Never commit API keys, passwords, access tokens, broker credentials, or personal account identifiers. See [SECURITY.md](SECURITY.md).

## Safety model

- This is educational research software, not financial advice or a recommendation to buy or sell.
- A scanner match is a rule match, not a prediction or trade signal.
- Historical replays and simulations do not predict future results.
- Start with offline fixtures and paper/simulation workflows.
- The Codex `broker` skill is **local ticket display and logging only**. It does not connect to a broker or submit paper/live orders.
- Do not add broker credentials or enable unattended execution.
- Market gaps, slippage, delayed data, and missing bars can materially affect outcomes.

## Repository layout

```text
skills/
  alerts/ broker/ congress/ earnings/ entry/ exit/
  news/ replay/ risk/ scan/ sizing/
install-day-trader-skills.ps1
README.md  SKILLS.md  SECURITY.md  LICENSE
```

## Attribution

Upstream project: [Jakeschincariol/day-trader-skill](https://github.com/Jakeschincariol/day-trader-skill), by Jake Schincariol, MIT License. The upstream license is included in this repository. Please consult the upstream project for its full history and original notices.

## Disclaimer

Trading involves substantial risk, including loss of capital. No accuracy, profitability, or execution quality is guaranteed. You are responsible for independently validating data, settings, and decisions.
