# NilePantry Orders (Sprint 1: Networks & Web)

**Live Order-Status Page (GitHub Pages):** https://<YOUR-USERNAME>.github.io/nilepantry-orders/web/order-status/

This repository documents how customers reach NilePantry, captures and analyzes network traffic (`nslookup`, `curl`, Wireshark, Postman), and provides a responsive, accessible static order-status page.

## Repository Structure

- **`web/order-status/`**: Static HTML5 & CSS3 order-status page (`index.html`, `styles.css`, and optional `images/`). No JavaScript or CSS frameworks are used.
- **`postman/`**: Exported Postman collection v2.1 (`nilepantry-api-exploration.postman_collection.json`) with the `baseUrl` collection variable, 8+ requests, and automated tests.
- **`network/`**:
  - `landscape-diagram.png`: Network path diagram from a customer's phone in Giza to the order service, showing protocols, ports, TCP/IP layers, and TLS boundaries.
  - `curl/`: Saved outputs for DNS lookup (`01-dns-lookup.txt`), timing (`02-timing.txt`), and HTTP calls (`03-get-customer.txt` to `07-plain-http.txt`).
  - `wireshark/`: Filtered packet captures (`https-to-api.pcapng` and `plain-http.pcapng`).
- **`docs/`**: Final report (`landscape_report.pdf`, ≤ 8 pages) covering the diagram walk-through, captures, REST analysis, proposed order API endpoints, accessibility fixes, and answers to the 4 questions in `architecture_notes.md`.

## How to Run / View

1. **Order-Status Page**: Open the live GitHub Pages link above, or open `web/order-status/index.html` directly in any browser.
2. **Postman Collection**: Open Postman → **Import** → select `postman/nilepantry-api-exploration.postman_collection.json` → run via **Collection Runner** (no edits needed; uses `baseUrl`).
3. **Wireshark Captures**: Open `.pcapng` files in `network/wireshark/` using Wireshark.
4. **Report**: Open `docs/landscape_report.pdf`.

## AI Assistance Disclosure

AI assistance was used for explanation, review, and formatting guidance during this sprint. All captures, tests, code, and final deliverables were verified and completed by me.