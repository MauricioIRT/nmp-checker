# nmp-checker
Verificación de paquetes npm - Gusano Shai-Hulud


The "**Shai-Hulud"** worm represents the first successful self-replicating attack on the npm ecosystem, compromising over 500 npm packages in a supply chain attack during September 2025.
This malware marks a critical escalation in the threat to software development infrastructure, combining automated credential theft with cross-package viral propagation.

## Official Alert: CISA, September 23, 2025
## Type: Incident as a widespread supply chain compromise affecting the public npm registry, including multiple packages from CrowdStrike and other high-profile maintainers.
### Sandworms in the Supply Chain: The “Shai‑Hulud” npm Credential Theft

## Overview
Attackers slipped malicious code into new releases of a popular open-source color library @ctrl/tinycolor versions 4.1.1 and 4.1.2. The same campaign also trojanized 40+ packages across multiple maintainers.

## How it spread
Installing a compromised package ran code that stole developer/build credentials. With those credentials, attackers could publish malicious updates to other packages owned by the same maintainer, widening the attack surface.

## Who is affected
Developers and organizations that installed the tainted versions during the brief time window before takedown. Regular end-users are indirectly at risk if the apps they use were built during that period of time with the compromised packages.

## Impact
Potential exposure of keys and tokens used to publish software or access cloud services and the chance of more malicious updates being pushed using those stolen credentials.

## What you should do
As a minimum containment measures you should:

**Contact Cybersecurity Team** (forense@despegar.com)
- Remove/downgrade affected versions and rebuild from a clean cache/artifact source.
- Rotate/revoke and replace credentials used on any affected machine or CI runner (npm tokens, GitHub PATs/Actions secrets, cloud keys).
- Audit logs for signs of suspicious installs, unauthorized publishes or automated workflow files.
- Check GitHub for a new repo named “Shai-Hulud”. This campaign creates a public repo under victims’ accounts to dump stolen data.
-** However, in general, affected machines should be considered fully compromised. Therefore, notify the Cybersecurity team immediately, who will guide you through a reinstallation or hard reset.**
