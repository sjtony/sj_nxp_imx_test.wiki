Welcome to the sj_nxp_imx_test wiki!
The procedure to make linux distro for i.MX  

OTE: Fetching uninative binary shim http://downloads.yoctoproject.org/releases/uninative/3.9/x86_64-nativesdk-libc-3.9.tar.xz;sha256sum=3dd82c3fbdb59e87bf091c3eef555a05fae528eeda3083828f76cd4deaceca8b (will check PREMIRRORS first)
Initialising tasks: 100% |##################################################################################################################################################################| Time: 0:00:07
Sstate summary: Wanted 4803 Local 0 Mirrors 0 Missed 4803 Current 0 (0% match, 0% complete)
NOTE: Executing Tasks
WARNING: libcap-ng-0.8.3-r0 do_fetch: Failed to fetch URL https://people.redhat.com/sgrubb/libcap-ng/libcap-ng-0.8.3.tar.gz, attempting MIRRORS if available
WARNING: vulkan-headers-1.2.182.0-r0 do_fetch: Failed to fetch URL git://github.com/KhronosGroup/Vulkan-Headers.git;branch=master;protocol=https, attempting MIRRORS if available
WARNING: vulkan-loader-1.2.182.0-r0 do_fetch: Failed to fetch URL git://github.com/KhronosGroup/Vulkan-Loader.git;protocol=https;branch=master, attempting MIRRORS if available
WARNING: lzo-native-2.10-r0 do_fetch: Failed to fetch URL http://www.oberhumer.com/opensource/lzo/download/lzo-2.10.tar.gz, attempting MIRRORS if available
WARNING: lzop-native-1.04-r0 do_fetch: Failed to fetch URL http://www.lzop.org/download/lzop-1.04.tar.gz, attempting MIRRORS if available
WARNING: tpm2-tss-4.0.1-r0 do_configure: QA Issue: tpm2-tss: invalid PACKAGECONFIG: vendor [invalid-packageconfig]
NOTE: No reply from server in 30s
NOTE: No reply from server in 30s
Timeout while waiting for a reply from the bitbake server (60s)
