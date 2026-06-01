# External plugin index

Automax external plugin packages can be collected into a deterministic repository index with:

```bash
automax plugins index dist/company-plugins.zip --output dist/automax-plugins-index.json
```

The generated document uses the `automax-external-plugin-index-v1` schema and records, for each package:

- package name;
- absolute package path;
- package size;
- package SHA-256;
- declared Automax compatibility;
- exported plugin names.

The index command verifies each package before adding it to the index and fails when two packages export the same plugin name. This keeps shared plugin repositories explicit and prevents ambiguous plugin resolution.

Typical flow:

```bash
automax plugins package ./plugins --output dist/company-plugins.zip
automax plugins verify-package dist/company-plugins.zip
automax plugins index dist/company-plugins.zip --output dist/automax-plugins-index.json
```

Use the index as a publishable inventory for controlled plugin repositories. Keep package retention and signing policies outside the index so the JSON stays deterministic and easy to verify.
