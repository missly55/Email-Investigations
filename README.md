## Email-Investigations:

*Email investigation completed as part of my cybersecurity learning through MyDFIR Forge.*

Reviewed the email headers, sender information, authentication results, URLs, and domain reputation. Also examined a follow-up email requesting participation through an additional link.

**Investigation Date:** December 22, 2026

Email Investigation #12 MythicPicnic Event Invitation

**Findings** 

**Original Email – Seria.eml**

- **Subject:** Seria
- **Sender Display Name:** Mythic Picnic
- **From:** `modash_partners[@]libero[.]it`
- **Return-Path:** `modash_partners[@]libero[.]it`
- **Recipient:** `inquiry[@]mydfir[.]com`
- **Date:** January 20, 2026, 12:38:50 UTC
- **Receiving Mail Server:** `srv7[.]swhc[.]ca`
- **Sending Mail Server:** `213[.]209[.]10[.]18`
- **Originating IP:** `154[.]219[.]17[.]118`

**Follow-up Email – Re Seria.eml**

- **Subject:** Re: Seria
- **From:** `collab[.]modash[@]libero[.]it`
- **Return-Path:** `collab[.]modash[@]libero[.]it`
- **Recipient:** `inquiry[@]mydfir[.]com`
- **Date:** January 20, 2026, 14:26:27 CET 
- **Receiving Mail Server:** `srv7[.]swhc[.]ca`
- **Sending Mail Server:** `213[.]209[.]13[.]31`
- **Originating-IP:** `79[.]37[.]102[.]71`
- **URL:** `hxxps://sweep-invite[.]digital/seas01ep02`

**Investigation Summary** (What happened)

On Tuesday, January 20, 2026, an email was received containing an invitation from someone identifying themselves as MythicPicnic. The original sender used the email address `modash_partners[@]libero[.]it`.

The sender claims to be organizing an international digital event and invited the recipient to participate. The message included several YouTube creator profile links and social media accounts as examples of participating creators and their contact information. The sender also offered payment ranging from $2,600 to $12,000, depending on participation.

A follow-up email was received on the same day but at 14:26:27 CET. This message came from a different email address, `collab[.]modash[@]libero[.]it`. Both sender addresses used the same `libero[.]it` domain and identified the sender as Mythic Picnic.

The follow-up email provided a link to a participation form hosted on `sweep-invite[.]digital`.

**Who, What, When, Where, Why, How:**
    * Who - The sender identified themselves as Mythic Picnic and used two different email addresses: `modash_partners[@]libero[.]it` and `collab[.]modash[@]libero[.]it`.
    * What - An invitation was sent to participate in a paid online creator event. The follow-up email requested that the recipient complete a participation form.
    * When - January 20, 2026. The original email arrived at 12:38:50 UTC, followed by the second email at 14:26:27 CET. 
    * Where - Both emails were delivered to the recipient's inquiry mailbox at `mydfir[.]com` through the receiving mail server `srv7[.]swhc[.]ca`.
    * Why - The sender claimed to be recruiting content creators for an international online event.
    * How - The sender contacted the recipient through email, offered financial compensation, and included creator profile links. After receiving a reply, the sender requested more information.

**Recommendations: (What steps should be taken to reduce risk or stop the activity?)**

- Do not submit personal information through the participation form.
- Verify whether the sender and the advertised event are legitimate before responding.
- Block `sweep-invite[.]digital`. 

**Analysis:**  

**Indicators Examined:** 
- **Domain:** `sweep-invite[.]digital`
- **URL:** `hxxps://sweep-invite[.]digital/seas01ep02`


## Screenshots

![VirusTotal URL Analysis](Screenshots/VirusTotal%20URL%20Analysis.png)

![VirusTotal Domain Analysis](Screenshots/VirusTotal%20Domain%20Analysis.png)

![URLScan.io Results](Screenshots/URLScan.io%20Results.png)

![Domain Registration Information](Screenshots/Domain%20Registration%20Information.png)

















![Malicious URL](Screenshots/VirusTotal URL Analysis.png)

![Malicious Domain](Screenshots/VirusTotal Domain Analysis.png)

![Malicious URL](Screenshots/ URLScan.io Results.png)

![Malicious URL](Screenshots/Domain Registration Information.png)


**Results**

- Based on the email's content, which offered financial compensation, requested personal information, and claimed that other YouTubers were participating in the event, along with the results of my analysis, I would classify this email as phishing. URLScan displayed an error indicating too many redirects. I also encountered a suspected phishing warning when trying to access the domain through browser.lol.


**Verdict:** True Positive – Phishing.
