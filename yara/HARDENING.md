<!-- markdownlint-disable -->

# Hardening Report: hugoalh--scan-virus-ghaction--yara/v0.20.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **hugoalh--scan-virus-ghaction--yara/v0.20.1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action runs.image uses a mutable tag instead of a SHA digest: `image: "docker://ghcr.io/hugoalh/scan-virus-ghaction:0.20.1-yara"`. Pin to @sha256:<digest>.

Locations:

- `action.yml:64`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/yara/action.yml b/yara/action.yml
index 1158c5b..5059bb1 100644
--- a/yara/action.yml
+++ b/yara/action.yml
@@ -60,7 +60,7 @@ outputs:
     description: "{Boolean} Whether there has element which found virus."
 runs:
   using: "docker"
-  image: "docker://ghcr.io/hugoalh/scan-virus-ghaction:0.20.1-yara"
+  image: "docker://ghcr.io/hugoalh/scan-virus-ghaction:0.20.1-yara@sha256:a8a55550d7acc35fec6cb9c51219efed57292d8f18662fd8930bf77f81ecc8c9"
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

Pinned runs.image to docker://ghcr.io/hugoalh/scan-virus-ghaction:0.20.1-yara@sha256:a8a55550d7acc35fec6cb9c51219efed57292d8f18662fd8930bf77f81ecc8c9 (digest resolved via registry, matches prior harden), keeping docker:// scheme and tag inline.

