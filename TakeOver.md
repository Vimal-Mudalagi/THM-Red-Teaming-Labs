
# TakeOver – TryHackMe Writeup

## Overview

TakeOver is a TryHackMe room focused on subdomain enumeration and reconnaissance.

The objective is to discover hidden subdomains using virtual host enumeration and SSL/TLS certificate inspection.

### Tools Used

- FFUF
- SecLists
- Firefox
- cURL

---

## Step 1 — Configure /etc/hosts

Open the THM AttackBox terminal and run:

```bash
sudo nano /etc/hosts
```

Add the following line at the bottom:

```text
10.49.153.149 futurevera.thm
```

> Replace the IP address with your assigned machine IP.

Save the file using `Ctrl + O`, press `Enter`, and exit using `Ctrl + X`.

<img width="360" height="38" alt="Terminal command" src="https://github.com/user-attachments/assets/03f57625-d9f0-4205-a4af-22f9db43806d" />

<img width="396" height="104" alt="Hosts file configuration" src="https://github.com/user-attachments/assets/7a8e958c-5389-4e6b-9844-9ae88687039d" />

---

## Step 2 — Visit the Website

Open Firefox inside the AttackBox and navigate to:

```text
https://futurevera.thm
```

If a certificate warning appears, you can proceed within this authorized lab environment.

Observe the website for references to:

- Blogs
- Support portals
- Links
- Other services

<img width="955" height="477" alt="Futurevera website" src="https://github.com/user-attachments/assets/df68efc9-4a1b-4734-ad58-ad2d57d86273" />

---

## Step 3 — Subdomain Enumeration

There are three common approaches to subdomain discovery:

1. Brute-force enumeration
2. OSINT-based enumeration
3. Virtual host enumeration

<img width="523" height="136" alt="Subdomain enumeration methods" src="https://github.com/user-attachments/assets/412c50f6-bc4a-410f-9b4a-bb6f7f196435" />

### Virtual Host Enumeration Using FFUF

FFUF (Fuzz Faster U Fool) is an open-source web fuzzing tool used to discover hidden web resources.

Check whether FFUF is installed:

```bash
ffuf -V
```

Search for available subdomain wordlists:

```bash
find /usr/share -iname "*subdomains*.txt" 2>/dev/null
```

<img width="664" height="143" alt="Available subdomain wordlists" src="https://github.com/user-attachments/assets/85eac07d-463b-4353-aa91-0a11b9a27a89" />

Run the following command to enumerate virtual hosts:

```bash
ffuf -u https://futurevera.thm \
-H "Host: FUZZ.futurevera.thm" \
-w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt \
-k -ac
```

### Command Breakdown

| Option | Description |
|--------|-------------|
| `-u` | Specifies the target URL |
| `-H` | Sets a custom HTTP header |
| `FUZZ` | Placeholder replaced with wordlist entries |
| `-w` | Specifies the wordlist |
| `-k` | Disables TLS certificate verification |
| `-ac` | Enables automatic response filtering |

<img width="880" height="383" alt="FFUF enumeration results" src="https://github.com/user-attachments/assets/320cb604-3501-4b86-9c3d-1171c52a32f0" />

---

## Step 4 — SSL/TLS Certificate Inspection

Visit the discovered subdomains and inspect their certificates.

In Firefox:

1. Click on the lock icon in the address bar.
2. Click on **Connection not secure**.
3. Click on **More Information**.
4. Click on **View Certificate**.
5. Inspect the **Subject Alternative Names (SANs)** field.

The SAN field reveals an additional hidden subdomain.

Add the newly discovered subdomain to the `/etc/hosts` file, mapping it to the target machine's IP address.

---

## Step 5 — Retrieve the Flag

Use cURL to inspect the HTTP response headers of the newly discovered subdomain:

```bash
curl --head http://<discovered-subdomain>.futurevera.thm
```

The flag can be found in the `Location` response header.

<img width="773" height="110" alt="Flag retrieval using cURL" src="https://github.com/user-attachments/assets/f4ab91f5-a64b-4eb6-83c0-97b2a25d1e87" />

---

## Key Takeaways

- Understanding subdomain and virtual host enumeration.
- Using FFUF for Host header fuzzing.
- Using SecLists wordlists for reconnaissance.
- Discovering hidden subdomains through SSL/TLS certificates.
- Understanding Subject Alternative Names (SANs).
- Inspecting HTTP response headers using cURL.

## Conclusion

This room demonstrates how virtual host enumeration and certificate inspection can reveal hidden assets that may not be discovered through traditional reconnaissance techniques.

**Room completed!**

---

**Platform:** TryHackMe  
**Room:** TakeOver  
**Category:** Web Reconnaissance / Subdomain Enumeration
