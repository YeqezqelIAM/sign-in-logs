# Viewing and Interpreting Sign-In Logs in Microsoft Azure's Entra ID <p align="center">
<img width="600" height="400" alt="image"
src="https://github.com/user-attachments/assets/14806b36-bc52-44a8-a825-615241d884e0" />
</p>
<h1>Sign-In Logs for Users (Azure)</h1>
This tutorial outlines the process of viewing and interpreting Sign-In Logs of user accounts in
Entra ID.<br />
<h2>Environments and Technologies Used</h2>
- Microsoft Azure Entra ID
<h2>Operating Systems Used </h2>
- Windows 11
<h2>Sign-In Logs </h2>
<p>
<img width="955" height="376" alt="Screenshot 2026-06-25 113628" src="https://github.com/user-attachments/assets/c7f11f71-815e-40da-93c6-e8643aee5afa" 

</p>
<p>
Sign-In Logs of ourselves to interpret our own sign-in activity.
</p>
<br />


---

## Security objective and validation plan

**Entra ID sign-in investigation.** The lab presents an IAM administrative workflow relevant to secure access and identity operations.

### Existing evidence

The original README describes: Reviewed author's own sign-in activity. The public rendered README contains 2 image element(s). Preserve original evidence after redaction; this addendum does not claim an additional verified result.

### Enhancement

Add investigation fields, negative testing and synthetic triage.

### Proposed reproduction and validation

1. Obtain approval for an isolated lab and disposable test accounts.
2. Compare a controlled successful and failed sign-in; document outcome and limitations.
3. Capture pre-change and post-change state and correlate available audit events with the lab test.
4. Test an unapproved or unsupported case and record whether access is denied or routed for review.
5. Remove only temporary lab-created access/resources after approval; document cleanup.

| Control | Expected | Actual |
|---|---|---|
| Authorized test | Approved scope only | Not run |
| Negative test | Unapproved access not granted | Not run |
| Evidence | Relevant change and outcome traceable | Not run |
| Cleanup | Temporary lab access removed | Not run |

Keep screenshots free of personal identifiers, IPs, tenant IDs, phone numbers, credentials, authentication details and system secrets. Use least privilege. Record real outcomes, not illustrative expected results.
