# 02.Phishing_Email_Analyzer

# 📧 QuillBot Privacy Policy Update - Email Header Analysis

## 📝 Task Overview
This project involves analyzing the **email header and authentication details** of the official *QuillBot Privacy Policy Update* email received on **October 9, 2025**.  
The goal was to verify the **authenticity** of the email and ensure it was **not a phishing attempt**.

---

## 🎯 Objective
- To analyze the complete email header.  
- To verify **SPF**, **DKIM**, and **DMARC** authentication results.  
- To confirm whether the email originated from **QuillBot’s verified domain**.  
- To provide a final conclusion about the email’s legitimacy.

---

## 🧩 Email Details
| Field | Value |
|-------|--------|
| **From** | QuillBot <updates@mail.quillbot.com> |
| **Subject** | QuillBot Privacy Policy Update |
| **Date** | Thu, 09 Oct 2025 15:43:00 +0000 |
| **Mailing Service** | Mailgun via Customer.io |
| **IP Address** | 198.244.52.27 |
| **Authentication** | SPF ✅ • DKIM ✅ • DMARC ✅ |

---

## 🔍 Header Analysis

### ✅ SPF (Sender Policy Framework)
**Result:** Pass  
The sending IP (`198.244.52.27`) is authorized for `mail.quillbot.com`.  
> Verified via SPF TXT record lookup.

### ✅ DKIM (DomainKeys Identified Mail)
**Result:** Pass  
DKIM signatures match both:
- `cio109224.mail.quillbot.com`
- `mailgun.org`  
> Confirms message integrity and sender authenticity.

### ✅ DMARC (Domain-based Message Authentication)
**Result:** Pass  
DMARC alignment successful for the `mail.quillbot.com` domain.  
> Policy: `quarantine`, meaning non-compliant emails would be flagged.

---

## 💡 Additional Observations
- Email was delivered instantly with **0-second delay**.  
- Message signed using **Mailgun** (QuillBot’s verified email service).  
- Links in the message point only to **quillbot.com** and **help.quillbot.com**.  
- Gmail’s ARC and authentication chain both confirmed validity.

---

## 🛡️ Final Conclusion
✅ The **QuillBot Privacy Policy Update email is legitimate**.  
It passed all major email authentication checks (SPF, DKIM, DMARC) and was sent through verified Mailgun servers used by QuillBot.  
No evidence of spoofing or phishing detected.

---

## 🧠 Tools Used
- Gmail Email Header Analyzer  
- MXToolbox (for DNS record and SPF verification)  
- Manual header inspection  
- DNS lookup for DKIM keys and Mailgun IP validation

---

## 📚 Learning Outcome
- Gained practical experience in reading and interpreting email headers.  
- Understood how SPF, DKIM, and DMARC authentication protect against email spoofing.  
- Learned to differentiate between legitimate and phishing messages.

---

## 🧾 References
- [QuillBot Official Website](https://quillbot.com)  
- [Mailgun Email Service](https://www.mailgun.com)  
- [Google Support: Trace Email Headers](https://support.google.com/mail/answer/22454?hl=en)  
- [MXToolbox Email Header Analyzer](https://mxtoolbox.com/EmailHeaders.aspx)

---

### 🖊️ Screnshoots

<img width="890" height="384" alt="22_1" src="https://github.com/user-attachments/assets/8e7c9cab-4732-422c-81e4-3cb4569e5173" />

<img width="755" height="413" alt="22_2" src="https://github.com/user-attachments/assets/3ff14429-c4d7-4ea1-b4dd-30717784d2a9" />

<img width="932" height="460" alt="22_3" src="https://github.com/user-attachments/assets/e3a921bc-d11d-4348-9726-d17739961aec" />

<img width="899" height="418" alt="image" src="https://github.com/user-attachments/assets/48974684-6ab6-48c7-9685-5171ada9f596" />





---


