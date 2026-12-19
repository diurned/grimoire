<div>
    <h1>Brute Force</h1>
</div>

---

A brute force attack is a method used to crack passwords or encryption keys and more. It works by systematically trying every possible combination of characters, words, or lists (like wordlists and RegEx) until the correct one is found.

Think of it like trying to open a combination lock by starting at 000, then 001, 002, and so on, until it finally clicks open. While it is slow, it is a very reliable way to gain access if the password is weak or the system doesn't have protections like account lockouts.

Brute force attacks can be categorized into two main types:
- **Online attacks**: Performed against a live system (login page, FTP, SSH service) where the attacker sends requests to a network-connected service. Tools like **Hydra** are commonly used for this.
- **Offline attacks**: Performed against a captured hash or encrypted file on a local machine. Since there is no network latency or account lockout mechanism, these are typically much faster. Tools like **Hashcat** are industry standards for this.
