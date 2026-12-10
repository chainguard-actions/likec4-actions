<!-- markdownlint-disable -->

# Hardening Report: likec4--actions/v1.89.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **likec4--actions/v1.89.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

1 fix(es) carried forward from the previous harden were not re-applied: the harden agent left the files they point at as upstream has them. They are listed below, and the iteration notes say why.

## Findings Fixed

### unpinned-uses (severity: high)

action.yml is a Docker action whose runs.image uses a mutable tag instead of a SHA digest: `image: docker://ghcr.io/likec4/actions:v1.89.0`. Pin it to an immutable digest, e.g. `docker://ghcr.io/likec4/actions@sha256:<digest> # v1.89.0`.

Locations:

- `action.yml:41`

## Carried Forward, Not Re-applied

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 0a82a26..9449a43 100644
--- a/action.yml
+++ b/action.yml
@@ -38,7 +38,7 @@ inputs:
 
 runs:
   using: docker
-  image: docker://ghcr.io/likec4/actions:v1.89.0
+  image: docker://ghcr.io/likec4/actions@sha256:e4fbddc7732119810cdc38e376e786735ed8edc358979b31a15534c657b6d115 # v1.89.0
 
 branding:
   icon: image

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image in action.yml to docker://ghcr.io/likec4/actions:v1.89.0@sha256:e4fbddc7732119810cdc38e376e786735ed8edc358979b31a15534c657b6d115. I got the digest from lookup_container_digest, and it is the same one the previous harden used. The docker:// scheme stays, and the v1.89.0 tag stays inside the image reference instead of moving to a comment.

