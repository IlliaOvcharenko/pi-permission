---
name: pi-permission-project
description: Create or update project-local pi-permission settings in .pi/pi-permission.json. Use when the user asks to set this project's default startup mode, change Bash command approvals, grant read-only file-tool access to a folder, or otherwise change permissions for this project without changing global settings.
---

# Configure this project's pi-permission policy

Work only on `.pi/pi-permission.json` in the Pi session's working directory. If that is not the intended project, ask the user to start Pi in the intended directory. Do not change global config, Pi settings, shipped defaults, or trust records. This skill is guidance, not a permission grant.

## Establish the current policy

1. Confirm the requested effect and mode, and the target path or command when applicable. If the modes are ambiguous, ask; do not silently change a shared group in every mode. For a request to run all Bash commands, offer a narrower command allowlist if that would meet the goal, and explain that broad consent stops command approval prompts, not sandboxing.
2. Read the existing local JSON using the normal file tools. Verify that it is missing before treating it as a new file. Start a new overlay with `"configVersion": 2`. Do not overwrite malformed, legacy, unreadable, or incomplete policy by assuming it is empty. If tools are blocked, ask the user to inspect `/pi-permission status` and help them prepare a manual repair from the relevant policy they provide.
3. For a change to tool or filesystem policy, identify the effective group definitions and mode selections before editing. A `defaultMode`-only change does not require inspecting groups or global config. Ask the user to run `/pi-permission config` or `/pi-permission status` and share relevant fields if needed; the assistant does not run Pi slash commands. Use the raw local config, the installed package's `defaults.json` if available, and the actual global definition when it overrides the defaults. Respect read prompts and denials. Do not assume shipped values when a global overlay is present or unknown, and do not request unrelated prompt text, secrets, or credentials.

## Make the smallest change

- **Groups replace atomically.** Start with the complete effective definition of each group you need to change. Preserve its unrelated tool rules, map order, skills, read/write roots, denies, protected patterns, and Bash sandbox settings. Do not copy diagnostic metadata such as `source` or `base` into JSON. If copying a group defined elsewhere, preserve the resolved targets of its relative filesystem paths: they resolve from the defining config's directory, which changes in a local copy. Use equivalent absolute paths or supported variables (`${home}`, `${agentDir}`, `${project}`, `${scratch}`); do not copy a concrete session scratch path. Permission-map patterns have their own project-relative or absolute matching rules; do not rebase them like filesystem paths.
- **Mode arrays replace.** If a modified group is shared with a mode outside the requested scope, clone it under an unused local name and substitute that name only in the targeted modes' full `permissionGroups` lists. Keep the other group names and mode fields. If all modes using a group are in scope, a same-name local replacement can suffice. Every non-YOLO mode must still select a group with `bash-sandbox.enabled: true`. Do not use YOLO to implement a grant.
- **Deny > ask > allow across groups.** An extra allow group cannot cancel another group's ask or deny. Within a group, a named tool rule replaces its wildcard fallback; the last matching entry in a map wins. Identify blockers explicitly. Do not remove an existing deny or widen a different permission without the user's explicit agreement; if the request and an existing deny conflict, report the conflict and wait.

### Example: “Start new Pi sessions in Build for this project”

Set only the top-level `defaultMode` in `.pi/pi-permission.json`. For a new file:

```json
{
  "configVersion": 2,
  "defaultMode": "build"
}
```

The allowed values are `plan`, `approve`, `build`, and `yolo`. Keep all unrelated fields in an existing file; do not edit `modes`, `cycleOrder`, or permission groups to change the default. The project value overrides the global default, but not a saved session mode or an applicable startup flag or inherited mode. This does not switch the current session's mode. After trust review, tell the user to start a new session and verify the mode with `/pi-permission status`.

Set `yolo` only if the user explicitly requests it as the project default. Explain that sessions using this default run Bash unsandboxed and bypass permission checks without a per-session prompt after project policy approval. Do not suggest YOLO as a substitute for a scoped grant.

### Example: “Let this project run all Bash commands”

Set `tool-parser.bash` to `"allow"` in the affected group definitions where broad consent is intended. For example, if Build selects only `development`, use a complete copy of the effective `development` group with this one field changed, selected only for Build if Plan or Approve should stay unchanged. Where another selected group asks through `tool-parser."*"`, change the named `bash` rule, not the fallback for all tools. Replacing a Bash map with a scalar removes all its command-specific entries; do not erase explicit denies silently. If the user wants exceptions, keep the agreed rules after the `"*": "allow"` fallback and explain that command-pattern denies are not a containment boundary. For narrow grants, use parsed argument patterns such as `"npm test"` (exact) or `"npm test *"` (extra arguments allowed), not raw shell-source patterns.

Keep `bash-sandbox` and filesystem restrictions unchanged. Bash still runs sandboxed in non-YOLO modes; approved commands and scripts can access the network and do more than the initial command line shows.

### Example: “Give this project read-only access to `~/bla-bla`”

Append the literal root `"~/bla-bla"` to `filesystem.readRoots` in each affected group whose external-read rule would block the grant. For a single file, use its literal file path instead. Keep the existing roots and `externalRead` action; do not set `externalRead` to `"allow"` or add a glob. Check for additional `read`, `grep`, `find`, or `ls` tool rules and shared denies; adding a root cannot override them. Do not use Bash to work around a file-tool restriction or open files in the new root to test it before approval.

Do not add the path to any write roots. If the target is already writable under the effective policy, explain that adding a read root does not revoke writes; ask whether the user also wants a `filesystem.denyWrite` entry for that exact subtree in the requested modes. That shared deny also restricts sandboxed Bash writes. Read roots are for built-in file tools, not a Bash read allowlist or a restriction on custom tools.

## Save and hand off for review

- Summarize the exact path, affected modes/groups, permission changes and safeguards left in place. Check that the proposed document is valid JSON and that the layered result preserves unrelated fields and group references. Do not claim runtime validation unless performed.
- Follow the active mode and tool decisions. In the shipped Plan mode, provide a proposed diff or JSON for the user; do not try to write JSON via Bash or another tool. In Approve, list `.pi/pi-permission.json` and the planned changes, ask a standalone approval question, and wait for explicit chat confirmation. In Build, use the normal file tools for the requested edit. If a read or write is denied, do not retry through another tool or switch modes on the user's behalf; provide the proposed change if you have enough information.
- Re-read any existing file immediately before editing and stop if it changed since the proposal. Preserve unrelated fields and pattern order. Prepare the complete change before saving, then apply it in a single file-tool call; changing local policy can block subsequent tools until review.
- Tell the user to grant Pi project trust if needed, run `/pi-permission trust`, and personally review the **Trust project permission policy?** dialog before approving. Then use `/pi-permission status` or `/pi-permission config` to verify the loaded policy and test with a harmless command or disposable in-scope file. Saving the file is not activation. Never approve for the user, modify the trust registry, or bypass a failed reload. If review fails and tools are blocked, the user must repair or remove the candidate policy themselves before reloading.
