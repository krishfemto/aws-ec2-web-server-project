# EC2 Apache health-check runbook

Scope: Amazon Linux 2023 with Apache httpd, as documented in this project. Commands below are read-only diagnostics; they do not restart services, change security groups or delete AWS resources.

## 1. Verify the instance

In the AWS console, confirm the intended instance is running and both EC2 status checks pass. Verify its current public address from the console rather than assuming an old screenshot is still accurate.

## 2. Inspect the server over an authorized SSH connection

```sh
cat /etc/os-release
systemctl is-active httpd
systemctl status httpd --no-pager
sudo httpd -t
curl -I --max-time 5 http://127.0.0.1/
sudo ss -ltnp
df -h
free -m
```

Expected: Apache is active, its configuration syntax is valid, localhost returns an HTTP response, and the expected port is listening.

## 3. Investigate failures

```sh
sudo journalctl -u httpd --since "30 minutes ago" --no-pager
sudo tail -n 50 /var/log/httpd/error_log
```

- Local HTTP works but external access fails: inspect the instance security group, public address, route and network ACL in the console.
- Local HTTP fails: check Apache service status, listening ports and its logs.
- SSH fails: verify the instance address, key and authorized source IP without opening SSH broadly.
- Disk is nearly full: investigate usage before making changes.

Do not publish raw logs containing private data or credentials.

## 4. Record evidence

Record the date, instance state, Apache status, localhost HTTP status and relevant sanitized log messages. Confirm what was actually observed; screenshots from a past deployment are not proof of current uptime.

No checks in this runbook have been executed against the deployed instance as part of writing it.
