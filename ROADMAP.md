# RetroTV Roadmap

## Now
- **Stable core**: Python 3 stdlib server, `/` kids view, `/parent` console, video playback via `media/`, and break/off-air handling.
- **Data persistence**: `data/db.json` for library, schedule, breaks, and channels.
- **PIN auth**: Default `1234` for parent view; no cloud dependencies.

## Next
- **TV-Guide grid**: Add a `/guide` page in parent view showing what's on per channel/time.
- **Recurring blocks**: Support daily/weekly recurring schedule entries (e.g., "cartoons every Sat 9am").
- **Remote control**: Create a phone-friendly `/remote` page for channel up/down and volume.

## Later
- **Profiles & limits**: Multiple kid profiles with PINs and viewing-time restrictions.
- **Casting**: Add Chromecast/AirPlay support for the kids screen.
- **Cleanup**: Review and archive stale branches; monitor for new issues during quiet periods.