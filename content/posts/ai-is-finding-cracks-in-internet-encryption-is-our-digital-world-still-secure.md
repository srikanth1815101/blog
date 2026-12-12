---
title: "AI Is Finding Cracks in Internet Encryption: Is Our Digital World Still
  Secure?"
description: OpenAI and Anthropic have independently uncovered mathematical
  weaknesses in the cryptography that protects the internet. Explore what these
  discoveries mean for digital privacy, banking, cybersecurity, software
  engineering and the urgent transition towards post-quantum cryptography.
date: 2026-12-12T06:20:03.831Z
tags:
  - Artificial Intelligence
  - Cybersecurity
  - Cryptography
  - Post-Quantum Cryptography
  - Digital Privacy
  - OpenAI
  - Anthropic
thumbnail: /images/uploads/12122026.jpeg
readingTime: 5
draft: false
---
Every time you transfer money, send a private message, make an online payment or log into a website, you trust a mathematical system operating silently behind the scenes.

That system is **cryptography**.

For decades, digital security has relied on mathematical problems that computers cannot solve within a practical amount of time.

But what happens when artificial intelligence discovers a smarter way to solve those problems?

On December 5, 2026, OpenAI and Anthropic issued a joint statement revealing that researchers using unreleased AI models had independently identified weaknesses in some of the cryptography securing the internet.

This is not another ordinary cybersecurity vulnerability.

**AI is beginning to challenge the mathematical assumptions on which digital security is built.**

## 1. What Exactly Did AI Discover?

The discoveries concern mathematical weaknesses rather than conventional software bugs or programming mistakes.

The affected algorithms and discovery methods have not been publicly disclosed. However, the companies have shared their findings with the US government.

| Question | Current Status |
|---|---|
| Did AI discover cryptographic weaknesses? | Confirmed |
| Has RSA encryption been broken? | Not publicly confirmed |
| Has the entire internet become insecure? | No evidence |
| Is there an immediate public threat? | None identified by the companies |
| Are NIST's post-quantum standards affected? | No known impact |
| Have technical details been released? | No |

Both companies are accelerating their transition towards post-quantum cryptography, targeting the first half of 2027, with critical systems transitioning earlier.

The findings are significant, but they do not mean that encrypted messages, passwords or bank accounts have suddenly become accessible to attackers.

## 2. How Does Encryption Protect the Internet?

Modern cryptography relies on mathematical problems that are easy to perform in one direction but extremely difficult to reverse without the appropriate information.

For example, multiplying two large prime numbers is relatively straightforward. Determining those original prime numbers from their enormous product can be computationally difficult.

RSA security relies on mathematical difficulty related to this problem.

Different cryptographic algorithms protect different aspects of our digital lives.

| Technology | Primary Purpose |
|---|---|
| RSA | Digital signatures and public-key encryption |
| ECC | Digital signatures and key exchange |
| AES | Data encryption |
| SHA-256 | Cryptographic hashing |
| ML-KEM | Post-quantum key establishment |
| ML-DSA | Post-quantum digital signatures |

The security of these systems depends not only on computational power but also on the mathematical techniques available to an attacker.

A sufficiently powerful mathematical breakthrough could change what was previously considered computationally infeasible.

## 3. Why AI Changes the Cybersecurity Equation

Historically, researchers have been concerned about two major threats to cryptography: increasingly powerful conventional computers and future quantum computers.

Artificial intelligence introduces another dimension — **algorithmic discovery.**

### Classical Computing

Increases the computational resources available to solve difficult mathematical problems.

### Quantum Computing

Introduces fundamentally different computational techniques that threaten certain public-key cryptographic algorithms.

### Artificial Intelligence

Could discover new mathematical relationships, identify previously unknown weaknesses and develop more efficient algorithms for solving difficult problems.

AI does not necessarily need to perform trillions of additional calculations to challenge an encryption system.

It could instead help discover a mathematical approach that reduces the number of calculations required.

> The future of cybersecurity may depend as much on advances in mathematical reasoning as on advances in computing hardware.

## 4. What Could Be Affected?

If widely deployed cryptographic algorithms become practically vulnerable, the consequences could extend across nearly every digital industry.

- **Banking and financial services:** Secure transactions, payment authentication and financial communications.
- **Private communications:** Encrypted messages, confidential emails and private conversations.
- **Web security:** HTTPS connections, digital certificates and website authentication.
- **Blockchain and cryptocurrency:** Wallet security, digital signatures and transaction authorisation.
- **National security:** Government communications, classified information and critical infrastructure.
- **Enterprise infrastructure:** Cloud platforms, software distribution, API security and identity management.

These are potential consequences of future practical cryptographic attacks, not confirmed impacts of the recent discoveries.

## 5. The Hidden Danger: Harvest Now, Decrypt Later

One of the biggest concerns in modern cybersecurity is a strategy known as **Harvest Now, Decrypt Later (HNDL).**

Attackers do not necessarily need to decrypt sensitive information today.

They could collect encrypted information, store it for years and wait until technological advancements make decryption possible.

This creates a particular challenge for information that must remain confidential for decades, including medical records, government intelligence, intellectual property and financial information.

Organisations must therefore consider not only whether their information is secure today, but also how long that information needs to remain secure.

**Data that is secure today is not guaranteed to remain secure forever.**

## 6. Post-Quantum Cryptography Is Becoming a Priority

Post-quantum cryptography, commonly known as PQC, introduces cryptographic algorithms designed to resist known attacks from both conventional and future quantum computers.

The US National Institute of Standards and Technology (NIST) has standardised several such algorithms.

| Standard | Algorithm | Purpose |
|---|---|---|
| FIPS 203 | ML-KEM | Secure key establishment |
| FIPS 204 | ML-DSA | Digital signatures |
| FIPS 205 | SLH-DSA | Hash-based digital signatures |

Unlike quantum cryptography, post-quantum cryptography does not require quantum computers. It can operate on conventional computing infrastructure.

However, migrating the internet to new cryptographic standards is an enormous engineering challenge.

Millions of applications, servers, certificates, embedded devices and legacy enterprise systems may require updates.

The recent AI discoveries add urgency to a transition that was already underway. However, post-quantum algorithms must also undergo continuous security evaluation, as resistance to quantum attacks does not guarantee resistance to every future mathematical discovery.

## 7. AI Is Becoming Both the Attacker and the Defender

Artificial intelligence presents an interesting paradox for cybersecurity.

The same technology capable of identifying weaknesses could also help researchers develop stronger security systems.

| AI as a Threat | AI as a Defence |
|---|---|
| Discovering mathematical weaknesses | Evaluating new cryptographic algorithms |
| Identifying software vulnerabilities | Automated security testing |
| Accelerating attack research | Accelerating vulnerability remediation |
| Automating malicious activities | Detecting suspicious behaviour |
| Challenging security assumptions | Improving security verification |

This could create a continuous competition between AI-assisted security research and AI-assisted exploitation.

The advantage may belong to organisations that identify, understand and address weaknesses before malicious actors can exploit them.

## 8. What Should Software Engineers and Businesses Do?

Cryptography should no longer be treated as a technology that can be implemented once and forgotten.

Organisations should begin preparing for a future where cryptographic standards may need to evolve more frequently.

- **Create a cryptographic inventory:** Understand which algorithms, libraries, certificates and protocols your systems use.
- **Design for crypto-agility:** Make cryptographic components replaceable without rebuilding entire applications.
- **Prepare for post-quantum migration:** Evaluate standardised algorithms and supported hybrid implementations.
- **Protect long-lived sensitive data:** Prioritise information that must remain confidential for many years.
- **Avoid custom cryptography:** Use established, independently reviewed security libraries.
- **Monitor security advisories:** Follow updates from trusted cybersecurity authorities and technology providers.

For individual users, there is currently no reason to panic. Keeping operating systems, browsers and applications updated remains one of the most practical precautions.

## Conclusion

For decades, cybersecurity has depended on the assumption that certain mathematical problems are too difficult for computers to solve efficiently.

Quantum computing has already challenged the long-term reliability of some of those assumptions.

Artificial intelligence is now introducing another challenge: the possibility of discovering entirely new mathematical approaches.

The recent findings from OpenAI and Anthropic do not mean that internet encryption has collapsed. But they serve as an important warning about how rapidly the foundations of digital security could evolve.

The next major cybersecurity challenge may not simply be building stronger encryption.

It may be building systems capable of adapting faster than AI can discover their weaknesses.

**If artificial intelligence can challenge the mathematics that protects our digital world, can cybersecurity evolve faster than artificial intelligence itself?**