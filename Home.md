# DORAi

DORAi keeps a financial entity's DORA Register of Information in step with its real cloud.
The firm hosts the DORAi server itself. Staff connect from the desktop or Android app through an
invite link from their administrator.

What it does:
- Scans the cloud (Azure, AWS) and reads Terraform plans before they are applied.
- Compares what runs against the register with fixed rules and reports findings
  (new provider, data outside the EU/EEA, critical function affected, new service type, untagged resource).
- Uses AI to classify resources, suggest business functions and explain findings, always with a citation
  from the regulation. A person accepts or rejects every suggestion.
- Validates the register and exports it (EBA CSV) plus a PDF report.
- `dorai check plan.json --register register.json` runs the same rules in CI and fails the build on High findings; the GitHub Action posts them as a pull request comment ([docs/ci-check.md](https://github.com/IgnjatRadojicic/DORAi/blob/main/docs/ci-check.md)).

## Pages

- [Architecture](Architecture)
- [How the RoI is generated](RoI-generation)
- [FAQ](FAQ)
- [Deployment](Deployment)
- [Decisions](Decisions)
- [Contributing](Contributing)
- [Security](Security)

Source code, build and run instructions: [the repository](https://github.com/IgnjatRadojicic/DORAi).
