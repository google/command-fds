# Changelog

## 0.3.4

### Improvements

- Fixed `inherited` module to work on MacOS (as well as Linux and Android).
- `init_inherited_fds` will now safely return an error if it is called twice, rather than closing
  file descriptors that have already been taken.

## 0.3.3

### New features

- Added `inherited` module for taking ownership of inherited file descriptors.
