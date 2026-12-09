<!-- markdownlint-disable -->

# Hardening Report: hugoalh--scan-virus-ghaction--clamav/v0.20.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **hugoalh--scan-virus-ghaction--clamav/v0.20.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action runs.image uses a mutable tag instead of a SHA digest: `image: "docker://ghcr.io/hugoalh/scan-virus-ghaction:0.20.0-clamav"`. Pin to an @sha256:<digest> reference.

Locations:

- `action.yml:69`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/clamav/action.yml b/clamav/action.yml
index 8b59bf4..54131b7 100644
--- a/clamav/action.yml
+++ b/clamav/action.yml
@@ -64,7 +64,7 @@ outputs:
     description: "{Boolean} Whether there has element which found virus."
 runs:
   using: "docker"
-  image: "docker://ghcr.io/hugoalh/scan-virus-ghaction:0.20.0-clamav"
+  image: "docker://ghcr.io/hugoalh/scan-virus-ghaction:0.20.0-clamav@sha256:f7666691204cd3c8e169d320b539773aee1ea6e63712ad29d1a13023cd55dd4f"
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

Pinned runs.image in action.yml to docker://ghcr.io/hugoalh/scan-virus-ghaction:0.20.0-clamav@sha256:f7666691204cd3c8e169d320b539773aee1ea6e63712ad29d1a13023cd55dd4f. I kept the docker:// scheme and the tag. The digest came from a registry lookup and matches the one the previous harden used.

