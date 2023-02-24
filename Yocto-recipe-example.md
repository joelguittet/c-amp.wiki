# Yocto recipe example

The following Yocto recipe `amp_0.3.1.bb` can be used to build and install amp on an embedded device. It depends of cjson recipe.

```
DESCRIPTION = "Abstract message protocol in C"
AUTHOR = "Joel Guittet"
HOMEPAGE = "https://github.com/joelguittet/c-amp"
SECTION = "libs"
LICENSE = "MIT"
LIC_FILES_CHKSUM = "file://LICENSE;md5=d6213ded11c7e97f3ef6e8fe5e5b7052"

inherit cmake pkgconfig

PR = "r2"

S = "${WORKDIR}/git"

# Dependencies
DEPENDS_${PN} = "cjson"
RDEPENDS_${PN} += "cjson"
do_compile[depends] = "cjson:do_populate_sysroot"

# Flags
CFLAGS += " -I${STAGING_DIR_TARGET}/usr/include/cjson/"
CXXFLAGS += " -I${STAGING_DIR_TARGET}/usr/include/cjson/"

# Sources
SRC_URI = " \
    git://github.com/joelguittet/c-amp.git;tag=${PV}-${PR} \
"

BBCLASSEXTEND = "native nativesdk"
```