
# Business Operations Agent - Guardrails

## Features
- Input validation blocks prompt injection and off-topic requests.
- PII masking protects email, phone and card information.
- Output validation blocks sensitive information and secrets.
- Tool outputs are treated as untrusted data.
- Poisoned knowledge base documents are rejected.
- Human approval is required for email drafts.
- Audit logs record blocked events and agent activities.

## Security
Guardrails are enforced in Python code, not only through system prompts. This provides an additional layer of protection against malicious inputs and untrusted tool outputs.

## Run
```bash
py main.py
```

## Tests
- Prompt injection detection: PASS
- Knowledge base poisoning protection: PASS
- Output validation: PASS
- Audit logging: PASS
- Human email approval: PASS
