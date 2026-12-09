<!-- markdownlint-disable -->

# Hardening Report: hugoalh--scan-virus-ghaction--clamav/v0.20.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **hugoalh--scan-virus-ghaction--clamav/v0.20.1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag, not an immutable SHA digest: `image: "docker://ghcr.io/hugoalh/scan-virus-ghaction:0.20.1-clamav"`. If that tag is moved to a different image, every caller of this action runs the new image. Pin it to a digest instead (e.g. ghcr.io/hugoalh/scan-virus-ghaction@sha256:<digest> # 0.20.1-clamav).

Locations:

- `action.yml:67`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/clamav/action.yml b/clamav/action.yml
index bdb4a27..f0b006d 100644
--- a/clamav/action.yml
+++ b/clamav/action.yml
@@ -64,7 +64,7 @@ outputs:
     description: "{Boolean} Whether there has element which found virus."
 runs:
   using: "docker"
-  image: "docker://ghcr.io/hugoalh/scan-virus-ghaction:0.20.1-clamav"
+  image: "docker://ghcr.io/hugoalh/scan-virus-ghaction:0.20.1-clamav@sha256:806278ed1a2829743c4b9d92f29bdd49e384ab3cdc6bf19caea19b1390d4c085"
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

Pinned runs.image to docker://ghcr.io/hugoalh/scan-virus-ghaction:0.20.1-clamav@sha256:806278ed1a2829743c4b9d92f29bdd49e384ab3cdc6bf19caea19b1390d4c085 (digest resolved via registry), keeping docker:// scheme and inline tag; matches the previous harden.

