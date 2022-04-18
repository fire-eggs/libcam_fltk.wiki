**Install and Run**

1. Download the release archive to a directory on your Raspberry Pi.
2. Extract the archive in said directory.
3. Open a terminal window in said directory.
4. Execute `sudo ./install.sh`.

`libcam_fltk` will now be available via the `Other` menu in the Raspberry Pi Start menu. The `Other` menu may not appear right away: try logging out and logging in to force the menu to refresh.

**Requirements**

libcam_fltk is confirmed to work with the March 3, 2022 version of libcamera. You will want to verify you have the necessary version, via `apt search libcamera0`:
`libcamera0/stable,now 0~git20220303+e68e0f1e-1 arm64 [installed,automatic]`

You can use `sudo apt update` and `sudo apt install libcamera0` to get the latest version of libcamera. See the "Known Limitations" page for more information.


