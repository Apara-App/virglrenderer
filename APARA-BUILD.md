# Apara / Neptune — build notes

Fork of `utmapp/virglrenderer` (branch `neptune`, MIT). We carry Apara patches on
`apara/*` branches and pull upstream Neptune updates into `neptune`.

## Why we forked
Forza Horizon 5 (D3D12) deadlocks at world-load / menu hand-off on UTM's Neptune
(virtio-gpu -> Apple D3DMetal) path. The deadlocking code is HERE (MIT, ours to fix):
`src/neptune/npt_queue.c`, `npt_event.c`, `npt_feedback.c` — the host fence/sync worker.
D3DMetal itself is fine (proven by the Wine path running GTA V Enhanced in D3D12), so the
bug is in this open glue, not Apple's closed framework.

## Build deps (macOS, Apple Silicon)
    brew install libepoxy
    python3 -m pip install pyyaml --break-system-packages   # for code generation

## Configure + build (arm64, quick smoke build)
    meson setup build-neptune -Dneptune=true -Dvenus=true
    ninja -C build-neptune
    # -> build-neptune/src/libvirglrenderer.1.dylib  (+ server/virgl_render_server)

## Drop-in into UTM (TODO — for the D3D12 trace)
UTM ships `virglrenderer.1.framework` as a **universal** binary (x86_64 + arm64) with
install-name `@rpath/virglrenderer.1.framework/virglrenderer.1`. The D3D12 render worker
runs the **x86_64** slice under Rosetta to host Apple D3DMetal — so we MUST build universal
to exercise/trace the D3D12 fence path. Next: replicate UTM's universal-framework build
(match their meson flags + lipo the two arches + framework packaging), then swap our build
into `UTM.app` (keep the original backed up) and reproduce with `NPT_DEBUG=FENCE_TRACE`.

## The deadlock locus (npt_queue.c)
Host worker polls a sync_file fd; retires the fence when the GPU signals. Safety valve:
`kMaxTimeouts=10 * kPollTimeoutMs=3000ms` (~30s) "retire as device-lost". Our guest hung
40+ min, so either the D3D12 fence uses a different path than this bailout, or the host
reports a false completion. `NPT_DEBUG(FENCE_TRACE)` + `npt_log()` will show which.

## Universal build (for the D3D12 trace / drop-in)

x86_64 slice is required (the D3D12 render worker runs x86_64 under Rosetta to host D3DMetal).

    # x86_64 libepoxy (cross-built; result runs under Rosetta)
    #   see x64/x86_64-cross.txt ; build libepoxy with --cross-file to x64/prefix
    PKG_CONFIG_PATH=$PWD/x64/prefix/lib/pkgconfig \
      meson setup build-x64 --cross-file x64/x86_64-cross.txt -Dneptune=true -Dvenus=false
    ninja -C build-x64 src/libvirglrenderer.1.dylib
    # arm64 slice: ninja -C build-neptune src/libvirglrenderer.1.dylib
    lipo -create -o virglrenderer.1 build-neptune/src/libvirglrenderer.1.dylib build-x64/src/libvirglrenderer.1.dylib
    install_name_tool -id @rpath/virglrenderer.1.framework/virglrenderer.1 virglrenderer.1

## Instrumentation

`src/neptune/npt_common.c` forces `NPT_DEBUG_FENCE_TRACE` on (UTM builds the QEMU env
explicitly and does not pass `NPT_DEBUG` through, so env-based enable is impossible in stock UTM).

## Hot-swap into stock UTM does NOT work (code-signing)

QEMU runs with the restricted `com.apple.security.hypervisor` entitlement + library
validation, so it refuses any lib not covered by UTM's team signature ("different Team IDs").
Our ad-hoc build is ABI-compatible (it maps; only the signature is rejected) but cannot be
loaded without re-signing the app (which drops the restricted entitlement). **Test/ship via a
from-source, Apara-signed VM host**, not by patching stock UTM.
