FARMPRO MANAGER — INSTALLABLE PWA PACKAGE

This package prepares the existing FarmPro web app for installation on Android and Windows as a Progressive Web App (PWA).

IMPORTANT BEFORE INSTALLING
FarmPro must be hosted from an HTTPS website for reliable installation on Android and Windows. Opening it from a local file or a temporary localhost server is not the final install method.

DEPLOYMENT
Upload the contents of this folder (not the folder itself) to an HTTPS static host such as GitHub Pages. Keep all files and folders in their existing relative locations. After deployment, open the HTTPS address in Chrome on Android or Edge/Chrome on Windows.

ANDROID
Open the HTTPS site in Chrome, use the browser menu, then choose Install app or Add to Home screen (wording varies).

WINDOWS
Open the HTTPS site in Microsoft Edge or Chrome, then use the browser menu and choose Apps > Install this site as an app (Edge) or Install page as app (Chrome), if offered.

DATA AND DEVICE LIMITATION
This release retains FarmPro's existing IndexedDB local storage. Android and Windows will each have separate local records. Data does NOT automatically sync between devices. Do not clear browser data or uninstall the browser before exporting/backup functionality is implemented and tested. Keep the original ZIPs.

OFFLINE LIMITATION
The app shell is cached for offline reopening after the first successful online visit. This does not create cloud sync or guarantee every browser action will work offline. Test the installed app before entering real farm records.
