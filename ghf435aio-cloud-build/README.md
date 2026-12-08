# GHF435AIO cloud build

1. Create a new GitHub repository and upload everything in this folder
   (keep the `.github/workflows/build.yml` path and the `patches/` folder).
2. Open the repository's **Actions** tab, choose **Build JHEMCU-GHF435AIO
   ArduCopter**, then **Run workflow**.
3. When it finishes, download the `ghf435aio-arducopter` artifact: it holds
   `arducopter_with_bl.hex`, `arducopter.apj` and the build log inputs.

To change the firmware, edit or add patch files in `patches/ardupilot`
(applied with `git am`, in filename order) or `patches/chibios`, then run the
workflow again.

Status: the workflow is untested. The patches are the unmodified v1 series, so
the first build reproduces v1 (stuck in the bootloader). A fix has to be made
in the patches.
