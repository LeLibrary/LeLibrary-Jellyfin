# LeLibrary provider plugin update

**LeLibrary TB 0.0.5, LeLibrary RD 0.0.5, LeLibrary AD 0.0.4 and LeLibrary PM 0.0.4.**

## Removing items that are no longer present

Each plugin now has its own setting for this, and it is off until you turn it on. Cleanup runs only after a healthy, complete provider listing in which every returned entry could be classified; a failed, partial or unrecognised listing leaves the existing Jellyfin library exactly as it is. Deleting an item also deletes its Jellyfin watch state, which is why the setting starts off.

## TorBox: a sync no longer fails on a download that is not ready

Reported in [issue #1](https://github.com/LeLibrary/LeLibrary-Jellyfin/issues/1). TorBox answers `download_state: "incomplete"` for downloads it has not finished caching, and the plugin only recognised a fixed list of "still working" states. An entry with any other state was treated as a broken listing, so a single unfinished download stopped the whole sync with `TorBox returned an incomplete or invalid listing` and no library was ever built.

A download that is not present is now skipped whatever TorBox calls its state: it is unplayable either way, and the rest of the listing comes through. A listing where nothing is playable yet is reported as a healthy empty library rather than an error, and an entry that claims to be present but has no files is still reported as an untrustworthy listing instead of being silently dropped.

The plugins connect directly to their respective services, with Jellyfin handling metadata and artwork. No live provider accounts were available for this release check; provider behaviour is covered by mocked tests.

Please report issues with your Jellyfin version, provider and relevant logs. Remove API keys and other credentials before sharing logs.
