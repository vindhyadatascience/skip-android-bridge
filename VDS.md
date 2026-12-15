# VDS fork notes: skip-android-bridge

## vds/0.7.5 (upstream 0.7.5 merged into vds/0.7.4 @ 4b9cc97, 0.7.4-vds.3)

Upstream 0.7.5 (01ffa7e, e9b1e92): imports `jni` so `AndroidAssetManager.init(env:peer:)` resolves on nightly toolchains (#46/#47), and CI changes. `Package.swift` is unchanged, so sibling requirements are the same as 0.7.4.
The merge was clean (no conflicts).

### Carried patches (all kept; none dropped)
- 575432f Expose bounded Android asset streams through the registered manager (AssetInputStream.swift, AssetURLProtocol.swift): bounded-memory asset reads.
- b671af7 Preserve full-width native integer interpolation over JNI (AndroidStringInterpolation).
- 5bfe1a4 Inherit Android Foundation unavailable Sendable conformance on Swift 6.4.
- 178b13f Use the current validating C-string initializer for Android timezone bootstrap (Swift 6.4).

Upstream's `import jni` line in AssetURLProtocol.swift merged alongside our edits to that file without conflict.

### Dropped
None.
