# Odroid N2(+) kernel

This is a fork of Odroid N2+ kernel located at [https://github.com/hardkernel/linux.git](https://github.com/hardkernel/linux.git).
The branch is odroidg12-4.9.y.

For this kernel I applied the following changes:

- Added CoreElec's media and media_modules branches which replace the Odroid kernel branches
- Back-ported HDMI driver to get rid of several compile warnings
- Activated _amvideocap_ device. This device can be used with hyperion to grab pictures of the video decoder
- A working _.config_ is included. Kernel should be compiled and installed as described in [https://wiki.odroid.com/odroid-n2/software/building_kernel](https://wiki.odroid.com/odroid-n2/software/building_kernel).

# CoreElec chroot environment

This kernel can also be used to run CE in a chroot environment. https://github.com/beta68/ce_chroot provides a script to install CE in a chroot environment automatically.