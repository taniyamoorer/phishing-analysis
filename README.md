Phishing Email Analysis
-----------------------
A review of real phishing emails collected from my own inbox spam folder. For each sample, I recorded the sender's authentication results (SPF, DKIM, DMARC), examined the sending infrastructure, and identified the social-engineering techniques used.

----------------------------------------------------------------------------------------------------------------------------------------

## Sample 1 — Fake credit bureau alert

**From:** "3Bureau.CreditScores" <servicesmemberteam@yandex.ru>
**Subject:** Hello Taniyamoorer Your 2026 Transunion, Equifax and Experian Credit-Scores, 12/01/2026
**SPF:** pass (147.124.212.115)
**DKIM:** pass (yandex.ru)
**DMARC:** pass

**Findings:**
- Sending domain is a free Russian webmail provider (yandex.ru)
- Display name impersonates a credit score service
- Greeting uses a name that is not the recipient's (Taniyamoorer)
- Addressed to a random numbered Gmail account (support_6311175@googlemail.com)
- Subject pushes a date (12/01/2026)
- TransUnion spelled wrong ("Transunion")
- Took about 19 hours to deliver ("Delivered after 69571 seconds")
  
**Verdict:** Phishing - unclear intent

**Notes:** All three authentication checks passed because the domain is
genuine. Authentication proves the sending domain, not the sender's intent.

<img width="1090" height="461" alt="image" src="https://github.com/user-attachments/assets/8b8f5ca8-edf9-4b06-8e91-79596d817d6d" />

----------------------------------------------------------------------------------------------------------------------------------------

## Sample 2 - Fake Account Suspension 

**From:** "Cloud.Notice." <nooreply@xgtxwyxdnmy.us>
**Subject:** ⛔️ ACCOUNT SUSPENDED — YOUR ACCOUNT AND ALL DATA WILL BE DELETED.
**SPF:** pass (89.252.128.146)
**DKIM:** N/A
**DMARC:** fail

**Findings:**
- DMARC failed: the sending infrastructure is not authorized for the From domain
- No DKIM signature
- Sending domain is random-characters (xgtxwyxdnmy.us)
- Message timestamp is (Dec 31, 1969), indicating a broken or forged date
- Delivery time equals 57 years, (Delivered after 1797231444 seconds)
- Message ID contains "smtpin_added_broken,"
- Subject uses all caps, a warning emoji, and a threat of total data loss
- Display name "Cloud.Notice." is generic

**Verdict:** Phishing - credential harvesting 

**Notes:** SPF passed but DMARC failed, so the sending server wasn't authorized for the domain in the From
line. The 1969 date and missing DKIM back that up.

<img width="1075" height="409" alt="Screenshot 2026-12-16 174444" src="https://github.com/user-attachments/assets/46b7f16f-720a-4149-938d-bd9d116dd3ef" />

----------------------------------------------------------------------------------------------------------------------------------------
