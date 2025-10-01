## Lupost

Lupost is a **full-featured email delivery service** by **Octane Wolf**, offering both SMTP relay and HTTP APIs for transactional and bulk email.

### ✨ Features

* **HTTP API**: send emails via JSON payloads
* **SMTP Relay**: drop-in replacement for traditional SMTP services
* **Templates**: Handlebars-powered with layouts and partials
* **Multi-part messages**: HTML + plaintext auto-generated
* **Auth**: Bearer API key for secure usage
* **Structured logging**: JSON logs for observability
* **Dockerized**: ready for cloud deployment

---

## Quick Start

### Prerequisites

* Rust (stable) or Docker
* A valid SMTP provider (or direct delivery setup)
* `.env` file with configuration

### Install & Run

```bash
git clone https://github.com/octanewolf/lupost.git
cd lupost
cp .env.example .env   # edit with your values
cargo run
```

By default, Lupost starts on `127.0.0.1:3000`.

---

## Configuration

All configuration is via environment variables. Example:

```env
# HTTP
API_KEY=super-secret
LISTEN_ADDR=127.0.0.1
LISTEN_PORT=3000

# Mail (SMTP)
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USERNAME=user@example.com
SMTP_PASSWORD=secret
MAIL_FROM=system@example.com
# MAIL_REPLY_TO=support@example.com

# Templates
TEMPLATES_DIR=templates
```

---

## API

### `POST /send`

**Request**

```json
{
  "to": "alice@example.com,bob@example.com",
  "subject": "Welcome!",
  "template": "welcome",
  "vars": {
    "name": "Alice",
    "product": "Lupost",
    "verify_url": "https://example.com/verify?token=123"
  }
}
```

* `to`: single or comma-separated recipients
* `subject`: subject line
* `template`: name of `.hbs` file in `TEMPLATES_DIR`
* `vars`: JSON map injected into template

**Headers**

```http
Authorization: Bearer <API_KEY>
Content-Type: application/json
```

**Responses**

* `200 OK` → `{"status":"ok","id":"<message-id>"}`
* `401 Unauthorized` → missing or invalid API key
* `404 Not Found` → template missing
* `422 Unprocessable Entity` → render error
* `500 Internal Server Error` → SMTP failure

---

## Templates

Place `.hbs` templates in `TEMPLATES_DIR`.
Example:

`templates/base.hbs`

```hbs
<!doctype html>
<html>
  <body>
    <div style="font-family:sans-serif;">
      {{> @partial-block }}
      <footer style="margin-top:2em;font-size:12px;color:#666;">
        Sent by Lupost • Octane Wolf
      </footer>
    </div>
  </body>
</html>
```

`templates/welcome.hbs`

```hbs
{{#> base }}
  <h1>Hi {{name}}, welcome to {{product}}!</h1>
  <p>Click <a href="{{verify_url}}">here</a> to verify your account.</p>
{{/base}}
```

---

## Deployment

### Docker

```bash
docker build -t lupost .
docker run -p 3000:3000 --env-file .env lupost
```

### Kubernetes

Deploy using a Deployment + ConfigMap/Secret for `.env`. Example manifests are in `/deploy` (TODO).

---

## Roadmap

* [ ] Delivery webhooks (opened, clicked, bounced)
* [ ] Bulk sending / campaigns
* [ ] Dashboard & analytics
* [ ] Multi-region relays
* [ ] Attachments API

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.
We welcome PRs for new features, bug fixes, and docs improvements.

---

## License

AGPL-3.0 © 2025 **Octane Wolf**.
Contact us at [octanewolf.com](https://octanewolf.com).
