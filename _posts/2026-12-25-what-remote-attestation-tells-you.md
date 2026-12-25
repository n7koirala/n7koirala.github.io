---
title: "What remote attestation tells you"
excerpt: "How a verifier decides whether to trust a workload running on another machine."
permalink: /blog/what-remote-attestation-tells-you/
---

Suppose you want to send sensitive data to a program running on someone
else’s server (e.g., on Cloud). What evidence would help you decide whether to send it?

## The question a verifier asks

Imagine you’ve written a program that calculates some sensitive information (e.g., median salary at some company). You’ve reviewed the code. It returns a single number and never writes individual salaries to a log. Now a cloud service offers to run it for you.

An HTTPS connection protects the payroll file on its way to the service. But how do you know which program will open it once it arrives?

**Remote attestation** is a tool that gives you a way to check claims about a remote machine before you trust it with a secret. A verifier asks a specific question about each claim. *What did the platform measure, and does that measurement match what I expected?*

For the payroll job, one thing you’d like to check is whether the program on the server matches the version you reviewed.

## What counts as evidence?

Suppose the platform measures the application image as it loads. It computes a cryptographic hash, a short fingerprint of the image’s contents. You already have a fingerprint of the approved image from your own build process. The verifier can compare the two.

Why can’t the program just send you its fingerprint? Because a different program could send you the same public value. What matters is **who took the measurement and who can attest to its validity?**

In a hardware-backed system, the platform can produce a signed report containing measurements. The verifier checks the signature against a trusted source, such as the hardware manufacturer, then compares the measurements with approved values. A genuine report can still fail this second check. It might accurately identify an older build that logs every salary.

## How the payroll file gets unlocked

You can upload the encrypted file ahead of time and keep its decryption key in a separate key service. That leaves one decision for the service to make. Should it release the key to this particular workload?

The [IETF’s remote attestation architecture](https://www.rfc-editor.org/rfc/rfc9334.html#section-3) gives names to the three roles in that decision. Here’s one way they can work together.

1. **The attester** is the protected environment running your payroll program. It generates a key pair internally and keeps the private key inside. It obtains a signed report that ties its measurements to the public key and to a random challenge from the verifier.
2. **The verifier** checks the signature, the challenge, and the measurements. The challenge is a one-time value called a *nonce* (a number used once). It lets the verifier detect an old report replayed in response to a new request. The verifier sends its assessment and the verified public key to the key service over an authenticated channel.
3. **The relying party** is your key service. If the assessment satisfies your access policy, the service encrypts the payroll file’s decryption key using that public key. Only the holder of the corresponding private key can recover it.

That last step closes an important gap. Imagine someone forwards a genuine report from your approved environment but asks you to send the secret to a different machine. By using the public key covered by the report, the service ties delivery to the environment it checked.

Remote attestation service provided by [AWS Key Management Service](https://docs.aws.amazon.com/kms/latest/developerguide/cryptographic-attestation.html) uses this approach for supported operations with Nitro Enclaves. It encrypts the response using the public key in the attestation document.

## A fresh report can describe an old event

Now change one detail. At 9:00 a.m., a VM boots with approved firmware and an approved operating system. At 9:05, it downloads the payroll program. At 9:10, you request a fresh report.

**Can you tell which payroll program it downloaded?**

If the report covers only the boot measurements, you can’t. The approved program and the version that logs every salary could produce identical boot measurements. The challenge tells you the report was generated after your request. It doesn’t make the platform measure the application again, or even measure it in the first place.

[Google Cloud’s Confidential VM attestation overview](https://docs.cloud.google.com/confidential-computing/confidential-vm/docs/attestation-overview) describes how a VM and its host collect measurements during boot. When evaluating a deployment, look for where the application enters that process. If it arrives later, you need another way to establish which code runs. For instance, a launcher covered by the boot measurements could check the application against an approved fingerprint and refuse to run anything else.

## Would you release the key?

For the payroll job, you’d want evidence that covers the approved program, a fresh report, and a way to deliver the key only to the environment that produced the evidence. If all you had was a valid boot report and the payroll program arrived later without any checks, you’d keep the file locked.

Even a perfect fingerprint match leaves one question for the code review. Did you miss a line that writes salaries to a log? If you did, attestation could correctly confirm that the server is running the very program that leaks the data.

That’s the distinction to keep in mind when reading an attestation result. **Which part of my decision does this evidence support, and what am I still taking on trust?**
