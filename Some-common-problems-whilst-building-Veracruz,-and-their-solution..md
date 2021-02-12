An unordered list of common issues and their solutions (More to be added).

### Error SGX_ERROR_NO_DEVICE

Make sure you have the SGX driver installed. Note that this may break of your kernel is updated. See the [What to do when your kernel version changes](https://github.com/veracruz-project/veracruz/blob/main/BUILD_INSTRUCTIONS.markdown#what-to-do-when-your-kernel-version-changes) section in the BUILD_INSTRUCTIONS.md

### value-bag `match` is not allowed in a `const`

If you get this error message during compilation:

```
error[E0658]: `match` is not allowed in a `const`
```

This is currently happening due to a mismatch of nightly vs stable rust and crate dependencies. I can currently work around this by using Cargo.lock files from a previous version of Veracruz, but that's not really a solution for anyone else. See https://github.com/veracruz-project/veracruz/issues/60 for fixing this.