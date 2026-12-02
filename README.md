# Server-Side Request Forgery

Solutions to the PortSwigger Web Security Academy server-side request forgery (SSRF) labs, with custom Python exploit scripts and step-by-step walkthroughs.

## About

Server-side request forgery (SSRF) happens when an application makes a request to a URL that an attacker controls or influences. Because the request comes from the server, it can reach places the attacker can't, such as localhost, internal hosts on a private network, and admin interfaces that are only exposed inside the network.

SSRF often gets past simple defenses. Blocklists, string filters, and whitelist checks can be bypassed with alternative IP formats, URL encoding, embedded credentials, open redirects, and parser differences.

Each lab in this repository has its own folder containing:

- **Python exploit script:** automates the requests needed to deliver the payload and checks the outcome.
- **Step-by-step walkthrough:** explains the feature being abused, the defense being bypassed, and how to prevent it.

## Labs

| # | Lab | Technique / Bypass | Status |
|---|-----|--------------------|--------|
| 1 | Basic SSRF against the local server | Direct request to `http://localhost/admin` through the stock checker | ✅ Solved |
| 2 | Basic SSRF against another back-end system | Scanning `192.168.0.X:8080` for the internal admin interface | ✅ Solved |
| 3 | Blind SSRF with out-of-band detection | Referer header triggers a request to an external domain | ⚠️ Confirmed with interactsh, not solved on PortSwigger (requires Burp Collaborator) |
| 4 | SSRF with blacklist-based input filter | Alternative address `127.1` and double-encoded `%2561dmin` | ✅ Solved |
| 5 | SSRF with filter bypass via open redirection | Open redirect in `/product/nextProduct` chained with the stock checker | ✅ Solved |
| 6 | SSRF with whitelist-based input filter | Embedded credentials and encoded `#` (`%2523`) to change the parsed host | ✅ Solved |

## Usage

Enter the base URL of your lab instance, without any path after it, for example `https://YOUR-LAB-ID.web-security-academy.net`.

Some payloads must reach the server unchanged, such as `%2561` and `%2523`. For those labs, the script builds the value directly, so `requests` does not encode the `%` signs a second time.

Some responses return the internal server's status code through the stock checker. For example, a delete can show `401` even when the lab is solved. Each script confirms the outcome by checking whether `carlos` is still listed, rather than relying on the status code.

## Key Takeaways and Prevention

- **Never let users choose the URL the server requests.** Map user choices to fixed backends or IDs.
- **Validate the final destination, not the input string.** Resolve the host to an IP, check it against an allowlist, and connect to that IP.
- **Check every redirect.** A safe first URL can redirect to an internal one if the server follows the redirect blindly.
- **Parse URLs once.** Validators and request code that read the same string differently allow bypasses.
- **Require authentication on internal admin interfaces.** Network location alone is not a defense.

## Disclaimer

This repository is created strictly for educational purposes and authorized security research. All exercises were performed within isolated PortSwigger Web Security Academy environments.

## Author
GlitchWH (Waqas Hussain) 
