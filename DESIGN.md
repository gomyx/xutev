# xutev design notes

These design notes explain why xutev keeps its punycode host report sorted, small and free of runtime dependencies.

Covers punycode host for URLs. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Internationalized domain names are compared in punycode form, so this case is handled explicitly.
