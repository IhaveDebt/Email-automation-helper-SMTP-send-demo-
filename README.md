#!/usr/bin/env python3
"""
Email automation helper — sends templated emails via SMTP.
Configure environment or edit SMTP_* constants for testing.
Run: python3 src/email_automation_cli.py
"""
import smtplib
from email.message import EmailMessage
import os

SMTP_HOST = os.environ.get("SMTP_HOST", "localhost")
SMTP_PORT = int(os.environ.get("SMTP_PORT", "1025"))  # default demo port
FROM = "noreply@example.com"

def send_email(to_addr: str, subject: str, body: str):
    msg = EmailMessage()
    msg["From"] = FROM
    msg["To"] = to_addr
    msg["Subject"] = subject
    msg.set_content(body)
    with smtplib.SMTP(SMTP_HOST, SMTP_PORT) as s:
        s.send_message(msg)
    print(f"Sent to {to_addr}")

def demo():
    # For local testing run: `python -m smtpd -c DebuggingServer -n localhost:1025`
    send_email("user@example.com", "Hello from automation", "This is a templated email.")

if __name__ == "__main__":
    demo()
