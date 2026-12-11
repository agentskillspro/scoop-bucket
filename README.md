# AgentSkillsPro Scoop bucket

[Scoop](https://scoop.sh) manifests for AgentSkillsPro tools on Windows.

```powershell
scoop bucket add agentskillspro https://github.com/agentskillspro/scoop-bucket
scoop install agentskillspro/serum    # find the right LLM for your domain; gate CI on behavior (AQ)
```

Manifests in `bucket/` are written by each tool's release workflow and pin the
release archive's SHA-256. Upgrade with `scoop update serum`.
