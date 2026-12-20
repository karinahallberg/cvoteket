# CVoteket checks

This folder documents and contains optional checks intended to help people review application documents. The checks should explain what they inspect and what they cannot conclude.

> **No pass guarantee:** A CVoteket result does not predict whether an employer's ATS or AI-enabled tool will accept, rank, reject, or advance an application.
>
> **Privacy first:** Do not commit real CVs, applications, or personal information. Use only fictional test fixtures. Before publishing or running a check, document whether the file or extracted text leaves the user's device, where outputs are stored, and how logs/artifacts are handled.

## Check categories

- **ATS readability:** **[Describe the specific document and text-extraction checks implemented.]**
- **AI-assisted review:** **[Describe whether any AI feature exists, what it evaluates, and its data handling. If none exists, state “Not implemented.”]**
- **Other:** **[Add categories if needed.]**

## Getting started

1. Review [supported formats](supported-formats.md).
2. Read the relevant check instructions in [`local-checks/`](local-checks/README.md).
3. Use fictional files first and review the result manually.
4. Report issues without attaching real application documents.

## Results and limitations

**[Document result labels, what each means, known limitations, false positives/negatives, and when a manual check is needed.]**

Checks should report observations—not claim to know an employer's private configuration or make hiring decisions.

## Development and tests

Test changes using the fictional fixtures in [`tests/fixtures/`](tests/fixtures/README.md). See **[ADD TEST COMMANDS AND CONTRIBUTING LINK]**.

## Data handling

**[Maintainer: explain processing location, network calls, file/text retention, temporary files, logs, workflow artifacts, and deletion behaviour. Be accurate to the implementation.]**

## Maintenance

- Maintainer: **[ADD ROLE OR PROJECT CONTACT]**
- Last reviewed: **[ADD DATE]**
- Related guidance: **[ADD LINKS]**
