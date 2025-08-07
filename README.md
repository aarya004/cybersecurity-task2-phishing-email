Phishing Email Analysis Report
This report provides a detailed analysis of a suspicious email, focusing on its header data, authentication status, and relay path. The goal is to identify whether the email is legitimate or part of a phishing attempt.
Recipient Name: Aarya Chavan 
Email: aaryachavan87@gmail.com
Date : August 5,2025 7:00PM
________________________________________
Summary Table
Authentication Method	Status	Remarks
SPF	PASS	SPF is aligned and authenticated using SendGrid.
DKIM	FAIL	DKIM signature failed; public key mismatch for hackingflix.com.
DMARC	PASS	DMARC policy is set to quarantine and passed, but DKIM failure still poses a risk.
________________________________________
1. Email Header Overview
The email header was extracted and analyzed using tools such as MXToolbox. Key components like Received-SPF, DKIM-Signature, and Return-Path were reviewed to understand the flow and authenticity of the message.
 
________________________________________
2. SPF Validation
•	SPF (Sender Policy Framework) checks if the email was sent from an IP authorized by the domain.
•	The IP address 149.72.58.57 used SendGrid, which is authorized for hackingflix.com.
•	Result: ✅ PASS
 
________________________________________
3. DKIM Validation
•	DKIM (DomainKeys Identified Mail) ensures the email has not been altered.
•	The DKIM signature check failed.
•	This means either the message was modified or not signed correctly.
•	Result: ❌ FAIL
 
________________________________________
4. DMARC Policy Check
•	DMARC combines SPF and DKIM to determine email authenticity.
•	Even though DKIM failed, DMARC passed due to SPF alignment.
•	The policy is set to quarantine, meaning suspicious emails go to spam.
•	Result: ✅ PASS, but with risk due to DKIM failure.
 
________________________________________
5. Relay Path Analysis
•	The message went through multiple SMTP relays (4 hops total).
•	The original domain appears as flodesk.com, not hackingflix.com.
•	This mismatch in sending source may indicate spoofing.
 
________________________________________
6. Legitimate Email Comparison
•	A separate analysis of a legitimate email from edchart.com (Amazon SES) was done.
•	SPF, DKIM, and DMARC all passed.
•	The authentication chain is clean, showing what a secure email should look like.
 
________________________________________
Conclusion
⚠️ The analyzed email fails DKIM and has inconsistencies in the relay path, indicating it is likely a phishing attempt, even though SPF and DMARC pass. It should be treated with caution.
________________________________________
Appendix: Email Header Screenshots
📌 Insert these images on new pages in your Word document.
•	Screenshot 1 – Full header overview from MXToolbox
•	Screenshot 2 – SPF record validation
•	Screenshot 3 – DKIM failure details
•	Screenshot 4 – DMARC policy result
•	Screenshot 5 – SMTP relay path trace
•	Screenshot 6 – Comparison header from a legitimate sender
 
Tools Used:
•	Gmail( To view the message)
•	MXToolbox Email Header Analzyer
•	Screenshot Tool

AUTHOR: AARYA CHAVAN 05-08-2025
