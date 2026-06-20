# ADR 001: Use the Message-layer security tactic
Time Grapher communicates with the server component on the Internet via wifi in order to send a summary of the watch evaluation report. Sending the report securely is a challenge. Attackers may intercept the report data in the middle of transmission, and they may alter the data. 

## Decision 
We will use Message-layer security tatic to encrypt all data and exchange the key for the encryption. We will use RSA-4096 to exchange AES key, and AES-256-GCM will encrypt the actual data. 

## Rationale 
We decide to use RSA-4096 and AES-256-GCM algorighm for highest level of security. Alternatively, we may use RSA-2048 for key exchnage and AES-128-GCM algorithm to encrypt the actual data. This provides faster performance but less security. 

We argue that security is more important than peformance in the context of customers' watch data to protect their private information.

### High-level comparison of different algorithms
| Algorithm | Key Size | Security Level | Performance |
|---|---|---|---|
| RSA-4096 | 4096-bit | Very High | Slow |
| RSA-2048 | 2048-bit | High | Fast |
| AES-256-GCM | 256-bit | Very High | Slow |
| AES-128-GCM | 128-bit | High | Fast |

### References
- RSA — [NIST SP 800-56B Rev 2](https://csrc.nist.gov/publications/detail/sp/800-56b/rev-2/final)
- AES-GCM — [NIST SP 800-38D](https://csrc.nist.gov/publications/detail/sp/800-38d/final)

## Status
Proposed

## Consequences
- Time grapher will have a greater degree of security for sending the report data to server.
- The additional computation power will incur to exchange the key and encrypt the data, which decreases the end-to-end latency.
- The additional data transimission will incur to exchange the key.