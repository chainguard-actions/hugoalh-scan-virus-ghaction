<!-- markdownlint-disable -->

# Hardening Report: hugoalh--scan-virus-ghaction/v0.20.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **hugoalh--scan-virus-ghaction/v0.20.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action's runs.image uses a mutable tag instead of a SHA digest: `image: "docker://ghcr.io/hugoalh/scan-virus-ghaction:0.20.0"`. Pin it to an @sha256:<digest> reference.

Locations:

- `action.yml:85`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index cc13d0a..9069f9d 100644
--- a/action.yml
+++ b/action.yml
@@ -82,7 +82,7 @@ outputs:
     description: "{Boolean} Whether there has element which found virus."
 runs:
   using: "docker"
-  image: "docker://ghcr.io/hugoalh/scan-virus-ghaction:0.20.0"
+  image: "docker://ghcr.io/hugoalh/scan-virus-ghaction:0.20.0@sha256:7b2bd918832c4a1696985de9017bd1a2ef15bce46a5450b989dc20ecf94f3150"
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

Pinned runs.image to docker://ghcr.io/hugoalh/scan-virus-ghaction:0.20.0@sha256:7b2bd918832c4a1696985de9017bd1a2ef15bce46a5450b989dc20ecf94f3150 (digest resolved via registry lookup; matches the previous harden). The docker:// scheme and tag are kept.

