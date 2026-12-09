<!-- markdownlint-disable -->

# Hardening Report: hugoalh--scan-virus-ghaction--yara/v0.20.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **hugoalh--scan-virus-ghaction--yara/v0.20.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action runs.image uses a mutable tag instead of a SHA256 digest: `image: "docker://ghcr.io/hugoalh/scan-virus-ghaction:0.20.0-yara"`. Pin it to an immutable digest, e.g. `docker://ghcr.io/hugoalh/scan-virus-ghaction@sha256:<digest> # 0.20.0-yara`.

Locations:

- `action.yml:67`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/yara/action.yml b/yara/action.yml
index d6c0bca..c734802 100644
--- a/yara/action.yml
+++ b/yara/action.yml
@@ -60,7 +60,7 @@ outputs:
     description: "{Boolean} Whether there has element which found virus."
 runs:
   using: "docker"
-  image: "docker://ghcr.io/hugoalh/scan-virus-ghaction:0.20.0-yara"
+  image: "docker://ghcr.io/hugoalh/scan-virus-ghaction:0.20.0-yara@sha256:1a7a2ad2b6cc58a76e0740d679e3ca82cdb82f42a6f9c7b94bc7184e06e15fbb"
 branding:
   icon: "shield"
   color: "red"

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to docker://ghcr.io/hugoalh/scan-virus-ghaction:0.20.0-yara@sha256:1a7a2ad2b6cc58a76e0740d679e3ca82cdb82f42a6f9c7b94bc7184e06e15fbb (digest resolved via registry lookup, matches previous harden), keeping the docker:// scheme and the inline tag.

