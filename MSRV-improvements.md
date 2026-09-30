This page lists improvements that can be made by bumping baseview's MSRV version.

At the time of this page's last edit, baseview's MSRV version is Rust 1.82 (released 2024-10-17)

# 1.88

* Allows to update `libloading` to version 0.9 ([Changelog](https://docs.rs/libloading/latest/libloading/changelog/r0_9_0/index.html))
  * Has neater (and potentially faster) symbol lookups by directly accepting `&CStr`s. 
  * By extension, allows to update `x11rb` to version 0.14 ([Changelog](https://github.com/psychon/x11rb/blob/master/doc/changelog.md#version-0140-2026-07-16))

# 1.89

* `NonNull::from_ref` / `NonNull::from_mut`

# 1.95

* Allows to update `windows-core` to version 0.100 ([Changelog](https://github.com/microsoft/windows-rs/issues/4867))