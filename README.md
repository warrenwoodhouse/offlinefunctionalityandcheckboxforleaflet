# offlinefunctionalityandcheckbox
Offline Functionality and Checkboxes for Leaflet Plugin

Plugin by [Warren Woodhouse](https://warrenwoodhouse.github.io/).

# Installation Instructions
## Install
Add this code to the top of the map page, just after the tag `<body>`.

```
<body>
<!-- Offline Functionality and Checkbox for Leaflet Plugin -->
<!-- Author: Warren Woodhouse - github.com/warrenwoodhouse -->
<!-- Documentation, Installation Instructions & Embed URL: warrenwoodhouse.github.io/offlinefunctionalityandcheckbox -->
<script src="plugin.js"></script>
<script src="serviceworker.js"></script>
```

A copy of the Service Worker file needs to be added to each map folder for this to work.

## Update a map page

Add the found control inside the popup template, after the location details:

```
const popupContent = `
    <div class="popup-text">
        <strong>${loc.name}</strong>
        <strong>ID: ${loc.id}</strong>
        <strong>Description: ${loc.description}</strong>
    </div>
    ${window.MapFeatures.locationFoundControl(loc.id)}
`;
```

Keep your existing marker options and filter setup. Immediately after creating the Leaflet marker, register it:

```
const marker = L.marker([loc.y, loc.x], { icon: customIcons[loc.icon] })
    .bindPopup(popupContent);
window.MapFeatures.registerLocationMarker(loc.id, marker);

// Keep the map's existing filter-group setup here.
if (filterGroups[loc.type]) {
    marker.addTo(filterGroups[loc.type].group);
}
```

Do not put `registerLocationMarker` inside the popup template. It must run after `marker` is created; calling it earlier can stop map initialization and leave markers and filters unavailable. The plugin dims the icon only when **Found** is checked and restores its default appearance when unchecked.

If you’re stuck here, check out the source file for one of my map pages found in the [Maps repository](https://github.com/warrenwoodhouse/maps).

# Changelog
* 14th December 2026 at 5:56 pm: Copied the files from the subfolder in the maps repository to its own repository
* 14th December 2026 at 10:00 am: Created plugin

# Issues
[CLICK HERE](https://github.com/arrenwoodhouse/forums/issues/new?title=Offline%20Functionality%20and%20Checkboxes%20for%20Leaflet%20Plugin&label=plugins,bug,maps) to report an issue.

# Copyright
&copy;2026 [Warren Woodhouse](https://warrenwoodhouse.github.io/).
