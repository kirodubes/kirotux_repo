# Changelog

## 2027.01.02

### Publishing takes a lock

**What Changed.** Packages are now built side by side, so `up.sh` waits until no package is being copied in and no other publish is running.

**Technical Details.** `lock_repo()` takes `~/.cache/kiro-build/repo-<name>.lock` alone; the builds take the same lock shared while they copy.

**Files Modified.** `up.sh`

## 2026.12.26

### What Changed
- `kirotux-wallpapers` moved to nemesis_repo, which every Kiro and KiroTux install has. The seasonal wallpaper packages stay here.

### Technical Details
- Same 26.11-01 package and signature. Installed systems keep it and get later versions from nemesis_repo.

### Files Modified
- `x86_64/`, `CHANGELOG.md`

## 2026.12.25

### What Changed
- New packages for KiroTux MATE: `kirotux-mate` (look and defaults) and `brisk-menu` 0.6.2-2, the menu for MATE with a fix for a crash at a
  new user's first login.

- `kirotux-mate` 26.12-02: the dock steps aside for windows, and Caja's file area is readable with every theme.
### Technical Details
- `brisk-menu` is upstream's 0.6.2 plus one patch that cancels a scheduled menu load when its window goes away. This repo comes before chaotic-aur
  in pacman.conf, so KiroTux systems get this build.

### Files Modified
- `x86_64/`, `CHANGELOG.md`

## 2026.12.19

### What Changed
- `up.sh` keeps the repo at one commit on every publish: it replaces the history with a single snapshot of the
  current tree, force-pushes it and garbage-collects `.git`. Package binaries no longer pile up in the history
  (504M `.git` for 13 packages). No `git pull` at the start: this machine is the only writer.

### Technical Details
- Same up.sh as `~/KIRO/kiro_repo` (tested there first): `checkout --orphan __snapshot` + commit + `branch -M` +
  `push --force -u`, then `reflog expire --expire=now --all` and `gc --prune=now`; a clean tree that is already the
  one commit on origin is skipped. `repo.sh` is unchanged.

### Files Modified
- `up.sh`

## 2026.10.08

### What Changed
- Removed `kiro-sddm-simplicity-hyprland-26.07-1` (+ `.sig`) from `x86_64/`. The package is renamed to
  `kirotux-sddm-simplicity-hyprland`, and its next build lands here under the new name.

### Technical Details
- `repo.sh` rebuilds the database from the files present, so deleting the package file is enough to drop the old name.
  The new package `replaces` the old one, so installed systems switch over on `pacman -Syu`.

### Files Modified
- `x86_64/kiro-sddm-simplicity-hyprland-26.07-1-any.pkg.tar.zst` (+ `.sig`) removed

## 2026.10.04

### What Changed
- New repository for the packages that stay installed on Kirotux systems (first: `kirotux-thunar`,
  `kirotux-sddm-simplicity-hyprland`). Until now they only lived in a local folder used at ISO build time, so
  installed systems never received updates for them.

- First packages: `kirotux-thunar` 26.10-2 and `kirotux-sddm-simplicity-hyprland` 26.07-1, moved here with their
  existing Kiro-key signatures from the local `kirotux-repo` folder (and removed from its database).

### Technical Details
- Same setup as `kiro_repo`: GitHub Pages, packages detach-signed with the Kiro key, unsigned database
  (`SigLevel = Required DatabaseOptional`). `repo.sh` and `up.sh` copied from `kiro_repo` with the database
  renamed to `kirotux_repo`; `repo.sh` exits cleanly when `x86_64/` has no packages yet. `setup.sh` unchanged
  (it picks the kirodubes identity from the `/KIRO…` path).

### Files Modified
- `repo.sh`, `up.sh`, `setup.sh`, `README.md`, `CHANGELOG.md`, `CLAUDE.md`, `LICENSE`, `.gitignore`, `.nojekyll`
