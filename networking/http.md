# HTTP, HTTPS, Methods and Ports

## HTTP (Hyper Text Transfer Protocol)

HTTP is the protocol browsers and servers use to exchange web content.

It's a **request/response** protocol. The client sends a request (`GET`, `POST`, `PUT`, `DELETE`, etc.), and the server replies with a status code (`200 OK`, `404 Not Found`, `500 Internal Server Error`, ...) plus the content.

By default it runs on **port 80** and everything is sent in plain text, so anyone on the network path can read or alter it.

---

## HTTPS

HTTPS (HTTP Secure) is the same protocol wrapped in **TLS (Transport Layer Security)**, by default on **port 443**.

It adds three things:

- **Encryption:** traffic can't be read by eavesdroppers.
- **Integrity:** data can't be modified in transit without detection.
- **Authentication:** a certificate issued by a trusted authority proves you're talking to the real server.

|                          | HTTP                  | HTTPS                                                    |
| ------------------------ | --------------------- | -------------------------------------------------------- |
| Port                     | 80                    | 443                                                      |
| Encrypted                | No                    | Yes (TLS)                                                |
| Server identity verified | No                    | Yes (certificate)                                        |
| Browser indicator        | "Not secure" warning  | Padlock                                                  |
| SEO / modern features    | Penalized, restricted | Required for HTTP/2+, service workers, geolocation, etc. |

---

## HTTP Methods

HTTP methods (also called verbs) tell the server what action the client wants to perform on a resource.

| Method    | Purpose                                                        | Has body? | Safe\* | Idempotent\*\* |
| --------- | -------------------------------------------------------------- | --------- | ------ | -------------- |
| `GET`     | Retrieve a resource                                            | No        | Yes    | Yes            |
| `POST`    | Create a resource or submit data for processing                | Yes       | No     | No             |
| `PUT`     | Replace a resource entirely (or create it at a known URL)      | Yes       | No     | Yes            |
| `PATCH`   | Partially update a resource                                    | Yes       | No     | No (usually)   |
| `DELETE`  | Remove a resource                                              | Optional  | No     | Yes            |
| `HEAD`    | Same as `GET` but returns headers only, no body                | No        | Yes    | Yes            |
| `OPTIONS` | Ask which methods the server supports (used in CORS preflight) | No        | Yes    | Yes            |

\* **Safe** means it doesn't change anything on the server.

\*\* **Idempotent** means sending the same request many times has the same effect as sending it once.

### PUT vs PATCH

`PUT` sends the complete new version of the resource, so any field you leave out is wiped or reset. `PATCH` sends only the fields to change.

### PUT vs POST

`PUT` is idempotent (repeating it doesn't create duplicates), while `POST` usually creates a new resource each time it's called.

---

## Port

A port is a number (0-65535) that identifies a specific service or application on a computer, so one machine can run many network services at the same time.

Think of an IP address as a building's street address and the port as the apartment number. The IP address gets traffic to the right machine, and the port gets it to the right program on that machine.

The port number is stored in 16 bits, and 16 bits can represent 2¹⁶ = 65,536 different values. Counting starts at 0, so the values run from 0 to 65,535 (that's 65,536 values total, and the highest one is 65,536 - 1).

Ports 0-1023 are "well-known" and reserved for standard services, while higher numbers are free for custom use.

### Ports for common services

| Port     | Service              |
| -------- | -------------------- |
| 80       | HTTP                 |
| 443      | HTTPS                |
| 22       | SSH                  |
| 25 / 587 | SMTP (email sending) |
| 53       | DNS                  |
| 3306     | MySQL                |
| 5432     | PostgreSQL           |
