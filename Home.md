Below is a comprehensive README script for a `pbs_quota_monitor` script, including usage of the `-m https.server` option to view the admin dashboard. The content covers deployment, configuration, operation, and dashboard access in detail. Adjust any script/file names to fit your specific repository structure.

***

# PBS Quota Monitor

`pbs_quota_monitor` is a Python script designed to monitor and enforce user core-hour quotas on PBS (Portable Batch System) clusters. The script provides real-time quota tracking, sends user alerts on quota breaches, and offers an admin dashboard available via a local HTTPS server.

***

## Features

- Monitors PBS job queues and user core-hour consumption in real time.
- Configurable per-user or group quotas (e.g., 5000 core-hours).
- Sends automated email notifications to users as they approach or exceed their quota.
- Triggers job termination if over-quota thresholds are breached (configurable).
- Admin dashboard for live monitoring and quota management via HTTPS web interface.

***

## Requirements

- Python 3.7+
- PBS command-line utilities (`qstat`, `pbsnodes`)
- Access to mail relay or SMTP server for sending alerts
- [Optional] SSL certificate for HTTPS server

Recommended Python packages:
- `requests`
- `flask`
- `jinja2`
- `gunicorn`

***

## Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-org/pbs_quota_monitor.git
   cd pbs_quota_monitor
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

***

## Configuration

1. **Edit the configuration file:**
   - Copy `config.example.yaml` to `config.yaml`.
   - Specify user quotas, email templates, SMTP details, and dashboard settings.
   - Example:
     ```yaml
     quotas:
       user1: 5000
       user2: 7500
     smtp:
       host: smtp.example.com
       port: 587
       user: notifier@example.com
       password: 'your-password'
     dashboard:
       ssl_cert: /path/to/cert.pem
       ssl_key: /path/to/key.pem
     ```

2. **Set up environment variables (if needed):**
   - Export SMTP credentials or other secrets as environment variables.

***

## Usage

### Basic Monitoring

Run the script to start monitoring:
```bash
python3 pbs_quota_monitor.py
```

### Email Alerts

The script sends notifications automatically when users approach or exceed their allowed core-hour quota as specified in config.yaml.

### Enforcing Quotas

To enable automatic job termination, update `config.yaml` with `enforce_termination: true`. The script will then terminate jobs that exceed quota limits.

### Admin Dashboard via HTTPS

A web-based dashboard is provided for real-time quota visibility and management.

**Start the dashboard server:**
```bash
python3 -m https.server --certfile /path/to/cert.pem --keyfile /path/to/key.pem --bind 0.0.0.0 --port 8443
```
Or, if using the script’s built-in launcher:
```bash
python3 pbs_quota_monitor.py -m https.server --bind 0.0.0.0 --port 8443 \
  --certfile /path/to/cert.pem --keyfile /path/to/key.pem
```

- By default, the admin dashboard is accessible at:  
  `https://your-server-address:8443/`

> Replace certificate paths and ports as needed.

***

## Example

```bash
python3 pbs_quota_monitor.py -m https.server --bind 0.0.0.0 --port 8443 \
  --certfile /etc/ssl/certs/quota_dashboard.pem \
  --keyfile /etc/ssl/private/quota_dashboard.key
```

***

## Security Notes

- Use strong HTTPS certificates for the dashboard.
- Restrict dashboard access to authorized administrators only (configure authentication).
- Store configuration files and credentials securely.

***

## Troubleshooting

- Ensure PBS utilities are in `$PATH` and accessible by the script.
- Check logs (`monitor.log`) for error details.
- Verify SMTP credentials and mail server connectivity.
- For dashboard issues, confirm SSL certificate paths and permissions.

***

## License

MIT License.

***

## Support

For issues or enhancements, please open a GitHub issue or contact the maintainer.

***

This README provides a detailed, clear overview for deploying and using the `pbs_quota_monitor` script with the HTTPS admin dashboard, following best practices for security, monitoring, and cluster integration.