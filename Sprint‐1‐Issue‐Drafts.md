# Sprint 1 issue worksheets

Create each issue in the official Classroom repository and assign it to your own GitHub account. Adapt the scope and hour estimates to your plan. These are proposed task descriptions, not reports of completed work.

## Issue 1 — Prepare Yocto build environment
**Estimated effort:** 3 hours  
**Sprint:** 1  
**Status:** Todo  
**Blockers:** None currently identified.

### Scope
Prepare the Linux build host, required packages, source checkout and consistent build configuration.

### Definition of Done
- [ ] Record host OS, Yocto branch/revision and prerequisite installation.
- [ ] Initialize the build environment without errors.
- [ ] Record reproducible setup commands in the repository.

## Issue 2 — Configure BeagleBone Black BSP and build a baseline Linux image
**Estimated effort:** 5 hours  
**Sprint:** 1  
**Status:** Todo  
**Blocked by:** ISSUE_1_URL

### Scope
Select the BeagleBone Black reference machine and build a bootable baseline system image. Keep the target configuration separate from emulator builds.

### Definition of Done
- [ ] Record the selected machine and Yocto/BSP revisions in the repository.
- [ ] Complete the image build and record the build command and output artifact path.
- [ ] Confirm the resulting image includes the required networking support.

## Issue 3 — Boot the baseline image on BeagleBone Black Rev C
**Estimated effort:** 2 hours  
**Sprint:** 1  
**Status:** Todo  
**Blocked by:** ISSUE_2_URL

### Scope
Write the correct image to removable microSD media, boot the device, and validate device identity. Verify the target disk before writing any image to avoid erasing other data.

### Definition of Done
- [ ] Boot the physical BeagleBone Black successfully from the prepared microSD.
- [ ] Confirm Linux console access and record board identity and kernel version.
- [ ] Attach actual boot evidence and document any hardware blockers.

## Issue 4 — Validate Ethernet and remote connectivity
**Estimated effort:** 2 hours  
**Sprint:** 1  
**Status:** Todo  
**Blocked by:** ISSUE_3_URL

### Scope
Connect the board to a trusted local Ethernet network, identify its network address and establish communication from the development PC.

### Definition of Done
- [ ] Verify board network interface status and configured IP address.
- [ ] Demonstrate PC-to-board communication and establish SSH or document the verified console access route.
- [ ] Record the actual verification commands and results.
