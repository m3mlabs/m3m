# When a mem may be stale

A mem may be stale once the content it rests on has changed. See every mem that m3m has flagged:

```sh
m3m drift --all
```

Say a spreadsheet's purge schedule follows the 30 days in your policy, and a mem records that. Then someone changes the schedule to 60:

```text
[1] schedule.xlsx#Config!A2:B2 drifted (proposed)
  Purges after 30 days, because the policy says so. If
  the policy changes, change B2 before the next purge.
  diff (cells)
  @@ -2,1 +2,1 @@
  -Retention days	30
  +Retention days	60
  policy.docx
    m-091798 ¶3-5 token=c7368701.9eeb9bcb.3acbfd7c
```

Read both sides before you decide. If the policy still says 30, the schedule is wrong: put it back, and the flag clears. Otherwise:

- **Keep** the mem if its reason still holds, such as when only a label was reworded.
- **Restate** it if the reason changed, such as when the policy says 60 too.
- **Retire** it if the two no longer depend on each other.

Tell your agent which, or do it yourself with the identifier and token from the report:

```sh
# Keep
m3m update <id> --expect <token> --keep-reason

# Restate
m3m update <id> --expect <token> --reason "<reason>"

# Retire
m3m retire <id> --expect <token>
```

If it rests on someone else's decision, leave it flagged until they answer.
