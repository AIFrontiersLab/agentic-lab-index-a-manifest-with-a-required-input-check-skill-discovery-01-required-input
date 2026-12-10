# Index a manifest with a required input check

An incident agent looks up capabilities in a registry maintained by multiple teams. The next requested operation is to index a manifest.

![Data flow and decision](architecture.png)

Open [the editable Mermaid source](architecture.mmd) to change the diagram.

## Engineering decision

Before you index a manifest, apply this check. Require a nonblank input string. On failure, request missing input.

A fail-closed guard protects the operation, but upstream evidence must arrive before work can proceed.

## How the skill works

Require a nonblank input string. When the check passes, record permission to index a manifest. Otherwise record an instruction to request missing input. The demo stops at that decision.

## Run locally

With Python 3 and the repository checked out, run these from its root.

```sh
python3 demo.py sample.json
python3 -m unittest -v
```

Compare the output with [expected.json](expected.json).

## Failure case

Omit input. The policy selects the recovery action.

## Exercise

Test a value containing only spaces.
