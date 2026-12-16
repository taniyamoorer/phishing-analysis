Phishing Email Analysis
-----------------------
A review of real phishing emails collected from my own inbox and public
spam feeds. For each sample I recorded the sender's authentication results
(SPF, DKIM, DMARC), examined the sending infrastructure, and identified the
social-engineering techniques used.

----------------------------------------------------------------------------------------------------------------------------------------

## Sample 1 — Fake credit bureau alert

**From:** "3Bureau.CreditScores" <servicesmemberteam@yandex.ru>
**Subject:** Hello Taniyamoorer Your 2026 Transunion, Equifax and Experian Credit-Scores, 12/01/2026
**SPF:** pass (147.124.212.115)
**DKIM:** pass (yandex.ru)
**DMARC:** pass

**Findings:**
- Sending domain is a free Russian webmail provider; no US credit bureau sends from yandex.ru
- Display name impersonates a credit score service the address does not belong to
- Recipient is an unrelated numbered Gmail account, not the person addressed
- Greeting uses a name that is not the recipient's
- "Transunion" misspelled
- Urgency framing with a fabricated date

**Veridct:** Phishing 

**Notes:** All three authentication checks passed because the domain is
genuine. Authentication proves the sending domain, not the sender's intent.

<img width="1090" height="461" alt="image" src="https://github.com/user-attachments/assets/8b8f5ca8-edf9-4b06-8e91-79596d817d6d" />

----------------------------------------------------------------------------------------------------------------------------------------

## Sample 2 — [name]

**From:** [display name] <[address]>
**Subject:** [subject]
**SPF:** [pass/fail]
**DKIM:** [pass/fail]
**DMARC:** [pass/fail]

**Red flags:**
- [flag]

**Verdict:** [verdict]

**Notes:** [note]

---
