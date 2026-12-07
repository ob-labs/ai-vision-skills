# Delete a native Trace batch

Use this workflow for an explicit request to delete Trace IDs on a compatible
AI Vision deployment. Choose one profile, endpoint, Space UUID and active Agent
UUID. Use the profile's saved SpaceKey with the deletion grant for that Agent.
Keep the key in the profile and out of command arguments and shared output.

## Verify the deployment and stop reporting

Check the installed CLI.

```sh
aiv trace session-ids --help
aiv trace delete --help
```

Confirm compatible builds, opt-in and the key's Agent grant with the operator.
CLI help and ordinary query access establish neither server support nor delete
permission. If a prerequisite is missing, stop and report it. See the
[deployment readiness reference](https://github.com/ob-labs/ai-vision-skills/blob/main/skills/aivision-deploy/reference/operations.md#native-trace-deletion-readiness).

Confirm that reporting for the target Session or Traces has stopped and that
buffered telemetry has reached storage before enumerating or deleting. Obtain
this confirmation from the reporter or operator. A gateway acknowledgement
can precede the storage write. If drain cannot be established, stop.

## Select explicit IDs

If the user provides only a Session ID, use native Session detail to enumerate
candidate IDs. Confirm that the configured native history covers the Session.
Use a new `TRACE_IDS_FILE` path in a private directory outside the repository.
Set `PROFILE`, `SPACE_ID`, `AGENT_UUID` and `SESSION_ID` to the confirmed values.

```sh
aiv trace session-ids --profile "$PROFILE" --space "$SPACE_ID" \
  --agent-uuid "$AGENT_UUID" --out "$TRACE_IDS_FILE" -- "$SESSION_ID"
```

If the Session ID is shared across identities, add `--user-id` with the exact
reported identifier before `--`. A failed or incomplete enumeration stops the
workflow. Review the manifest's `profile`, `endpoint`, `space`, `agentUuid` and
`traceIds`. These are candidates for deletion. The server decides ownership
and eligibility at submission.

If the user supplies IDs directly, prepare a private JSON file containing
`{"traceIds":["<first-trace-id>","<second-trace-id>"]}` with the exact IDs. Use
the confirmed scope for the command. Select 1–1,000 IDs for one submission.
If enumeration returns more, have the user choose the next exact batch. Keep
the manifest scope fields when selecting a subset. Each additional batch
requires its own review and authorization.

## Review, authorize and submit

Present the profile, endpoint, Space UUID, Agent UUID, exact IDs and batch count
to the user and obtain explicit authorization for that batch. Keep the reviewed
file and scope fixed through submission. Use `--yes` only after receiving that
authorization.

```sh
aiv trace delete --profile "$PROFILE" --space "$SPACE_ID" \
  --agent-uuid "$AGENT_UUID" --ids-file "$TRACE_IDS_FILE" --yes
```

For an interactive handoff, the user can omit `--yes` and confirm in the terminal.

- On success, report `submittedCount` and `requestId` if returned.
  `submittedCount` describes what was sent. Missing IDs can succeed without
  a change. A successful response or empty read describes the IDs checked at
  that point and cannot establish that the Session's buffered data has drained.
- On `409 source_busy`, keep the same file and scope. Report `Retry-After` and
  wait for the caller to authorize retrying the same batch after that interval.
  A continuously busy Agent may keep returning this response.
- On `409 trace_not_deletable`, the whole batch was rejected. Report the
  ownership or provenance constraint and stop. Any revised selection needs
  fresh review and authorization.
- For other failures, preserve the HTTP status and request ID when available.
  Report missing support, credentials or grants to the operator. After a
  timeout or `503`, completion may be unknown. Check the scoped result or ask
  the operator to inspect the request before proposing a retry.
