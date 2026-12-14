# Learnings

Format: the workflow skill's section Learnings (https://github.com/anovio/ai-config/blob/main/claude/skills/workflow/SKILL.md#learnings).

### After a cert-manager rollout, read the controller log from T + 2 minutes, because the first seconds after a restart carry a known error line that is no failure
- Why: on 2026-11-27, during the five-step cert-manager upgrade v1.16.3 → v1.21.3 on tenant-02, the new controller container logged `"re-queuing item due to error processing" err="ACME client for issuer not initialised/available"` within 30 seconds of its start (T) in steps 1, 3 and 4 (T + 21 s, T + 27 s, T + 19 s), while the ClusterIssuer stayed Ready and no Certificate was reissued; the line was first seen at the controller restart of 2026-11-13 (https://github.com/42aei/kubecrate/issues/42#issuecomment-7212139342).
- Evidence: https://github.com/42aei/kubecrate-tenant-02/issues/54#issuecomment-7215443150
- Applies when: a Lead checks a cert-manager chart change after it reaches a consumer cluster. Take T from the controller container's `startedAt`, and at T + 17 minutes read `kubectl -n core-cert-manager logs deploy/cert-manager --since=15m` for error lines (`"level":"error"` or ` E<mmdd> `), naming the start-up lines of `--since=20m` apart.
- Added: 2026-11-27
- Revalidate by: 2027-02-25

### Tie a NetBird routing peer to its cluster by running `netbird status` inside its pod, because every consumer's NetworkRouter `apps` gives peers the same `networkrouter-apps-*` name prefix
- Why: on 2026-12-12 the investigation of relayed routing peers started from the bedrock peer `networkrouter-apps-8699df7b6b-85gkf` as if it were tenant-02's; tenant-02's pods are `networkrouter-apps-84798685dc-*`, and the `8699df7b6b` peers belong to the hub, which is where bedrock's packet loss actually was.
- Evidence: https://github.com/42aei/kubecrate/issues/65#issuecomment-7660771723
- Applies when: an agent reads `netbird status -d` on a gateway or client and draws a conclusion about one cluster's routing peers. List that cluster's pods (`kubectl get pods -n core-netbird-operator -l app.kubernetes.io/name=networkrouter`) and match peers by the FQDN or NetBird IP that `netbird status` prints inside each pod, not by name prefix.
- Added: 2026-12-14
- Revalidate by: 2027-03-14
