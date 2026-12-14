# Public Security Architecture

This high-level overview reflects the design described in RIFT project materials. It does not certify the deployed configuration or disclose confidential implementation details.

| Area | Public design description |
| --- | --- |
| Telegram access | Telegram Mini App account authentication and account protection |
| Wallet integration | Non-custodial TON wallet design; public wallet and transaction data used for verification |
| Identity | Face verification described in the privacy policy as an anti-abuse measure |
| Application integrity | Server-side validation and anti-abuse controls intended to support fair participation |
| Distribution | Sealed snapshot integrity metadata and beneficiary proof verification |
| Infrastructure | Access control, monitoring and traffic protection are stated security priorities |
| Organization access | GitHub organization account protection through two-factor authentication |

## Trust boundaries

The user interface, application services, third-party identity and infrastructure providers, and public TON blockchain have distinct roles and risks. Public blockchain records are not private application records. Wallet ownership verification is not a guarantee of identity or eligibility.

## Publication boundaries

Production source code, credentials, internal endpoints, security rules and thresholds, private user data, and detailed infrastructure configuration are outside the scope of this public repository.

See the [privacy summary](PRIVACY.md), [audit information](AUDIT.md), and [official risk disclosure](https://riftapp.click/risks/).
