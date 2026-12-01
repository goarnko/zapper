# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Status

Milestones 1–8 are done: download → parse → browse → play, settings, search, favorites, recently-watched, a Now/Next guide from XMLTV, channel logos, light/dark themes, a settings window, an app icon, and multiple playlist providers with merging.

A `BrowserPlayer` backend and a "Web channels" playlist are how the Atresmedia and Mediaset channels appear.

Much of Milestone 6 was already delivered incrementally — the VLC and mpv backends, selection in the settings window, and `is_available` detection all predate it. What it added was **resolution** (`player.resolve`), a per-channel *Play with…* menu, and `--players`.

**Not** done: Pluto TV is not bundled as a named provider (Milestone 5) — addable by URL, but no built-in entry. Milestone 7's "automatic updates" ships as a **check only** (`updates.py`): it reports a newer release, it does not download or replace anything, because a `.deb` updates through apt and an AppImage by replacing the file.

A **Windows `.exe`** exists as an experiment: built by hand on a GitHub runner (`windows.yml`), tested in a Windows 11 VM, not part of releases. See *Packaging → Windows*.

Note the git repo is named `zapper` but the project is **ZapTV** (`zaptv`) — the rename happened after the repo was created.

## Documents

Three specs, and they do not fully agree — `STACK.md` and `ROADMAP.md` are newer and win:

- `SPEC.md` — product spec: UX, features, non-goals, philosophy. (Originally `zapper.md`.)
- `STACK.md` — authoritative technology decisions and repository layout.
- `ROADMAP.md` — 8 milestones. Note it renumbers `SPEC.md`'s v0.1–v1.0 scheme; use milestones.

## Commands

```bash
PYTHONPATH=src python3 -m zaptv                    # run the GUI
PYTHONPATH=src python3 -m zaptv --list             # channels as TSV (no GUI needed)
PYTHONPATH=src python3 -m zaptv --search malaga    # same, filtered
PYTHONPATH=src python3 -m zaptv --now              # Now/Next per channel
PYTHONPATH=src python3 -m zaptv --providers        # configured playlist sources
PYTHONPATH=src python3 -m zaptv --players          # which player backends are installed
PYTHONPATH=src python3 -m zaptv --player mpv       # override the configured player

packaging/build-deb.sh                             # -> dist/zaptv_<v>_all.deb
packaging/build-appimage.sh                        # -> dist/ZapTV-<v>-x86_64.AppImage
packaging/install-user.sh [--uninstall]            # rootless install from a checkout
gh workflow run windows.yml                        # Windows ZapTV.exe, as a run artifact
python3 -m pytest tests -q                         # tests
python3 -m ruff check src tests                    # lint
python3 -m mypy                                    # type check (config in pyproject)
```

`--list`/`--search` exercise the download, parse and filter paths without a display or Tkinter — use them to verify changes there. The leading `*` column marks favorites.

Installed (`pip install -e .`) the entry point is `zaptv`.

## Architectural constraints

These come from `SPEC.md`/`STACK.md`; don't relitigate them without the user asking.

- **Near-zero runtime dependencies.** M3U parsing is hand-rolled, EPG uses stdlib `gzip` + `xml.etree.ElementTree`, networking is `urllib.request` (not requests/curl/wget), storage is plain JSON. **Pillow is the one deliberate exception**, agreed for Milestone 4: nearly every channel logo is JPEG and Tk's `PhotoImage` reads only PNG/GIF, so there is no stdlib path to logos. Don't add a second dependency without asking. Dev tooling (pytest/ruff/mypy) doesn't count.
- **No video playback in-process, ever.** Players live behind the `Player` ABC in `player.py`; a new backend is a new subclass plus a `PLAYERS` entry. `VLCPlayer` is the default, `MPVPlayer` exists for Milestone 6, `BrowserPlayer` handles channels whose "stream" is a web page. `PLAYERS` is every backend; `SELECTABLE` is the subset a user may pick as their default — the browser is chosen per channel only.
- **Which browser web channels open in** is `Settings.browser`, a desktop-file id (`opera_opera.desktop`); empty means the desktop default via `xdg-open`. `browsers.py` finds browsers from `.desktop` entries in the XDG application dirs, not from a list of executable names — on this machine Firefox and Opera are both snaps, and a desktop session's `PATH` need not include `/snap/bin`. An entry must have the `WebBrowser` category **and** an `http(s)` handler: media players claim stream schemes, so the MIME check alone would list VLC. `ChannelBrowser._backend` builds `BrowserPlayer(config.browser)` at play time, so a settings change applies to the next channel; a choice that has since been uninstalled falls back to the default and shows as disabled in settings. `--players` lists the browsers it finds.
- **`get_player` vs `resolve`.** `get_player(name)` guards only against an unknown *name*; a configured player that has since been uninstalled would still be returned and fail the moment the user pressed Enter. `resolve(name)` substitutes an installed backend at startup and the UI reports the substitution in the status bar. Use `resolve` for the default player, `get_player` when the caller has already decided (a channel's own `player`, a *Play with…* entry). `resolve` never substitutes the browser, since it is not in `SELECTABLE`.
- **Never work around DRM or extract protected streams.** Where a broadcaster publishes no open stream, ZapTV opens the official live page in a browser. That is the whole approach; scraping session-bound stream URLs is both out of bounds and unmaintainable.
- **Channels are never hardcoded or shipped.** Playlists are always downloaded (or read from a user's file) at runtime.
- **The built-in TDTChannels provider can be disabled but never deleted.** Removing it by accident would leave a new user with an empty app and no route back; `ProviderList.load` re-inserts it if a config file lacks it.
- **Not a media center.** No library, movies, series, music, PVR, torrents, streaming server, accounts, or cloud sync. `ROADMAP.md` lists these as explicitly out of scope.

## UI conventions

`ui.py` holds only widget wiring; matching and ordering live in `search.py` so they can be tested without a display.

The list is a **`ttk.Treeview`**, not a `Listbox` — only Treeview supports a per-row image, which channel logos need. Section headers are Treeview rows *absent from `_rows`*, which is exactly what makes them unselectable: `selected()` returns `None` for them. Channels are **children** of their section, which is what makes sections collapsible; headers stay out of `_rows` either way.

### Collapsible sections

Groups (and Favorites/Recent) expand and collapse, and the collapsed set persists in `Settings.collapsed_groups`. Everything here exists to stop a redraw quietly undoing what the user chose:

- **`_rebuilding` guards persistence.** `_refresh` sets `open` as it inserts, and `Treeview.see` opens a row's ancestors to reveal a selection — both fire the same `<<TreeviewOpen>>`/`<<TreeviewClose>>` a user click does. Persisting those would let any keystroke wipe the collapsed set.
- **`_restore_selection` only targets *visible* rows**, for the same reason: `see()` on a row inside a collapsed section would re-expand it.
- **A filter forces every section open** and deliberately does *not* record that. Searching and being shown a screen of collapsed headers, matches hidden inside, reads as a broken search. Clearing the filter restores the user's state.
- **Collapsing moves the selection out of the closed section**, otherwise Enter would play a channel that is no longer on screen. With everything collapsed it clears the selection instead — better than a hidden channel that Enter still plays.
- **Missing key means expanded**, so an older `settings.json` opens exactly as before. `Settings.load` drops `collapsed_groups` unless it is a list of strings: a bare string would iterate as characters and "collapse" groups named `A`, `n`, `d`… It is the one field whose wrong type fails quietly rather than loudly.

- The list is rebuilt from scratch on every keystroke, favorite toggle, and play. `_refresh` therefore saves and restores the selection (by `(name, group)`, so it survives a background refresh replacing every `Channel`); without that, favoriting throws the user back to the top of ~471 channels.
- **`see()` on an unmapped widget scrolls its target to the very top**, hiding the section header above it — the list then looks unlabelled at startup. `_restore_selection` uses `yview_moveto(0)` when nothing carried over (startup, or a search that dropped the selection) and only calls `see()` when genuinely restoring a selection, by which point the widget is mapped. `after_idle` does *not* fix this: idle callbacks run before the window is mapped.
- A favorited channel appears **twice** — once under `★ FAVORITES`, once in its group. `_restore_selection` scans `_row_order` in reverse so selection lands on the group copy, keeping neighbours in view.
- Something is always selected, so Enter plays straight after typing a search without an arrow key in between.
- Search is accent-insensitive in both directions (`malaga` ↔ `Málaga`) because Spanish channel names are full of accents users don't type. Tokens are ANDed.
- **Logo URLs are shared between channels** — one Facebook logo covers 16 regional channels, and 471 channels resolve to 360 distinct logos. `_tick_logos` therefore tests whether *the row* already has an image, never whether the URL is in `_images`; keying off the image cache fills only the first row of each shared group and silently leaves the rest blank.
- Tk images must be built on the main thread and kept referenced (`_images`), or they are garbage collected straight off the rows. `LogoStore` workers only write files; the UI collects them via `drain()`.
- **The *Play with…* menu is posted on `<ButtonRelease-3>`, keeps its grab, and must never have `borderwidth=0`.** All three guard one bug: `tk_popup` puts the menu's top-left corner on the pointer, so with no border `index @0,0` is entry 0, Tk's `<Enter>` handler activates it, and the release of the very click that opened the menu hits `bind Menu <ButtonRelease>` and plays the channel with VLC. Posting on the release leaves no such release to deliver; a flat one-pixel border (invisible — drawn in the menu's own background) keeps the pointer out of entry 0. Releasing the grab, as the Tkinter docs' `finally: grab_release()` idiom does, is only right where `tk_popup` blocks until the menu closes; on X11 it leaves a menu an outside click cannot close (measured: stuck 4 times out of 4). Tk hands the grab back itself on unpost.

  This is where a screenshot cannot help: the menu is a separate override-redirect X window, so `xwd -id <app>` never contains it, and `xwd` on the menu itself fails `BadMatch` under XWayland. `xwininfo -root -tree | grep '"!menu"'` shows whether it is posted and where. Driving it needs real pointer events — there is no `xdotool` here, but `libXtst` takes `XTestFakeMotionEvent`/`XTestFakeButtonEvent` through `ctypes`. Verify against a window that has been `focus_force`ed: XTEST key events go to whatever holds focus, so testing an unfocused window makes Escape look broken and a stale grab-holding menu swallows later clicks. Both misled this investigation before the controlled run corrected it.

  **Never assert menu dismissal by generating `<Escape>`.** Tk delivers a synthetic key to whatever holds *focus*, and a bare X server has no window manager to give anything focus, so under Xvfb the event never reaches the menu, no binding fires, and a perfectly healthy menu reads as stuck — two red CI runs went that way. `tk focus` is `''` there and `.` on a real desktop; `Priv(popup)` still names the menu and `unpost()` works fine. Call `root.tk.call("tk::MenuEscape", menu)` instead: it needs no focus and behaves identically on Xvfb and a real desktop. `focus_force()` does not rescue the key — it moves focus to the toplevel, so the menu stops receiving it on *both*.

Theming lives in `theme.py`. ttk ignores widget-level colour options, so the Treeview and the settings dialog need configured *styles* (`style_dialog`), and the `clam` theme is used because the default Linux ttk theme ignores Treeview background settings entirely.

Shortcuts follow `SPEC.md`: Enter plays, `Ctrl+F` focuses search, `F` favorites, `Ctrl+R` forces a playlist and guide update, `Esc` clears the search, `Ctrl+,` opens settings, `Ctrl+P` opens the playlist sources window, `Ctrl+G` opens the guide grid, `F1` shows the shortcut list. **`Esc` no longer quits** — `Ctrl+Q` does.

**`SHORTCUTS` in `ui.py` is the single source** for the help window, and `bind_shortcuts` is deliberately factored out of `run()` so a test can attach the keys to a bare root and assert that every key the help advertises is one something actually listens for. Without that split the bindings were unreachable from a test. Note Tk reports a plain-letter binding as the bare letter (`'f'`), not the `<KeyPress-f>` the source spells — the test learned that the hard way.

The menu bar (`build_menubar`) adds discovery, not behaviour: every entry calls the same method a shortcut does, and accelerator strings are labels only — Tk does not bind them, which is why a test checks the label matches the real key. `tk.Menu` is classic, so `_themed_menu` passes colours directly; none of it is posted with `tk_popup`, so the pointer-lands-on-entry-zero trap that governs the *Play with…* menu does not apply here.

## The guide grid

`Ctrl+G` opens `GuideWindow`: the whole schedule at once, one row per channel. It is a view over the `Guide` already loaded in `ChannelBrowser` — it downloads nothing, caches nothing and touches no parsing.

- **`grid.py` holds the layout, `ui.py` only draws it**, the same split `search.py` makes for matching. `grid.build` returns positions as **fractions of the visible window**, never pixels, so the canvas width is the UI's business and every layout test is arithmetic with no display.
- **Time is paged, not scrolled horizontally.** `◀`/`▶` move an hour; the window spans three. This is why only the visible window is ever drawn — measured at ~1,060 canvas items against the 11,180 programmes the feed carries. It also means the canvas never scrolls in x, so click handling uses `event.x` directly and needs `canvasy` only for y.
- **A tvg-id shared by several channels must draw one row, not several.** 15 ids in the live playlist are shared — `Teledeporte`/`Teledeporte GEO`, three copies of `3CatInfo`, `EnerGeek Retro HD`/`SD` — and each copy would otherwise repeat an identical row. `visible_channels` keeps the alphabetically first name, which in every sampled case is the plain one rather than the GEO, SD or EN variant.
- **The grid is grouped into collapsible sections too**, mirroring the channel list: `★ FAVORITES` then one per group, alphabetical. `build` returns `list[Section]`; `lines()` flattens them into drawing order, header first, rows only when expanded. Keeping that flattening in `grid.py` is what makes the index-to-content mapping — which is all hit testing needs — testable without a display, since the grid is a Canvas with no widget hierarchy to interrogate.
- **A favorite appears *once*, under FAVORITES, not again in its group.** The channel list can afford that duplication because its rows are one line each; here it would draw the same schedule twice, which is exactly what deduplicating by tvg-id exists to prevent. Favoriting one side of a shared tvg-id also decides which name wins the row.
- **The guide keeps its own collapsed set** in `Settings.collapsed_guide_groups`, deliberately not shared with the list's `collapsed_groups`: folding the list down to launch quickly should not empty the window you open to see what is on.
- **Section headers span both canvases and both accept the click.** The band across the grid side is not decoration — it is the click target there, and `_on_click` checks for a header *before* looking for a programme, so a heading can never play a channel. `_toggle_section` is bound directly on the names canvas.
- **The filter box reuses `search.filter_channels`**, so matching is identical to the main list, accents and all. Three things it has to get right: the scroll resets to the top on every query change (filtering 121 rows to three while scrolled near the bottom otherwise shows blank canvas); the footer counts against the *rows there could be* rather than the whole playlist, since "3 of 482" would imply the filter discarded channels that never had guide data; and `Escape` clears the filter when there is one and only closes the window when there is not, matching the main window's `Esc`.
- **The arrow-key guard belongs on the binding, not on `_page_back`/`_page_on`.** `<Left>`/`<Right>` are bound on the toplevel so they fire whatever holds focus, and Tk's Entry class binding has already moved the caret by then — paging as well would make the arrows useless for editing. But the toolbar buttons call the same two methods, so guarding *there* would make clicking ◀ silently do nothing whenever the filter had focus. `_arrow` wraps them for the key path only, and the buttons take `takefocus=False` so paging never steals focus mid-typing.
- **`grid.Names` is a Protocol, not `Container[str]`.** `Container` requires `__contains__(object)` and `storage.Favorites` narrows its parameter to `str`, so it does not satisfy it; a set of names satisfies the Protocol too. Same reasoning as `logos.LogoSource`.
- **A channel with guide data but nothing in the current window keeps an empty row.** Dropping it would reflow the rows as the user pages through time, and a grid whose channels move under the pointer is worse than one with a gap.
- Two canvases (names, slots) share one scrollbar through `_yview`; only `slots` reports back to the scrollbar, or the two feed each other. The names column sits under a blank spacer the height of the ruler so the labels stay level with their rows.
- `Guide.between` is the query behind it: programmes *overlapping* a window, stepping back one from the bisect so the programme already on air occupies the left edge instead of vanishing.
- **`_canvas_y` converts window y to canvas y by hand, and must not use `Canvas.canvasy`.** This is a second local-vs-CI stub gap, and it runs the *opposite* way to the Pillow one: typeshed only recently annotated `canvasy`, so the pinned local mypy (1.18.2) demands `type: ignore[no-untyped-call]` while CI's newer mypy rejects that same ignore as `unused-ignore`. No single annotation satisfies both — one red CI run went that way. `yview()` is typed in both, and `_draw` sets the scrollregion itself, so the offset is just `yview()[0] * height`. `tests/test_guide_window.py` pins the arithmetic against Tk's real `canvasy` at a scrolled position, which tests *may* call because mypy relaxes `disallow_untyped_calls` for `tests.*`.

## Providers

`providers.py` owns playlist sources. A provider is a name plus an M3U source — an http(s) URL to download or a local file to read (`is_local` covers bare paths and `file://`).

- **Each provider caches separately**, in `playlists/<slug>.m3u`, so one unreachable source never invalidates another's channels.
- **Failures are reported, not swallowed.** `load_channels` returns `(channels, failed_names)`; the UI puts the failing names in the status bar rather than silently showing a shorter list. An empty playlist counts as a failure. A source whose download fails but whose *old* cache loads is not a failure (`updater.ensure` falls back, rightly), but it is reported too, as "TDTChannels not updated since 7 Oct": `load_from(outdated=...)` spots it by the cache's mtime being unchanged after a download that was due.
- **Merging happens on `(name, group)`** — the same key `playlist.parse` uses for mirrors within one file. A second source offering the same channel contributes another stream rather than a duplicate row, and the *first* provider to supply a channel owns its metadata, so provider order is preference order. Gaps (missing `tvg_id`/`logo`) are filled from later sources without overwriting.
- `migrate_legacy_cache` moves the pre-Milestone-5 `playlist.m3u` into the built-in's per-provider cache, so upgrading doesn't force a re-download.

### Startup never waits on the network

On 2026-10-10 ZapTV showed no window at all: `main` downloaded before building it, `www.tdtchannels.com` was unreachable (most likely ISP blocking of Cloudflare during LaLiga matches; unconfirmed), and `create_connection` tries each of the host's **four** addresses with the full timeout in turn, so one file cost ~2 minutes and startup fetches up to five. Design and measurements: `docs/PLAN_STARTUP_FROM_CACHE.md`.

- **The window opens on caches only.** `main` uses `load_channels(offline=True)` (`Provider.cached()`), which never downloads, not even a missing cache: `refresh=False` alone still downloads when there is no file, which would have left a first launch hanging. `refresh=False` keeps that old meaning for the CLI, and `--list`/`--search`/`--now` still refresh before printing.
- **`refresh.py` downloads and parses on a daemon thread**; `ChannelBrowser.start_refresh` polls the queue (`_tick_refresh`), the `updates.check_async` shape. The worker touches neither Tk nor Pillow. It runs over a **snapshot** of the providers taken on the main thread, because the playlists window can edit the list meanwhile.
- **One refresh at a time.** A request during a running one sets `_pending_force` and runs straight after: dropping it would lose a provider just enabled, running two would race on the cache files.
- `Ctrl+R` and the playlists window go through `start_refresh` too; they used to download on the main thread and froze an open window the same way.
- **A failed refresh keeps what is on screen**, channels and guide alike. `_restore_selection` matches on `(name, group)`, not identity, because a refresh brings new `Channel` objects; matching by `is` threw the selection to the top.
- `_TIMEOUT` is 10 s (was 30). It is per connection attempt and per read, not per download, and nothing waits on it any more; it only decides how soon the status bar can say a source is unavailable.
- Verified for real with a provider at `10.255.255.1` (drops silently): the old code showed no window within 45 s, the new one in 0.7 s. Reproduce that way rather than waiting for a real outage.

This is the machinery the Atresmedia/Mediaset note under Milestone 5 refers to: pointing ZapTV at a list carrying working URLs for those channels works end to end (verified with a local M3U adding Antena 3).

## Web channels

`webchannels.py` solves the Atresmedia/Mediaset gap. Those broadcasters publish no open stream, so their channels list the **official live page** as the stream and carry a non-standard `zaptv-player="browser"` attribute; `playlist.parse` reads it into `Channel.player`, and `ChannelBrowser._player_for` lets a channel's own player override the configured default. Other M3U readers ignore the unknown attribute.

Two things to know before changing it:

- **The seed list is written into the user's config, not shipped in the package.** `install()` writes `~/.config/zaptv/web-channels.m3u` once and registers it as an ordinary local provider; after that it is the user's file to edit or delete. This is a deliberate reading of the "channels are never shipped" rule — nothing is baked in at runtime, and the seed is only a starting point. `install()` is a no-op if either the file exists or the provider is registered, so a user who removes it does not get it back silently.
- **Page URLs are stable brand addresses**, unlike session-bound stream URLs, which is why this survives where a scraped playlist rots. All 13 were verified to return 200; `mitele.es` now redirects to `mediasetinfinity.es`, so the canonical URLs are stored.

### Mirror failover was considered and rejected

75 of 471 channels carry more than one mirror (up to 9), and only `streams[0]` is ever played. Automatic failover was measured against the live playlist before building it: 13 of 14 sampled first mirrors returned 200, and the one failure (ETB Deportes) returned 403 on *every* mirror — geo-blocking, which failover cannot fix. A pre-flight probe would have added 0.1–1.4s to every play for almost no benefit. Don't add it without new evidence; a manual "next mirror" action would be the better shape if this comes up again.

All 13 web channels now show Now/Next, but their ids come from **two different feeds**. Mediaset's are TDTChannels' (`Telecinco.TV`, `Cuatro.TV`, `FDF.TV`, `Energy.TV`, `Divinity.TV`, `Boing.TV`, `Bemad.TV`). Atresmedia is absent from that feed entirely, so `Antena.3.es`, `laSexta.es`, `Neox.es`, `Nova.es`, `Mega.es` and `Atreseries.es` come from the second source in `updater.EPG_SOURCES`. The two feeds share no ids at all, so mixing them in one seed file is unambiguous.

`upgrade_seed` exists because those six shipped with **no** id: `install()` is a no-op once the file exists, so without it an existing user would never gain the data. It rewrites a line only when that line still matches byte-for-byte what ZapTV wrote — the file is the user's, and an edited line keeps no guide rather than being silently rewritten.

### France and the UK

`webchannels.REGIONAL_LISTS` applies the same mechanism to French TNT and UK Freeview, as `Web channels (France)` and `Web channels (UK)`. Three decisions, all measured first:

- **Pages, not iptv-org's streams.** iptv-org's `fr.m3u`/`uk.m3u` do list the majors, but nearly every one was an unofficial restream — bare IPs, `iptvhd.ru`, `stmify`, `short.gy` redirectors — and the few official URLs (BBC on Akamai, S4C) are tagged geo-blocked. Adding those lists would mean shipping pirate restreams by default. Don't revisit without the user asking.
- **Registered disabled.** Most pages are geo-restricted to their own country (Channel 5 redirects *every* path, even a nonsense one, to `geo-restriction.html` from Spain), so to a Spanish user they would only clutter the list. `install_regional` follows `install`'s rules: an existing file or provider means hands off.
- **Each list owns its guide feed, fetched only while enabled.** `guide_sources(sources)` turns enabled lists into `extra` for `updater.ensure_epgs`/`download_epgs`, which go *after* `EPG_SOURCES` so they can never take an id from a built-in. That keeps ~4 MB/day off users who never enable them. `ChannelBrowser._reload_channels` refetches the guide when that set changes, because the playlists window only reloads channels. France uses xmltvfr.fr's TNT feed (30 channels, ~10 days, 1.2 MB); the UK uses epgshare01's `UK1`. Measured: 0 ids shared between either and the existing feeds, and between each other.

Ids that look wrong are right: xmltvfr keeps pre-rename ids (`NT1.fr` is TFX, `Numero23.fr` RMC Story, `Cherie25.fr` RMC Life). France 24 and ITVBe have no listing. Sky News and TV5Monde are left out because TDTChannels already carries them as open streams.

Page reachability is **not** in the integration suite for these lists: ITV's Akamai front stalls non-browser clients after the TLS handshake, Channel 5 is geo-blocked, and CNews/L'Équipe/France 24 answer bot challenges. ITV's `watch?channel=` URLs and those three were confirmed via recent Wayback captures instead; the integration test checks the guide ids, which *are* probeable.

## Git

Commits go straight to `main`, pushed in the same step: no branches, no PRs
(still only after asking).

## Quality gates

All three pass; keep them passing.

- **ruff** — `line-length = 100`, rules `E,F,I,UP,B,SIM`. One deliberate `noqa`: `epg._open` returns an open handle by design (SIM115), because callers close it with `with`.
- **mypy** — `strict`, over `src` *and* `tests`. Two overrides in `pyproject.toml`: Pillow needs `ignore_missing_imports` *locally*, and tests relax `disallow_untyped_defs`/`incomplete_defs`/`untyped_calls` because annotating every fake adds noise without catching bugs. Everything else stays strict.
  - `tests/` is a package (`tests/__init__.py`) purely so the mypy override can name `tests.*`; mypy rejects partial-component patterns like `test_*`.
  - **Local mypy is weaker than CI here.** This machine's apt `python3-pil` has no `py.typed`, so the override makes mypy skip PIL analysis entirely; CI installs Pillow from pip, which *does* ship type information, and checks every PIL call. CI pins it via `PILLOW_VERSION` in `ci.yml` — currently 12.3.0 — so **bumping that pin is the only way new Pillow stubs ever get exercised**; leaving it stale hides type errors that nothing else can catch. `pyproject.toml` deliberately keeps the loose `pillow>=10`, because the `.deb` depends on the distro's `python3-pil` and pinning a desktop app's runtime dependency to one release would be wrong.
  - **The pin was not what fixed the 3.13 abort.** One CI run died with a bare `Fatal Python error: Aborted` inside `PIL.Image.preinit` while `test_logos.py` saved a JPEG, and the identical commit passed on re-run — both on 12.3.0, so it was a race in Pillow's *lazy* plugin registration, not a bad release. `logos.LogoStore` runs daemon worker threads that call Pillow while the main thread does too, which is exactly the shape that triggers it. `logos.register_formats()` now runs `Image.init()` in `LogoStore.__init__` **before the threads are created**, so no worker can ever reach the lazy path.

    `Image.init()` and not `Image.preinit()`: preinit registers only BMP, DIB, GIF, JPEG, PNG and PPM. That covers every logo sampled from the live playlist (60 sampled: 53 JPEG, 7 PNG), but anything outside the six would fall back to the lazy path and quietly restore the race. `init()` costs ~25 ms once, registers all 44 formats, and is idempotent thereafter. It is called from `LogoStore.__init__` rather than at module import so a user with logos turned off pays nothing.

    The ordering test is the one that matters and was checked by reverting the fix — moving the call after `thread.start()` makes it fail. A test that only asserts the formats are registered would pass either way. A green local mypy is therefore not proof — CI caught two real errors in `logos.convert` this way (`convert()` returns `Image`, not `ImageFile`, and `Image.LANCZOS` is a legacy alias the stubs do not declare; use `Image.Resampling.LANCZOS`). To reproduce CI locally, unzip a Pillow wheel and point `MYPYPATH` at it, then read only the `src/`- and `tests/`-prefixed errors.
  - `logos.LogoSource` is a `Protocol` covering just `path_for`/`drain`. `ChannelBrowser` takes that rather than `LogoStore`, so test doubles satisfy it structurally instead of needing a cast.
- **pytest** — 328 unit tests, plus 7 integration tests that are **off unless `ZAPTV_INTEGRATION=1`**. (Those seven gate with `if not ENABLED: return` inside each body rather than a skip marker, so a normal run reports 335 passed and no skips — they are off, but the count gives no sign of it.) Those hit the live feeds and assert loose bounds (≥250 channels, ≥1000 programmes, playlist and guide still share tvg-ids, broadcaster pages still 200, regional guides still carry their ids). They exist to catch the feed changing shape, which no unit test can. CI runs them weekly and on demand, never on a PR.

**Tests must not depend on what is installed.** Anything touching a player patches `shutil.which` rather than assuming VLC or `xdg-open` exists — CI runners have neither. To check, run the suite with `shutil.which` stubbed to return `None` for `vlc`, `mpv` and `xdg-open`.

Display-dependent tests skip rather than fail when there is no `DISPLAY`, so headless runs stay green; CI runs the suite twice, once under `xvfb-run` and once without, so the GUI tests cannot silently stop running.

## Update check

`updates.py` asks the GitHub releases API whether a newer tag exists. It **checks and reports; it never updates**. Deliberate properties:

- **Every failure is silent.** No network, an outage, a rate limit, or the repo being private all produce `None` and no message. A version check is the least important thing the app does and must never interrupt watching TV.
- **Cached for 24h** in `~/.local/share/zaptv/update-check.json`, so launching repeatedly is not a request to GitHub each time.
- **Runs on a daemon thread** and reports through a queue the UI polls, so startup never waits on GitHub and quitting is never blocked by a hung request.
- **Reported in the status bar, once.** No dialog, nothing to dismiss.
- Controlled by `Settings.check_updates` (default on), toggleable in the settings window. `--check-updates` runs it from the CLI.
- An unparseable or lower tag is never "newer", so a malformed release cannot nag users.

**The repository is public**, which this feature needs: the unauthenticated releases API returns 404 for a private repo, so the check silently did nothing until the visibility changed. `gh api` masked this during development because it authenticates as the user.

## Packaging

`packaging/` holds three Linux routes, all verified to build and run here (Windows is separate; see *Windows* below):

- **`build-deb.sh`** — plain `dpkg-deb` over a staged tree, not `dpkg-buildpackage`. The package is pure Python with nothing to compile, so a control file says everything debhelper would. Payload lands in `/usr/lib/python3/dist-packages/zaptv`, with a launcher at `/usr/bin/zaptv`, the desktop entry, and eight hicolor icon sizes. `postrm` needs its own script — it receives `remove`/`purge`, never `configure`, so a copy of `postinst` silently does nothing on uninstall.
- **`install-user.sh`** — rootless. The launcher *points back at the checkout* rather than copying it, so a `git pull` updates the installed app. The desktop entry's `Exec` is rewritten to an absolute path, because a desktop session does not inherit a shell `PATH`.
- **`build-appimage.sh`** — fetches `appimagetool` and **extracts** it rather than running it, since AppImages need FUSE that many systems and every container lack. The result is a *thin* AppImage: ZapTV travels with it, but Python, Tkinter and Pillow come from the host, and `AppRun` names whichever is missing. Bundling a real interpreter would mean building on a `python-appimage` base — a much larger job, deliberately not attempted.

`.desktop` uses `StartupWMClass=Tk`, matching the WM_CLASS Tk actually sets (`("tk" "Tk")`). `build/` and `dist/` are gitignored.

**Releasing is `.github/workflows/release.yml`, on a tag push.** It re-runs the gates first — `ci.yml` triggers on pushes to `main`, not on tags, so without that a tag would publish unchecked code — then builds both artifacts, asserts they carry the tag's version, installs the `.deb` and runs it, and creates the release.

- **It refuses a tag that does not match `__version__`.** Single-sourcing the version means one edit updates everything, but nothing stops you tagging `v0.4.0` while the source still says `0.3.0`; the artifacts would then be named for the old version. That check is the one thing single-sourcing cannot do for you.
- **Annotated tags become the release notes**, detected with `git cat-file -t` — *not* `git tag -l --format=%(contents)`, which on a lightweight tag returns the commit message it points at and so never looks empty. Testing that fallback locally is what caught it.
- **`workflow_dispatch` takes an existing tag** so the whole path can be exercised without inventing a version. It republishes that tag's assets with `--clobber`, so only run it on a release you are willing to have rebuilt.
- The release job installs `python3-tk`: the AppImage is thin and `AppRun` refuses to start without the host's Tkinter, so the `--version` smoke test would fail on a bare runner.

### The APT repository

A third job publishes `https://goarnko.github.io/zapper` so `apt upgrade` finds new versions, rather than the update check merely mentioning them. It is a **flat repository** — `Packages`, `Release`, `InRelease`, `pool/` in one directory — which is all a single-arch single-suite package needs; a `dists/` layout would buy nothing.

- **Rebuilt from scratch every time, from GitHub Releases.** Releases are the only source of truth for the pool, so a deleted asset or a failed deploy self-heals on the next tag, and no branch of binaries has to be maintained. Pages is served from the Actions artifact, not a `gh-pages` branch.
- **`apt-ftparchive release` must not write into the directory it scans.** Redirecting straight into `site/Release` makes it checksum the half-written file it is producing, and the result lists `Release` inside itself. Write outside the tree and move it in.
- **Signing is mandatory**: the job fails rather than publishing unsigned if `APT_GPG_PRIVATE_KEY` is missing, and it verifies both signatures before deploying. The key lives in repo secrets (`APT_GPG_PRIVATE_KEY`, `APT_GPG_PASSPHRASE`); its fingerprint is `D42CF4D0809B958081194DE79B9B5B583E4F8633`, and the public half is published as `zaptv.asc`.
- The whole layout was prototyped locally against the four released `.deb`s before any YAML was written, and checked with a real `apt-get update` in a sandboxed `Dir::*` tree — signatures accepted, `Candidate: 0.4.0`, `Inst zaptv [0.3.0] (0.4.0 ZapTV:stable)`, and a one-byte edit to `Packages` correctly rejected as `Hash Sum mismatch`. Reach for that sandbox rather than debugging repository metadata through CI.

### Windows

`.github/workflows/windows.yml` builds a portable one-file `ZapTV.exe` with **PyInstaller** on `windows-latest`, because PyInstaller cannot cross-compile. It runs **only by hand** (Actions → Windows build → Run workflow, or `gh workflow run windows.yml`) and leaves the exe as the `ZapTV-windows` artifact (`gh run download <id> -n ZapTV-windows`). It is **not** attached to releases, and it is unsigned, so Windows shows "Windows protected your PC" (More info → Run anyway).

- `packaging/windows/zaptv_launcher.py` exists because PyInstaller needs a plain script, and `zaptv/__main__.py` uses a relative import. The icon PNG is converted to `.ico` by PyInstaller through Pillow; `assets/` goes in with `--add-data` so `set_window_icon` finds it inside the bundle.
- `PILLOW_VERSION` is repeated in `windows.yml`; bump it alongside `ci.yml`'s.
- **What the workflow checks**, since a windowed exe prints nothing: `--version`, `--players` and `--providers` from source; `--list` must contain Antena 3 (proves the local web-channel lists load); and the built exe must still be running 20 s after launch. It does **not** run the test suite on Windows.

Two Windows pitfalls, both found only by running the exe for real:

- **VLC is not on `PATH`.** Its installer puts it in `Program Files` and leaves `PATH` alone, so `shutil.which("vlc")` failed and no stream could play. `Player.locate` also tries `Player.windows_path` under `%ProgramFiles%` and `%ProgramFiles(x86)%` when `player.IS_WINDOWS`, and the not-found message there does not suggest apt. Tests patch `IS_WINDOWS` and point `ProgramFiles` at `tmp_path`, so they run on Linux.
- **`urlparse` reads `C:` as a URL scheme.** The web-channel lists are registered by path (`C:\Users\...\web-channels-fr.m3u`), so `Provider.is_local` said no, ZapTV tried to download a file path, and all three web-channel lists came up empty. `_WINDOWS_DRIVE` makes a drive-letter prefix local.

Known gaps, accepted for now: the browser choice in settings lists nothing (`browsers.py` reads Linux desktop entries), so web channels use the Windows default browser through `BrowserPlayer`'s `webbrowser` fallback; config and cache live in `C:\Users\<name>\.config\zaptv` and `.local\share\zaptv` (the XDG fallbacks), not `%APPDATA%`; `start_new_session` is POSIX-only and ignored there, which was harmless in practice: VLC launched normally in the VM.

**Testing in the VM.** This machine has a virt-manager (QEMU/KVM) VM named `win11` on libvirt's default NAT network, where the host is `192.168.122.1`. virt-manager's console does not accept dragged files, so serve the exe over HTTP to the VM network only and download it from Edge in the VM:

```bash
(exec python3 -m http.server 8000 --bind 192.168.122.1 --directory <dir holding only the exe>) &
kill <that pid>    # not pkill -f: it matches its own command line and kills the calling shell
```

A fresh Windows install has no cache, and while TDTChannels is unreachable it shows only the local web channels. To test with a full list, zip `~/.local/share/zaptv/{playlists/tdtchannels.m3u,epg-*.xml.gz}` (and optionally `~/.config/zaptv/{favorites,recent}.json`) with paths relative to the home directory, and extract it into `C:\Users\<name>`. Never copy `providers.json` or `settings.json`: they hold Linux paths and a Linux browser id.

## Paths

XDG-split, and both honor their env vars:

- Cache (disposable): `~/.local/share/zaptv/` — `playlists/<slug>.m3u` (one per provider), `epg-<slug>.xml.gz` (one per EPG source), `logos/`. Playlists and guides refresh when >24h old, in the background after the window opens; logos are cached forever under a hash of their URL plus the render size. `migrate_legacy_epg` renames the pre-multi-source `epg.xml.gz` to `epg-tdtchannels.xml.gz`, so upgrading does not force a re-download.
- Config (user intent): `~/.config/zaptv/` — `settings.json`, `providers.json`, `favorites.json`, `recent.json`.

Favorites and recents are keyed by **channel name**, not `(name, group)`, matching the flat JSON list in `SPEC.md`. That keeps a favorite alive when a channel changes group in an updated playlist; the cost is that two channels sharing a name across groups are favorited together. All three JSON files fall back to defaults rather than raising when corrupt — a bad config file must never stop playback.

## What the real playlist looks like

Verified against the live TDTChannels list — these shaped the parser and will bite anyone assuming the spec's simpler model:

- **Channels repeat.** 586 `#EXTINF` entries collapse to ~471 channels; a channel is listed once per mirror. `Channel.streams` is a **list**; `Channel.stream` is the first (preferred) mirror. Parse without merging and "La 1" shows up three times.
- **`tvg-id` is mostly absent** — ~2/3 of entries have none, and it's shared across unrelated variants where present. It is *not* a usable identity key; channels are keyed by `(name, group)`.
- **Attribute values contain commas** (logo URLs like `w_200,h_200`), so the display name can't be recovered by splitting the line on `,`. `playlist._parse_extinf` strips quoted attributes first, then reads the name from the remainder.
- Groups are regional/thematic Spanish labels (`Generalistas`, `Andalucía`, `Musicales`, …), ~30 of them.

`tests/test_playlist.py` pins each of these.

## What the real guide looks like

The XMLTV feed is well-formed — all timestamps 14-digit and `+0000`, no missing stop times or titles, ~11k programmes over ~3.5 days, 52 ms to parse — so the parser's tolerance is about surviving a bad *download*, not bad data.

The coverage gap is the thing to design around: **137 of 482 channels have guide data** (~28%; 126 of 471 when first measured, 115 of 482 before the second EPG source — the feeds drift, so re-measure rather than trusting the figure). Mind the unit when comparing: that is a count of *channels*, and 15 tvg-ids are shared by more than one channel, so it is only **121 unique ids** — which is why the grid draws 121 rows, not 137. The playlist mostly lacks `tvg-id`, which is the only join key.

**Guide data comes from more than one XMLTV feed.** `updater.EPG_SOURCES` lists them in preference order and each caches separately, so one being unreachable costs only its own channels — the rule `providers.py` already applies to playlists. `epg.load_all` merges them, and **the first source to carry a channel id owns it**: two feeds' programmes are never interleaved for one channel, because two overlapping schedules would show a channel apparently airing two things at once. Measured when added: the two feeds shared 0 ids out of 170 and 373, so nothing is being silently shadowed, and the second contributes exactly the six Atresmedia channels and nothing else. So "no guide" is the *majority* case and is rendered as a quiet line in the pane, never an error. Every `Guide` lookup returns `None`/empty rather than raising, and a missing or corrupt cache yields an empty `Guide`.

61 XMLTV channel ids have programmes but no playlist channel — Atresmedia and Mediaset (`Cuatro.TV`, `Telecinco.TV`, `Bemad.TV`, …) among them. They have guide data but no stream, because those broadcasters gate live playback behind their own platforms (Atresplayer, Mitele). This is a known gap, scheduled under **Milestone 5**, and it is not a parser bug — don't try to fix it in `playlist.py`.

Two halves to it, worth keeping apart:

- Milestone 5 supplies the *plumbing* — provider abstraction, custom M3U, merging sources into one list. If a third-party list carrying working URLs exists, that machinery is enough.
- If no such list exists, the channels need a **different playback mechanism**: launching the broadcaster's web player instead of VLC. That is a player backend, closer to Milestone 6, which currently names only VLC and MPV.

## Environment gotchas

- **No `pip` and no `venv` on this machine** — `sudo apt install python3-venv` fixes it properly. Until then the toolchain can still be run without installing anything: ruff ships a standalone binary, and pytest and mypy publish pure-Python wheels that can be unzipped onto `PYTHONPATH`.

  ```bash
  # ruff: static binary from GitHub releases
  curl -fsSL -o ruff.tar.gz \
    https://github.com/astral-sh/ruff/releases/latest/download/ruff-x86_64-unknown-linux-gnu.tar.gz
  # pytest: pytest, pluggy, iniconfig, packaging
  # mypy:   mypy (1.x — 2.x needs the compiled librt), mypy_extensions,
  #         typing_extensions, pathspec, tomli
  # unzip each -py3-none-any.whl into one directory, then:
  PYTHONPATH=<that dir>:src python3 -m pytest tests -q
  ```

  Run mypy **from the repository root** or it will not find `[tool.mypy]` in `pyproject.toml` and will exit with "Missing target module".

  Note the mypy pin drifts: 1.20 already imports the compiled `librt`, so "1.x" is no longer enough — 1.18.2 is the newest that still runs pure-Python. Check with `python3 -c "import mypy.build"` before trusting a version.
- Tkinter **is** installed (Tk 8.6) and the session is Wayland with XWayland on `:0`, so the GUI runs.
- **Xvfb is not installed, and CI runs the GUI suite under it.** That gap is worth closing before trusting a GUI test, because a bare X server has no window manager and Tk behaves differently — it cost two red CI runs here. `sudo apt install xvfb` needs a password, but Xvfb runs perfectly well extracted, the same trick as the Python toolchain:

  ```bash
  apt-get download xvfb xserver-common x11-xkb-utils xkb-data libxfont2 libpixman-1-0 libunwind8
  for d in *.deb; do dpkg -x "$d" root; done
  LD_LIBRARY_PATH=root/usr/lib/x86_64-linux-gnu \
    root/usr/bin/Xvfb :99 -screen 0 1280x1024x24 -xkbdir root/usr/share/X11/xkb &
  DISPLAY=:99 <toolchain> python3 -m pytest tests -q       # what CI actually runs
  ```

  Run the GUI suite on **both** `:0` and `:99`; a green `:0` is not evidence about CI.

VLC is present at `/usr/bin/vlc`; mpv is not installed.

To inspect the GUI without a screenshot tool (`xwininfo` is available; `xwd` no longer is, so extract it like Xvfb: `apt-get download x11-apps && dpkg -x x11-apps*.deb root`; and `xwd -root` fails under XWayland):

```bash
DISPLAY=:0 xwininfo -root -tree | grep '"Tk")'    # find the window id (field 1)
DISPLAY=:0 xwd -id <id> -silent -out win.xwd      # capture that window, not the root
```

`xwd` output needs converting — PIL is available but has no XWD reader, so parse the big-endian header and build the image from `raw`/`BGRX`. Two traps in that header, both of which produced `cannot decode image data` here: the field list has **`bits_per_pixel` between `bitmap_pad` and `bytes_per_line`**, so counting fields by eye puts every later index one out (`bytes_per_line` is `h[12]`, `ncolors` is `h[19]`); and **`header_size` is not 100** — the window name is appended to it, so a "ZapTV Guide" capture reports 112. Pixel data starts at `header_size + ncolors * 12`; check that against the file length before decoding. Beware: `grep -oP '0x[0-9a-f]+'` on the `xwininfo` line matches `0x640` inside the geometry `420x640`; take field 1 instead. Multiple instances appear as `("tk" "Tk")`, `("tk #2" "Tk")`.
