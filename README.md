# Phishing Awareness Analysis

DecodeLabs Cybersecurity Internship, Project 3

## About
This report analyzes sample phishing messages to identify suspicious links
and keywords, list the red flags in each one, and explain why the message
is unsafe. It also includes a red flag checklist and a triage decision tree.

> All messages below are fictional examples created for training purposes.
> The domains and phone numbers are made up.

---

## Sample 1: Fake Account Suspension Email

**From:** PayPal Support <support@paypa1-security.com>
**Subject:** URGENT: Your account will be suspended in 24 hours

> Dear Customer,
>
> We detected unusual activity on your account. Your account will be
> suspended within 24 hours unless you verify your identity immediately.
>
> Click here to verify now: http://paypa1-security.com/login-verify
>
> Failure to act will result in permanent loss of access.
>
> PayPal Security Team

### Suspicious Link
- `http://paypa1-security.com/login-verify`
  - The domain uses the number **1** instead of the letter **l** in "paypal" (typosquatting).
  - It uses `http`, not `https`, so the connection is not encrypted.
  - The real PayPal domain is `paypal.com`.

### Suspicious Keywords
`URGENT`, `suspended`, `verify your identity immediately`, `Failure to act`, `permanent loss`

### Red Flags
1. **Sender domain mismatch:** the address uses a lookalike domain, not the real brand.
2. **Urgency:** a 24-hour deadline pushes you to act without thinking.
3. **Fear:** it threatens permanent loss of access.
4. **Generic greeting:** "Dear Customer" instead of your real name.
5. **Link to a login page:** it asks you to enter credentials through an email link.

### Why It Is Unsafe
The link leads to a fake login page built to steal your username and password.
The urgency and fear are designed to make you click before you check.

### Triage Verdict
**Malicious: Block the domain and escalate to the security team.**


---

## Sample 2: Fake CEO Wire Transfer Request (Business Email Compromise)

**Display Name:** Michael Adeyemi, CEO
**From:** ceo.urgent@executive-update.com
**Subject:** IMMEDIATE ACTION REQUIRED: Transfer Authorization

> Hi,
>
> I am in a meeting and cannot take calls. I need you to process a wire
> transfer of $18,500 to a new vendor today. This is strictly confidential.
> Do not discuss this with anyone and skip the usual approval steps because
> we are running out of time.
>
> I will send the account details once you confirm. Reply as soon as you see this.
>
> Michael

### Suspicious Links
- No clickable link, but the sender domain `executive-update.com` is suspicious.
  - A real CEO would write from the company's own email domain.
  - The display name looks trusted, but the real address behind it belongs to an outside domain (display name spoofing).

### Suspicious Keywords
`IMMEDIATE ACTION REQUIRED`, `wire transfer`, `strictly confidential`, `Do not discuss`, `skip the usual approval steps`, `cannot take calls`

### Red Flags
1. **Display name spoofing:** the name shows the CEO, but the real address is an outside domain.
2. **Authority:** it impersonates a senior executive to demand quick compliance.
3. **Urgency:** it says "today" and "as soon as you see this".
4. **Secrecy:** it tells you not to discuss it with anyone.
5. **Bypassing procedure:** it asks you to skip normal approval steps.
6. **Unreachable sender:** "cannot take calls" stops you from verifying by phone.
7. **Money request:** it asks for a wire transfer to a new vendor.

### Why It Is Unsafe
This is a Business Email Compromise (BEC) attack. The attacker uses authority, urgency
and secrecy to push an employee into sending money before anyone can verify the request.
Once a wire transfer is sent, it is very hard to recover.

### Triage Verdict
**Malicious: Do not reply or send money. Verify through a known phone number and report to the security team.**

---

## Sample 3: Fake Package Delivery Text (Smishing)

**From:** +1 (555) 013-4472
**Channel:** SMS

> SwiftShip: Your package could not be delivered due to an incomplete address.
> Update your details within 12 hours or it will be returned to sender and a
> $2.99 redelivery fee will apply:
> http://swiftship.delivery-reschedule.com/track

### Suspicious Link
- `http://swiftship.delivery-reschedule.com/track`
  - Read the domain from **right to left** to find the true root domain. Here it is `delivery-reschedule.com`, **not** `swiftship`.
  - `swiftship` is only a fake subdomain placed at the front to look trusted (the subdomain trap).
  - It uses `http`, not `https`.

### Suspicious Keywords
`could not be delivered`, `within 12 hours`, `returned to sender`, `redelivery fee`

### Red Flags
1. **Unknown sender:** a random phone number, not an official sender ID.
2. **Unexpected message:** it refers to a package you may not be expecting.
3. **Urgency:** a 12-hour deadline.
4. **Small fee:** the low $2.99 charge lowers your guard and is meant to capture card details.
5. **Fake subdomain:** the brand name appears in the link, but the real domain belongs to someone else.
6. **Vague details:** no tracking number, name or order reference.

### Why It Is Unsafe
Text messages hide most of the clues that email shows, and links are hard to inspect on a phone.
The link leads to a fake page that collects your address, card number and personal details.

### Triage Verdict
**Malicious: Do not tap the link. Delete the message, report it as spam, and block the number.**

---

## Red Flag Checklist

Use this checklist on any suspicious email or message. One red flag is a warning, and several together mean the message is probably malicious.

**Sender**
- [ ] The display name does not match the real email address
- [ ] The domain is a lookalike (typos, extra words, numbers replacing letters)
- [ ] The message comes from an unknown number or an unexpected sender

**Links and Attachments**
- [ ] The link text does not match where it really goes (hover to check)
- [ ] The true root domain, read from right to left, is not the real brand
- [ ] The link uses `http` instead of `https`
- [ ] The attachment is an unexpected file type (`.zip`, `.iso`, `.js`, `.scr`, or an HTML file)

**Content and Psychology**
- [ ] Urgency or a short deadline
- [ ] Fear, threats or legal consequences
- [ ] Authority: it claims to be a CEO, IT, a bank or the government
- [ ] A prize, refund or reward you did not expect
- [ ] Secrecy: "don't tell anyone" or "skip the normal process"
- [ ] A generic greeting such as "Dear Customer"

**Requests**
- [ ] It asks for a password, MFA code or card details
- [ ] It asks for money, gift cards or a wire transfer
- [ ] It asks you to call a phone number inside the message
- [ ] It asks you to scan a QR code you were not expecting

---

## Triage Decision Tree

```
Incoming suspicious message
        |
        v
Does it match any red flags on the checklist?
        |
   +----+--------------------------+
   |                               |
  NO                              YES
   |                               |
   v                               v
 SAFE                  Does it ask for credentials, money,
 Close the case        or contain a suspicious link/attachment?
                                   |
                        +----------+-----------+
                        |                      |
                   Only mild flags       Clear malicious intent
                        |                      |
                        v                      v
                  SUSPICIOUS               MALICIOUS
                  Warn the user and        Block the domain/sender,
                  verify through a         report to the security
                  second channel           team and escalate
```

**Golden rule: Pause, Verify, Report.**
1. **Pause:** stop and notice urgency, fear or authority.
2. **Verify:** confirm through a different channel, such as a known phone number.
3. **Report:** use the reporting channel and don't just delete the message.

---

## Summary of Samples

| Sample | Type | Channel | Main Trick | Verdict |
|--------|------|---------|------------|---------|
| 1. Account suspension | Phishing | Email | Lookalike domain and fear | Malicious |
| 2. CEO wire transfer | BEC (spear phishing) | Email | Authority, urgency, secrecy | Malicious |
| 3. Package delivery | Smishing | SMS | Fake subdomain and small fee | Malicious |

## Key Lessons
- Attackers use **urgency, fear, authority and curiosity** to stop you from thinking.
- Always check the **real sender address** and the **true root domain** of a link.
- Never use contact details or links inside a suspicious message to verify it.
- Verify through a **second channel**, then **report** the message.

## Conclusion
Phishing succeeds by exploiting the gap between a technical control and a human reaction.
By learning the red flags, reading links from right to left, and following the
Pause, Verify, Report routine, users become the "human firewall" that closes that gap.

## Tools and Concepts Used
- Threat analysis and social engineering
- Email header and domain inspection
- Red flag checklist and triage decision tree
- Markdown documentation

## Author
Nwanosike paul Chinonye, DecodeLabs Cybersecurity Intern