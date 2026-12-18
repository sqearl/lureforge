# lureforge

Honeypot research: build lures for newly exploited vulnerabilities, watch what
attackers do with them, and turn that behavior into detections and threat
intelligence others can use.

> **Status: placeholder.** Nothing is released here yet. The engine and lures
> are developed privately; rules and reports will be published here as they
> are ready.

## What it does

1. **Lure.** When a vulnerability starts being exploited, build a decoy that
   answers the way the real product does.
2. **Observe.** Record what attackers send and what they try next.
3. **Detect.** Write rules from behavior, which lasts longer than addresses
   and hashes, and test them before sharing.
4. **Report.** Explain what happened, how sure we are and what we could not
   see.

## What will be published here

| Planned | What it is |
|---|---|
| Sigma rules | Behavior detections, mapped to MITRE ATT&CK |
| Suricata rules | Network signatures for the exploits we see |
| Reports | What was attacked, by which methods, with confidence stated |
| Indicator feed | Indicators with a confidence level and an expiry date |

Each rule will say how it was tested, and on how much benign data.

## Ground rules

- **No harm to third parties.** Decoys are locked down so they can't be used
  to attack anyone else.
- **No exploits.** We don't write or publish working exploit code.
- **No stolen credentials.** Credentials seen in attacks are never used, and
  never published raw.
- **No naming private people.** Reports cover malware, tools and
  infrastructure.
- **A person decides.** Nothing is published without human review.

## What won't be published

Where the decoys run, what they currently imitate, and how to recognize them.
Please don't post suspected sensor addresses in issues.

## Contact

Use GitHub issues for questions and ideas. For anything sensitive, see
[SECURITY.md](SECURITY.md).

## License

[Apache License 2.0](LICENSE), unless a file says otherwise.
