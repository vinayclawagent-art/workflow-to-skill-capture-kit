# Workflow Skill Capture Checklist

Source: [[Codex Record and Replay as Workflow-to-Skill Capture]]  
Package: [[Workflow-to-Skill Capture Kit]]  
Status: template-ready; evidence pending.

## What this demonstrates
A fillable packet for recording one recurring workflow, inspecting the generated Codex skill, and deciding whether to promote it into a team/Hermes runbook.

## 1. Input
- Source task / incident / workflow:
- Owner:
- System touched:
- Safe sandbox or rollback path:

## 2. Roles / steps
| Step | Agent or human role | Required evidence | Stop / escalate rule |
|---|---|---|---|
| 1 | Intake | Link to source request and success definition | Stop if goal is ambiguous |
| 2 | Reproduce / record | Screenshot, trace, replay, or transcript | Escalate if private data is required |
| 3 | Draft artifact | Checklist, patch, skill, or response | Stop if no concrete artifact emerges |
| 4 | Verify | Command output, user-visible result, or reviewer signoff | Iterate once, then hand off |
| 5 | Package | README update and source link | Do not claim validation without proof |

## 3. Evidence slots
- Run log:
- Screenshots / links:
- Diff / generated skill:
- Human approval:
- Failure notes:

## 4. Decision
- [ ] Promote / reuse
- [ ] Pilot again
- [ ] Hold as reference
- [ ] Retire

## Next iteration
Run the checklist on one low-risk admin workflow and attach the generated skill diff plus rollback notes.
