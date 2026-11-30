# IAM Policy Security Review Agent

A Python project for reviewing AWS IAM policies using the Groq API. It checks for broad permissions, public principals and potentially dangerous actions, and suggests changes to policies classified as weak.

## How it works

- An action classifier categorizes IAM actions.
- The main agent uses tools to inspect policy statements and suggest remediation.
- A separate verifier checks the verdict.

## Running the project

The original code was written for Google Colab. It requires the `groq` package and a Groq API key. Run the code in Colab and provide your own key. Model availability may change.

The script includes ten sample policies. This is an experimental review tool, not a replacement for a production IAM security audit.
