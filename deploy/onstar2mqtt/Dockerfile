# Derived onstar2mqtt image carrying the HolyBitsLLC-patched `onstarjs2`.
#
# Why this exists: upstream `onstar2mqtt` resolves `onstarjs2` from npm.
# onstar2mqtt 2.13.0 ships onstarjs2 2.17.0 (the GM Garage API migration:
# /API-10278/mbff/garage-assets/v1/assets), but upstream 2.17.0 still waits
# 60 s for `input[name="otpCode"]` on GM's "Verify it's you" page and disables
# browser fallback for an unusable token cache. This fork publishes a patched
# build as a GitHub release asset (see ADR-0156 / ADR-0157 in
# HolyBitsLLC/harvester-argo); this image installs that exact artifact over the
# upstream tree.
#
# It is built PRIVATE-side ("publish route B") because HolyBitsLLC/OnStarJS is a
# public fork and a public caller cannot reference a reusable workflow in the
# private harvester-argo repo. See
# harvester-argo/.github/workflows/publish-onstar2mqtt.yaml, which calls
# reusable-kaniko-build.yaml with:
#     source_repository: HolyBitsLLC/OnStarJS
#     dockerfile:        deploy/onstar2mqtt/Dockerfile
#
# Maintenance: bump the base image tag AND its digest, ONSTARJS2_PATCH_URL,
# ONSTARJS2_PATCH_VERSION and ONSTARJS2_PATCH_SHA256 together, then rebuild.
# Nothing else in this file depends on the onstar2mqtt version.

# Base pinned by digest as well as tag: the tag is mutable, the digest is what
# was tested.
FROM ghcr.io/bigthundersr/onstar2mqtt:2.13.0@sha256:e385fabd7b5ebcea43c923544186313373c935de74c69295fe104f7ff8b37274

# Immutable release asset of HolyBitsLLC/OnStarJS, not an npm registry version:
# the patch is ours and npm would resolve the unpatched 2.17.0.
ARG ONSTARJS2_PATCH_URL=https://github.com/HolyBitsLLC/OnStarJS/releases/download/v2.17.0-holybits.1/onstarjs2-2.17.0-holybits.1.tgz
ARG ONSTARJS2_PATCH_VERSION=2.17.0-holybits.1
ARG ONSTARJS2_PATCH_SHA256=a80bd96cd1fb065b2ffe92df8959c13cbeaab3417796ce56f8478a213cbc7b81
# The patched onstarjs2 pins patchright exactly. onstar2mqtt:2.13.0 already
# overrides it to 1.60.2 (as does onstarjs2 2.17.0). Keep this in lockstep with
# the library's package.json so a future base bump cannot silently drift.
ARG PATCHRIGHT_VERSION=1.60.2

USER root

# 1. Fetch the release asset and verify it against the pinned sha256, so a
#    replaced or truncated asset fails the build instead of shipping silently.
# 2. Declare the verified local tarball as the onstarjs2 dependency and align
#    the patchright override.
# 3. Re-resolve ONLY what changed: `npm install --package-lock-only` rewrites
#    the lockfile for the new dependency/override while keeping upstream's pins
#    for everything else, then `npm ci` installs that exact tree.
# 4. Ensure the Chromium build matches patchright 1.60.2 (the 2.13.0 base
#    already provisions it; this keeps the derived image safe if a future base
#    changes its override).
# 5. Put the provenance URL back into package.json, drop the now-stale lockfile
#    and the tarball, and fail the build if the image does not actually carry
#    the patch and the Garage API migration.
RUN set -eux; \
    cd /app; \
    node -e 'const fs=require("fs"),crypto=require("crypto");fetch(process.env.ONSTARJS2_PATCH_URL).then(r=>{if(!r.ok)throw new Error("HTTP "+r.status);return r.arrayBuffer()}).then(b=>{const buf=Buffer.from(b);fs.writeFileSync("/tmp/onstarjs2.tgz",buf);const got=crypto.createHash("sha256").update(buf).digest("hex");console.log("downloaded",buf.length,"bytes sha256",got);if(got!==process.env.ONSTARJS2_PATCH_SHA256){throw new Error("sha256 mismatch: got "+got+" want "+process.env.ONSTARJS2_PATCH_SHA256)}}).catch(e=>{console.error(e.message);process.exit(1)})'; \
    node -e 'const fs=require("fs");const p=JSON.parse(fs.readFileSync("package.json","utf8"));p.dependencies.onstarjs2="/tmp/onstarjs2.tgz";p.overrides=Object.assign({},p.overrides,{patchright:process.env.PATCHRIGHT_VERSION});fs.writeFileSync("package.json",JSON.stringify(p,null,2)+"\n")'; \
    npm install --package-lock-only --no-audit --no-fund --legacy-peer-deps; \
    npm ci --omit=dev --no-audit --no-fund --legacy-peer-deps; \
    npx patchright install chromium --with-deps; \
    node -e 'const fs=require("fs");const p=JSON.parse(fs.readFileSync("package.json","utf8"));p.dependencies.onstarjs2=process.env.ONSTARJS2_PATCH_URL;fs.writeFileSync("package.json",JSON.stringify(p,null,2)+"\n")'; \
    npm cache clean --force; \
    rm -rf /root/.npm /tmp/* /var/tmp/* /var/lib/apt/lists/* /app/package-lock.json; \
    node -e 'const fs=require("fs");const p=require("/app/node_modules/onstarjs2/package.json");if(p.version!==process.env.ONSTARJS2_PATCH_VERSION){console.error("onstarjs2 version mismatch: "+p.version);process.exit(1)}const s=fs.readFileSync(require.resolve("onstarjs2"),"utf8");if(!s.includes("MFA_CODE_FIELD_SELECTORS")){console.error("patched MFA selector list missing from onstarjs2 dist");process.exit(1)}if(!s.includes("garage-assets/v1/assets")){console.error("Garage API endpoint missing from onstarjs2 dist");process.exit(1)}console.log("onstarjs2 "+p.version+" with MFA patch and Garage API migration present")'
