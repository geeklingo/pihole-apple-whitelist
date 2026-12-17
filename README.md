# pihole-apple-whitelist

![Pi-hole](https://img.shields.io/badge/Pi--hole-FTL-black?logo=pi-hole)
![Source](https://img.shields.io/badge/source-support.apple.com%2F101555-333?logo=apple)
![Updated](https://img.shields.io/badge/updated-2026--12--18-blue)
![License](https://img.shields.io/github/license/geeklingo/pihole-apple-whitelist)

Pi-hole whitelist text files containing the hosts and domains Apple devices
need to use Apple products on enterprise networks.

Domains are taken directly from Apple's official list:
[Use Apple products on enterprise networks](https://support.apple.com/en-us/101555).

## Usage

Add a list to Pi-hole under **Domains → Regex → Add new address list** using
the raw URL, e.g.:

```
https://raw.githubusercontent.com/geeklingo/pihole-apple-whitelist/main/lists/all.txt
```

Or download the file(s) you want and add them under
**Domains → Adlists → Add a new domain adlist**.

Wildcard domains from Apple's page (e.g. `*.push.apple.com`) are listed as
bare domains (`push.apple.com`); Pi-hole also whitelists their subdomains.

## Lists

| List | Section | Domains |
| --- | --- | --- |
| [all.txt](lists/all.txt) | Everything below, deduplicated | 133 |
| [device-setup.txt](lists/device-setup.txt) | Device setup | 10 |
| [device-management.txt](lists/device-management.txt) | Device management | 11 |
| [apple-school-manager-and-apple-business.txt](lists/apple-school-manager-and-apple-business.txt) | Apple School Manager and Apple Business | 15 |
| [apple-business-device-management.txt](lists/apple-business-device-management.txt) | Apple Business device management | 6 |
| [classroom-and-schoolwork.txt](lists/classroom-and-schoolwork.txt) | Classroom and Schoolwork | 7 |
| [software-updates.txt](lists/software-updates.txt) | Software updates | 21 |
| [apps-and-additional-content.txt](lists/apps-and-additional-content.txt) | Apps and additional content | 15 |
| [carrier-updates.txt](lists/carrier-updates.txt) | Carrier updates | 6 |
| [content-caching.txt](lists/content-caching.txt) | Content caching | 5 |
| [beta-updates.txt](lists/beta-updates.txt) | Beta updates | 3 |
| [apple-diagnostics.txt](lists/apple-diagnostics.txt) | Apple diagnostics | 1 |
| [domain-name-system-resolution.txt](lists/domain-name-system-resolution.txt) | Domain Name System resolution | 1 |
| [certificate-validation.txt](lists/certificate-validation.txt) | Certificate validation | 9 |
| [apple-account.txt](lists/apple-account.txt) | Apple Account | 4 |
| [icloud.txt](lists/icloud.txt) | iCloud | 18 |
| [apple-intelligence-siri-and-search.txt](lists/apple-intelligence-siri-and-search.txt) | Apple Intelligence, Siri, and Search | 6 |
| [associated-domains.txt](lists/associated-domains.txt) | Associated Domains | 2 |
| [tap-to-pay-on-iphone.txt](lists/tap-to-pay-on-iphone.txt) | Tap to Pay on iPhone | 3 |
| [id-verifier-on-iphone.txt](lists/id-verifier-on-iphone.txt) | ID Verifier on iPhone | 4 |

Apple's page also covers firewall IP ranges and HTTP proxy configuration,
which are not domain-based and therefore not included here.

## Updating

The lists were retrieved from Apple's page on **2026-12-18**. Apple updates
the page periodically, so re-check the [source](https://support.apple.com/en-us/101555)
and its "Recent changes" section if you see connectivity issues with Apple
services.

## License

See [LICENSE](LICENSE).
