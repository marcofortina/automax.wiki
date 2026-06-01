# External Plugin Signing Policy

External plugin package indexes always include package SHA-256 checksums. Signature enforcement is operator policy and can be checked with:

```bash
AUTOMAX_PLUGIN_INDEX_REQUIRE_SIGNATURE=1 scripts/check-plugin-index-policy.sh dist/automax-plugins-index.json
```

Automax validates index shape and checksum presence while leaving trust decisions to the operator signing toolchain.
