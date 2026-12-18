# Maintainer: Peter Jung ptr1337 <admin@ptr1337.dev>
# Maintainer: Vasiliy Stelmachenok <ventureo@cachyos.org>
# Contributor: Piotr Gorski <piotrgorski@cachyos.org>
# Contributor: Jan Alexander Steffens (heftig) <jan.steffens@gmail.com>
# Contributor: Tobias Powalowski <tpowa@archlinux.org>
# Contributor: Thomas Baechler <thomas@archlinux.org>

### BUILD OPTIONS
# Set these variables to ANYTHING that is not null or choose proper variable to enable them

### Selecting CachyOS config
: "${_cachy_config:=yes}"

### Selecting the CPU scheduler
# ATTENTION - only one of the following values can be selected:
# 'bore' - select 'Burst-Oriented Response Enhancer'
# 'bmq' - select 'BMQ Scheduler'
# 'hardened' - select 'BORE Scheduler hardened' ## kernel with hardened config and hardening patches with the bore scheduler
# 'cachyos' - select 'CachyOS Default Scheduler (EEVDF)'
# 'eevdf' - select 'EEVDF Scheduler'
# 'rt' - select EEVDF, but includes a series of realtime patches
# 'rt-bore' - select Burst-Oriented Response Enhancer, but includes a series of realtime patches
: "${_cpusched:=cachyos}"

### Tweak kernel options prior to a build via nconfig
: "${_makenconfig:=no}"

### Tweak kernel options prior to a build via xconfig
: "${_makexconfig:=no}"

# Compile ONLY used modules to VASTLYreduce the number of modules built
# and the build time.
#
# To keep track of which modules are needed for your specific system/hardware,
# give module_db script a try: https://aur.archlinux.org/packages/modprobed-db
# This PKGBUILD read the database kept if it exists
#
# More at this wiki page ---> https://wiki.archlinux.org/index.php/Modprobed-db
: "${_localmodcfg:=no}"

# Path to the list of used modules
: "${_localmodcfg_path:="$XDG_DATA_HOME/modprobed-db/modprobed.db"}"


# Use the current kernel's .config file
# Enabling this option will use the .config of the RUNNING kernel rather than
# the ARCH defaults. Useful when the package gets updated and you already went
# through the trouble of customizing your config options.  NOT recommended when
# a new kernel is released, but again, convenient for package bumps.
: "${_use_current:=no}"

### Enable KBUILD_CFLAGS -O3
: "${_cc_harder:=yes}"

### Set performance governor as default
: "${_per_gov:=no}"

### Enable TCP_CONG_BBR3
: "${_tcp_bbr3:=no}"

### Running with a 1000HZ, 750Hz, 600 Hz, 500Hz, 300Hz, 250Hz and 100Hz tick rate
: "${_HZ_ticks:=1000}"

## Choose between periodic, idle or full
### Full tickless can give higher performances in various cases but, depending on hardware, lower consistency.
: "${_tickrate:=full}"

## Choose between full, lazy or dynamic
# Full: Makes all non-critical kernel code preemptible to reduce latency
# Lazy: Same as full but instead of preempting immediately it waits for signals from the scheduler
#       in an attempt to boost throughput.
#       In practice, this doesn't seem to perform well as both throughput and latency suffer
#       compared to full.
: "${_preempt:=full}"

### Transparent Hugepages
# ATTENTION - one of two predefined values should be selected!
# 'always' - always enable THP
# 'madvise' - madvise, prevent applications from allocating more memory resources than necessary
# More infos here:
# https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/performance_tuning_guide/sect-red_hat_enterprise_linux-performance_tuning_guide-configuring_transparent_huge_pages
: "${_hugepage:=always}"

# CPU compiler optimizations - Defaults to native if left empty
# - "native" (use compiler autodetection)
# - "zen4" (Use znver4 compiler optimizations)
# - "generic" (kernel's default - to share the package between machines with different CPU µarch as long as they are x86-64)
: "${_processor_opt:=}"

# Clang LTO mode, only available with the "llvm" compiler - options are "none", "full" or "thin".
# ATTENTION - one of three predefined values should be selected!
# "full: uses 1 thread for Linking, slow and uses more memory, theoretically with the highest performance gains."
# "thin: uses multiple threads, faster and uses less memory, may have a lower runtime performance than Full."
# "thin-dist: Similar to thin, but uses a distributed model rather than in-process: https://discourse.llvm.org/t/rfc-distributed-thinlto-build-for-kernel/85934"
# "none: disable LTO
: "${_use_llvm_lto:=thin}"

# Use suffix -lto only when requested by the user
# yes - enable -lto suffix
# no - disable -lto suffix
# https://github.com/CachyOS/linux-cachyos/issues/36
: "${_use_lto_suffix:=no}"

# Use suffix -gcc when requested by the user
# Enabled by default to show the difference between LTO kernels and GCC kernels
: "${_use_gcc_suffix:=yes}"

# KCFI is a proposed forward-edge control-flow integrity scheme for
# Clang, which is more suitable for kernel use than the existing CFI
# scheme used by CONFIG_CFI_CLANG. kCFI doesn't require LTO, doesn't
# alter function references to point to a jump table, and won't break
# function address equality.
: "${_use_kcfi:=no}"

# Build the zfs module in to the kernel
# WARNING: The ZFS module doesn't build with selected RT sched due to licensing issues.
# If you use ZFS, refrain from building the RT kernel
: "${_build_zfs:=yes}"

# Builds the open nvidia module and package it into a own base
# This does replace the requirement of nvidia-open-dkms
# Use this only if you have Turing+ GPU
: "${_build_nvidia_open:=yes}"

# Builds the closed nvidia module of the 580xx legacy driver and package it into a own base
# This does replace the requirement of nvidia-580xx-dkms
# Use this for Maxwell, Pascal and Volta GPUs
: "${_build_nvidia_580xx:=yes}"

# Builds the r8125 module and package it into its own package
# Replaces requirement for r8125-dkms
# rtltool is removed, it gives root raw write access to the PCI config space
# and MMIO registers of the NIC, which lockdown is meant to prevent
: "${_build_r8125:=yes}"

# Build a debug package with non-stripped vmlinux
: "${_build_debug:=no}"

# Easy Anti-Cheat Linux v2 compatible configuration
# https://onlineservices.epicgames.com/news/introducing-easy-anti-cheat-linux-v2
# Forces lockdown integrity mode, disables hibernation, enables the IOMMU on
# Intel and AMD and enforces module signatures.
# Out-of-tree modules have to be built from this PKGBUILD (see _build_nvidia_open,
# _build_nvidia_580xx and _build_r8125),
# DKMS modules will not load.
# The EAC boot entry has to set these on the kernel command line, EAC checks
# the measured command line for them:
#   lockdown=integrity lsm=landlock,lockdown,yama,integrity,bpf
#   iommu.passthrough=0 intel_iommu=on module.sig_enforce=1
#   sysctl.kernel.kexec_load_disabled=1
: "${_eac:=yes}"

# Sign the kernel image for Secure Boot with sbsign.
# Both have to be set. With _eac enabled, the build stops without them, so that
# no unsigned EAC kernel gets packaged.
# Only images signed with a key on Epic's well-known list pass the EAC checks.
# The signing certificate is expected in the Secure Boot db, e.g. enrolled with
# "sbctl enroll-keys -m -f -c", or as a MOK when booting via shim.
# _eac_sbsign_key is either a PEM key file or a PKCS#11 URI of a key on a
# hardware token, e.g. "pkcs11:token=CachyOS;object=signing;type=private".
# PKCS#11 keys are loaded through the libp11 OpenSSL provider,
# PKCS11_MODULE_PATH selects the token's module (default: p11-kit-proxy).
# The PIN is asked for on the terminal.
: "${_eac_sbsign_key:=}"
: "${_eac_sbsign_cert:=}"

# Enable AUTOFDO_CLANG for the first compilation to create a kernel, which can be used for profiling
# Workflow:
# https://cachyos.org/blog/2411-kernel-autofdo/
# 1. Compile Kernel with _autofdo=yes and _build_debug=yes
# 2. Boot the kernel in QEMU or on your system, see Workload
# 3. Profile the kernel and convert the profile, see Generating the Profile for AutoFDO
# 4. Put the profile beside the PKGBUILD and set _autofdo_profile_name to its filename.
# 5. Run updpkgsums with the same options as makepkg whenever profile inputs change.
: "${_autofdo:=no}"

# Name for the AutoFDO profile
: "${_autofdo_profile_name:=}"

# Propeller on top of AutoFDO
# 1. Keep the AutoFDO profile and _build_debug=yes. Enable _propeller=yes.
# 2. Boot the training kernel and record the workload again without perf record -z.
# 3. From the PKGBUILD directory, use the matching training kernel's vmlinux:
#    generate_propeller_profiles --binary=/usr/src/debug/linux-cachyos-eac/vmlinux \
#        --profile=propeller.data --cc_profile=propeller_cc_profile.txt \
#        --ld_profile=propeller_ld_profile.txt
# 4. Set _propeller_profiles=yes to require both files, run updpkgsums and rebuild
#    with the same AutoFDO profile. Use makepkg without -e to stage new files.
: "${_propeller:=no}"

# auto uses a complete pair beside the PKGBUILD and trains if both are absent.
# Use no to retrain with old files present, or yes to require both files.
: "${_propeller_profiles:=auto}"

# ATTENTION: Do not modify after this line
_is_lto_kernel() {
    [[ "$_use_llvm_lto" = "thin" || "$_use_llvm_lto" = "full"  || "$_use_llvm_lto" = "thin-dist" ]]
    return $?
}

_is_ci_build() {
    [[ -n "$CI" || -n "$GITHUB_RUN_ID" ]]
    return $?
}

_die() { error "$@" ; exit 1; }

if _is_lto_kernel && [ "$_use_lto_suffix" = "yes"  ]; then
    _pkgsuffix=cachyos-eac-lto
elif ! _is_lto_kernel && [ "$_use_gcc_suffix" = "yes" ]; then
    _pkgsuffix=cachyos-eac-gcc
else
    _pkgsuffix=cachyos-eac
fi

pkgbase="linux-$_pkgsuffix"
_major=7.3
_minor=9
#_minorc=$((_minor+1))
#_rcver=rc8
pkgver=${_major}.${_minor}
_tagrel=1
pkgrel=2
_srcname=cachyos-${_major}.${_minor}-${_tagrel}
pkgdesc='Linux EEVDF + LTO Cachy Sauce Kernel by CachyOS configured for Easy Anti-Cheat Linux v2'
_kernver="$pkgver-$pkgrel"
_kernuname="${pkgver}-${_pkgsuffix}"
arch=('x86_64')
url="https://github.com/CachyOS/linux-cachyos"
license=('GPL-2.0-only')
options=('!strip' '!debug' '!lto')
makedepends=(
  bc
  binutils
  cpio
  gettext
  glibc
  libelf
  libgcc
  openssl
  pahole
  perl
  python
  rust
  rust-bindgen
  rust-src
  tar
  xxhash
  xz
  zlib
  zstd
)

_patchsource="https://raw.githubusercontent.com/cachyos/kernel-patches/master/${_major}"
_nv_ver=620.85.02
_nv_pkg="NVIDIA-Linux-x86_64-${_nv_ver}"
_nv_open_pkg="NVIDIA-kernel-module-source-${_nv_ver}"
_nv_580xx_ver=580.196.11
_nv_580xx_pkg="NVIDIA-Linux-x86_64-${_nv_580xx_ver}"
source=(
    "https://github.com/CachyOS/linux/releases/download/${_srcname}/${_srcname}.tar.gz"{,.asc}
    "config"
)
validpgpkeys=(
  E18447AC260021D31F3FF6C4C8A2A4774B8B63C4  # Eric Naim <dnaim@cachyos.org>
  E8B9AA39F054E30E8290D492C3C4820857F654FE  # Peter Jung <admin@ptr1337.dev>
  FA8F4EED8E0A3C02E087A18E886DC30D41BCA90F  # Peter Jung <ptr1337@cachyos.org>
)

# LLVM makedepends
if _is_lto_kernel; then
    # pahole needs the --lang_exclude fix for merged LTO CUs to generate
    # BTF for Rust modules
    makedepends+=(clang llvm lld 'pahole>=1:1.32-2')
    source+=("${_patchsource}/misc/dkms-clang.patch")
    BUILD_FLAGS=(
        CC=clang
        LD=ld.lld
        LLVM=1
        LLVM_IAS=1
    )
fi

# WARNING The ZFS module doesn't build with selected RT sched due to licensing issues.
if [[ "$_cpusched" = "rt" || "$_cpusched" = "rt-bore" ]]; then
    unset _build_zfs
fi

# ZFS support
if [ "$_build_zfs" = "yes" ]; then
    makedepends+=(git)
    source+=("git+https://github.com/cachyos/zfs.git#commit=ee9e4c47d2e1693b5c74ddceda8b528be3870b73")
fi


if [ "$_build_nvidia_open" = "yes" ]; then
    source+=("https://download.nvidia.com/XFree86/${_nv_open_pkg%"-$_nv_ver"}/${_nv_open_pkg}.tar.xz"
             "${_patchsource}/misc/nvidia/0001-fix-dsc-correct-RC-parameter-tables-to-match-VESA-DS.patch"
             "${_patchsource}/misc/nvidia/0002-fix-dp-add-Bigscreen-Beyond-VR-headset-to-WAR-databa.patch"
             "${_patchsource}/misc/nvidia/0006-fix-rmapi-insert-DMA-mapping-before-DevMemoryTable-e.patch")
fi

if [ "$_build_nvidia_580xx" = "yes" ]; then
    source+=("https://us.download.nvidia.com/XFree86/Linux-x86_64/${_nv_580xx_ver}/${_nv_580xx_pkg}.run"
             "${_patchsource}/misc/nvidia-580xx/0001-Enable-atomic-kernel-modesetting-by-default.patch"
             "${_patchsource}/misc/nvidia-580xx/0002-fix-hw-cursor-kde.patch"
             "${_patchsource}/misc/nvidia-580xx/0005-uvm-Guard-bottom-half-queue-flush-on-suspend.patch")
fi

if [[ $_autofdo = yes || $_propeller = yes ]] && ! _is_lto_kernel; then
    _die "AutoFDO and Propeller require a Clang build. Set _use_llvm_lto=thin."
fi

# Keep the selected profiles in source so makepkg verifies their checksums.
_profile_files=()
if [[ $_autofdo = yes && -n $_autofdo_profile_name ]]; then
    _profile_files+=("$_autofdo_profile_name")
fi

if [[ $_propeller = yes ]]; then
    case "$_propeller_profiles" in
        auto)
            if [[ -e propeller_cc_profile.txt || -e propeller_ld_profile.txt ||
                  -L propeller_cc_profile.txt || -L propeller_ld_profile.txt ]]; then
                _propeller_profiles=yes
            else
                _propeller_profiles=no
            fi ;;
        yes|no) ;;
        *) _die "Set _propeller_profiles to auto, yes or no." ;;
    esac
    if [[ $_propeller_profiles = yes ]]; then
        _profile_files+=(propeller_cc_profile.txt propeller_ld_profile.txt)
    fi
elif [[ $_propeller_profiles = yes ]]; then
    _die "Set _propeller=yes to use Propeller profiles."
fi

for _profile in "${_profile_files[@]}"; do
    [[ $_profile != */* ]] || _die "Use a profile filename beside the PKGBUILD: $_profile"
    [[ -f $_profile && -r $_profile && -s $_profile ]] ||
        _die "Missing, unreadable or empty profile beside the PKGBUILD: $_profile"
    source+=("$_profile")
done

_eac_sbsign_args=()
if [ -n "$_eac_sbsign_key" ] && [ -n "$_eac_sbsign_cert" ]; then
    [ -e "$_eac_sbsign_cert" ] || _die "Failed to find file ${_eac_sbsign_cert}"
    _eac_sbsign_cert="$(realpath "$_eac_sbsign_cert")"
    if [[ "$_eac_sbsign_key" = pkcs11:* ]]; then
        # OpenSSL 4 dropped ENGINEs, use the libp11 provider. Loading a
        # provider explicitly disables the implicit default one, so load both.
        _eac_sbsign_args=(--provider default --provider pkcs11prov)
        makedepends+=(libp11)
    else
        [ -e "$_eac_sbsign_key" ] || _die "Failed to find file ${_eac_sbsign_key}"
        _eac_sbsign_key="$(realpath "$_eac_sbsign_key")"
    fi
    makedepends+=(sbsigntools)
fi

if [ "$_build_r8125" = "yes" ]; then
    source+=("git+https://github.com/aravance/r8125.git#commit=7ae458895545f023fc27d8f3d1385e21b6b581cf"
             "${_patchsource}/misc/r8125/0001-Remove-rtltool.patch")
fi

## List of CachyOS schedulers
case "$_cpusched" in
    bore|rt-bore|hardened) # CachyOS Scheduler (BORE)
        source+=("${_patchsource}/sched/0001-bore-cachy.patch");;&
    bmq) ## Project C Scheduler
        source+=("${_patchsource}/sched/0001-prjc-cachy.patch");;
    hardened) ## Hardened Patches
        source+=("${_patchsource}/misc/0001-hardened.patch");;
    rt|rt-bore) ## RT patches
        source+=("${_patchsource}/misc/0001-rt-i915.patch");;
esac

export KBUILD_BUILD_HOST=cachyos
export KBUILD_BUILD_USER="$pkgbase"
export KBUILD_BUILD_TIMESTAMP="$(date -Ru${SOURCE_DATE_EPOCH:+d @$SOURCE_DATE_EPOCH})"


prepare() {
    if [ "$_eac" = "yes" ] && { [ -z "$_eac_sbsign_key" ] || [ -z "$_eac_sbsign_cert" ]; }; then
        _die "_eac_sbsign_key and _eac_sbsign_cert have to be set, an unsigned kernel does not pass the Easy Anti-Cheat checks"
    fi

    if [ "$_build_nvidia_580xx" = "yes" ]; then
        sh "${_nv_580xx_pkg}.run" --extract-only
    fi

    cd "$_srcname"

    echo "Setting version..."
    echo "-$pkgrel" > localversion.10-pkgrel
    echo "${pkgbase#linux}" > localversion.20-pkgname

    local src
    for patch in "${source[@]}"; do
        patch="${patch%%::*}"
        src="${patch##*/}"
        src="${src%.zst}"
        [[ $src = *.patch ]] || continue
        echo "Applying patch $src..."
        if [[ "$patch" == "${_patchsource}"/misc/nvidia/* ]]; then
            patch -Np1 < "../$src" -d "${srcdir}/${_nv_open_pkg}"
        elif [[ "$patch" == "${_patchsource}"/misc/nvidia-580xx/* ]]; then
            patch -Np1 < "../$src" -d "${srcdir}/${_nv_580xx_pkg}/kernel"
        elif [[ "$patch" == "${_patchsource}"/misc/r8125/* ]]; then
            patch -Np1 < "../$src" -d "${srcdir}/r8125"
        else
            patch -Np1 < "../$src"
        fi
    done

    echo "Setting config..."
    cp ../config .config

    ### Select CPU optimization
    if [ -n "$_processor_opt" ]; then
        MARCH="${_processor_opt^^}"

        case "$MARCH" in
            GENERIC_V[1-4]) scripts/config -e GENERIC_CPU -d MZEN4 -d X86_NATIVE_CPU \
                --set-val X86_64_VERSION "${MARCH//GENERIC_V}";;
            ZEN4) scripts/config -d GENERIC_CPU -e MZEN4 -d X86_NATIVE_CPU;;
            NATIVE) scripts/config -d GENERIC_CPU -d MZEN4 -e X86_NATIVE_CPU;;
        esac
    else
        scripts/config -d GENERIC_CPU -d MZEN4 -e X86_NATIVE_CPU
    fi

    ### Selecting CachyOS config
    if [ "$_cachy_config" = "yes" ]; then
        echo "Enabling CachyOS config..."
        scripts/config -e CACHY
    fi

    ### Selecting the CPU scheduler
    case "$_cpusched" in
        cachyos|bore|hardened) scripts/config -e SCHED_BORE;;
        bmq) scripts/config -e SCHED_ALT -e SCHED_BMQ;;
        eevdf) ;;
        rt) scripts/config -e PREEMPT_RT;;
        rt-bore) scripts/config -e SCHED_BORE -e PREEMPT_RT;;
        *) _die "The value $_cpusched is invalid. Choose the correct one again.";;
    esac

    echo "Selecting ${_cpusched^^} CPU scheduler..."

    ### Enable KCFI
    if [ "$_use_kcfi" = "yes" ]; then
        echo "Enabling kCFI"
        scripts/config -e CFI
    fi

    ### Select LLVM level
    case "$_use_llvm_lto" in
        thin) scripts/config -e LTO_CLANG_THIN;;
        thin-dist) scripts/config -e LTO_CLANG_THIN_DIST;;
        full) scripts/config -e LTO_CLANG_FULL;;
        none) scripts/config -e LTO_NONE;;
        *) _die "The value '$_use_llvm_lto' is invalid. Choose the correct one again.";;
    esac

    echo "Selecting '$_use_llvm_lto' LLVM level..."

    echo "Enabling QR Code Panic"
    scripts/config --set-str DRM_PANIC_SCREEN qr_code -e DRM_PANIC_SCREEN_QR_CODE \
        --set-str DRM_PANIC_SCREEN_QR_CODE_URL https://panic.archlinux.org/panic_report# \
        --set-val CONFIG_DRM_PANIC_SCREEN_QR_VERSION 40

    ### Select tick rate
    case "$_HZ_ticks" in
        100|250|500|600|750|1000)
            scripts/config -d HZ_300 -e "HZ_${_HZ_ticks}" --set-val HZ "${_HZ_ticks}";;
        300)
            scripts/config -e HZ_300 --set-val HZ 300;;
        *)
            _die "The value $_HZ_ticks is invalid. Choose the correct one again."
    esac

    echo "Setting tick rate to ${_HZ_ticks}Hz..."

    ### Select performance governor
    if [ "$_per_gov" = "yes" ]; then
        echo "Setting performance governor..."
        scripts/config -d CPU_FREQ_DEFAULT_GOV_SCHEDUTIL \
            -e CPU_FREQ_DEFAULT_GOV_PERFORMANCE
    fi

    ### Select tick type
    case "$_tickrate" in
        periodic) scripts/config -d NO_HZ_IDLE -d NO_HZ_FULL -d NO_HZ -d NO_HZ_COMMON -e HZ_PERIODIC;;
        idle) scripts/config -d HZ_PERIODIC -d NO_HZ_FULL -e NO_HZ_IDLE  -e NO_HZ -e NO_HZ_COMMON;;
        full) scripts/config -d HZ_PERIODIC -d NO_HZ_IDLE -d CONTEXT_TRACKING_FORCE -e NO_HZ_FULL_NODEF -e NO_HZ_FULL -e NO_HZ -e NO_HZ_COMMON -e CONTEXT_TRACKING;;
        *) _die "The value '$_tickrate' is invalid. Choose the correct one again.";;
    esac

    echo "Selecting '$_tickrate' tick type..."

    ### Select preempt type

    # We should not set up the PREEMPT for RT kernels
    if [[ "$_cpusched" != "rt" && "$_cpusched" != "rt-bore" ]]; then
        case "$_preempt" in
            full) scripts/config -e PREEMPT -d PREEMPT_LAZY;;
            lazy) scripts/config -d PREEMPT -e PREEMPT_LAZY;;
            *) _die "The value '$_preempt' is invalid. Choose the correct one again.";;
        esac

        echo "Selecting '$_preempt' preempt type..."
    fi

    ### Enable O3
    if [ "$_cc_harder" = "yes" ]; then
        echo "Enabling KBUILD_CFLAGS -O3..."
        scripts/config -d CC_OPTIMIZE_FOR_PERFORMANCE \
            -e CC_OPTIMIZE_FOR_PERFORMANCE_O3
    fi

    ### CI-only stuff
    if _is_ci_build; then
        echo "Detected build inside CI"

        scripts/config \
            -d CC_OPTIMIZE_FOR_PERFORMANCE_O3 \
            -e CC_OPTIMIZE_FOR_SIZE \
            -d DEBUG_KERNEL \
            -e DEBUG_INFO_REDUCED
    fi

    ### Enable bbr3
    if [ "$_tcp_bbr3" = "yes" ]; then
        echo "Disabling TCP_CONG_CUBIC..."
        scripts/config -m TCP_CONG_CUBIC \
            -d DEFAULT_CUBIC \
            -e TCP_CONG_BBR \
            -e DEFAULT_BBR \
            --set-str DEFAULT_TCP_CONG bbr \
            -m NET_SCH_FQ_CODEL \
            -e NET_SCH_FQ \
            -d CONFIG_DEFAULT_FQ_CODEL \
            -e CONFIG_DEFAULT_FQ
    fi

    ### Select THP
    case "$_hugepage" in
        always) scripts/config -d TRANSPARENT_HUGEPAGE_MADVISE -e TRANSPARENT_HUGEPAGE_ALWAYS;;
        madvise) scripts/config -d TRANSPARENT_HUGEPAGE_ALWAYS -e TRANSPARENT_HUGEPAGE_MADVISE;;
        *) _die "The value '$_hugepage' is invalid. Choose the correct one again.";;
    esac

    echo "Selecting '$_hugepage' TRANSPARENT_HUGEPAGE config..."

    ### Easy Anti-Cheat Linux v2 requirements
    if [ "$_eac" = "yes" ]; then
        echo "Applying Easy Anti-Cheat Linux v2 configuration..."

        # Lockdown in integrity mode, armed before early params are parsed
        # BPF LSM has to be active for the anti-cheat eBPF programs
        scripts/config -e SECURITY_LOCKDOWN_LSM \
            -e SECURITY_LOCKDOWN_LSM_EARLY \
            -d LOCK_DOWN_KERNEL_FORCE_NONE \
            -e LOCK_DOWN_KERNEL_FORCE_INTEGRITY \
            -d LOCK_DOWN_KERNEL_FORCE_CONFIDENTIALITY \
            -e BPF_LSM

        # Signed modules only, trusting nothing but keys built into the kernel.
        # MOKs must not be able to sign modules, they would allow user built
        # modules to load under lockdown.
        scripts/config -e MODULE_SIG -e MODULE_SIG_ALL -e MODULE_SIG_FORCE \
            -d INTEGRITY_MACHINE_KEYRING \
            -e SECONDARY_TRUSTED_KEYRING_SIGNED_BY_BUILTIN

        # Lockdown blocks hibernation anyway
        scripts/config -d HIBERNATION

        # ACPI tables from the initramfs are loaded before the lockdown hook is
        # registered, so lockdown does not stop them. The initramfs is not signed.
        scripts/config -d ACPI_TABLE_UPGRADE

        # IOMMU enabled with DMA translation, no passthrough. The ACS override
        # would split IOMMU groups that the hardware does not isolate.
        scripts/config -e INTEL_IOMMU_DEFAULT_ON \
            -d IOMMU_DEFAULT_PASSTHROUGH \
            -d PCI_ACS_OVERRIDE

        # SBAT section for shim based Secure Boot revocation
        printf '%s\n' \
            'sbat,1,SBAT Version,sbat,1,https://github.com/rhboot/shim/blob/main/SBAT.md' \
            "linux,1,The Linux Developers,linux,${pkgver},https://www.kernel.org" \
            "linux.cachyos,1,CachyOS,${pkgbase},${pkgver}-${pkgrel},https://cachyos.org" \
            > "${srcdir}/sbat.csv"
        scripts/config --set-str EFI_SBAT_FILE "${srcdir}/sbat.csv"

        grep -q '^CONFIG_LSM=".*bpf' .config || _die "CONFIG_LSM does not contain bpf"
    fi

    ### Optionally use running kernel's config
    # code originally by nous; http://aur.archlinux.org/packages.php?ID=40191
    if [ "$_use_current" = "yes" ]; then
        if [[ -s /proc/config.gz ]]; then
            echo "Extracting config from /proc/config.gz..."
            # modprobe configs
            zcat /proc/config.gz > ./.config
        else
            warning "Your kernel was not compiled with IKPROC!"
            warning "You cannot read the current config!"
            warning "Aborting!"
            exit
        fi
    fi

    ### Optionally load needed modules for the make localmodconfig
    # See https://aur.archlinux.org/packages/modprobed-db
    if [ "$_localmodcfg" = "yes" ]; then
        if [ -e "$_localmodcfg_path" ]; then
            echo "Running Steven Rostedt's make localmodconfig now"
            make "${BUILD_FLAGS[@]}" LSMOD="${_localmodcfg_path}" localmodconfig
        else
            _die "No modprobed.db data found"
        fi
    fi

    # Apply requested profiling options after importing or pruning the config.
    if [ "$_autofdo" = "yes" ]; then
        scripts/config -e AUTOFDO_CLANG
    fi
    if [ "$_propeller" = "yes" ]; then
        scripts/config -e PROPELLER_CLANG
    fi

    ### Rewrite configuration
    echo "Rewrite configuration..."
    make "${BUILD_FLAGS[@]}" prepare
    yes "" | make "${BUILD_FLAGS[@]}" config >/dev/null
    diff -u ../config .config || :

    ### Verify the Easy Anti-Cheat configuration survived the config rewrite
    if [ "$_eac" = "yes" ]; then
        local opt
        for opt in LOCK_DOWN_KERNEL_FORCE_INTEGRITY SECURITY_LOCKDOWN_LSM_EARLY BPF_LSM \
                   MODULE_SIG_FORCE INTEL_IOMMU_DEFAULT_ON; do
            grep -q "^CONFIG_${opt}=y" .config || _die "CONFIG_${opt} is not enabled"
        done
        for opt in HIBERNATION IOMMU_DEFAULT_PASSTHROUGH INTEGRITY_MACHINE_KEYRING \
                   ACPI_TABLE_UPGRADE; do
            if grep -q "^CONFIG_${opt}=y" .config; then
                _die "CONFIG_${opt} is still enabled"
            fi
        done
    fi

    ### Prepared version
    make -s kernelrelease > version
    echo "Prepared $pkgbase version $(<version)"

    ### Running make nconfig
    [ "$_makenconfig" = "yes" ] && make "${BUILD_FLAGS[@]}" nconfig

    ### Running make xconfig
    [ "$_makexconfig" = "yes" ] &&  make "${BUILD_FLAGS[@]}" xconfig

    ### Save configuration for later reuse
    echo "Save configuration for later reuse..."
    local basedir="$(dirname "$(readlink "${srcdir}/config")")"
    cat .config > "${basedir}/config-${pkgver}-${pkgrel}${pkgbase#linux}"
}

_sign_modules() {
    msg2 "Signing modules in $1"
    local sign_script="${srcdir}/${_srcname}/scripts/sign-file"
    local sign_key="$(grep -Po 'CONFIG_MODULE_SIG_KEY="\K[^"]*' "${srcdir}/${_srcname}/.config")"
    if [[ ! "$sign_key" =~ ^/ ]]; then
        sign_key="${srcdir}/${_srcname}/${sign_key}"
    fi
    local sign_cert="${srcdir}/${_srcname}/certs/signing_key.x509"
    local hash_algo="$(grep -Po 'CONFIG_MODULE_SIG_HASH="\K[^"]*' "${srcdir}/${_srcname}/.config")"

    if [ "$_use_llvm_lto" != "none" ]; then
        local strip_bin="llvm-strip"
    else
        local strip_bin="strip"
    fi

    find "$1" -type f -name '*.ko' -print \
        -exec "${strip_bin}" --strip-debug '{}' \; \
        -exec "${sign_script}" "${hash_algo}" "${sign_key}" "${sign_cert}" '{}' \;
}

build() {
    cd "$_srcname"

    # makepkg -e skips prepare() and source extraction.
    local profile
    for profile in "${_profile_files[@]}"; do
        [[ -f $srcdir/$profile && -r $srcdir/$profile && -s $srcdir/$profile ]] ||
            _die "Missing or invalid $profile in srcdir. Rerun makepkg without -e."
    done
    if [ "$_autofdo" = "yes" ]; then
        grep -qx 'CONFIG_AUTOFDO_CLANG=y' .config || _die "Prepare a kernel with CONFIG_AUTOFDO_CLANG=y."
        if [ -n "$_autofdo_profile_name" ]; then
            echo "Using AutoFDO profile $_autofdo_profile_name..."
            BUILD_FLAGS+=(CLANG_AUTOFDO_PROFILE="${srcdir}/${_autofdo_profile_name}")
        fi
    fi
    if [ "$_propeller" = "yes" ]; then
        grep -qx 'CONFIG_PROPELLER_CLANG=y' .config || _die "Prepare a kernel with CONFIG_PROPELLER_CLANG=y."
        if [ "$_propeller_profiles" = "yes" ]; then
            echo "Using Propeller compiler and linker profiles..."
            BUILD_FLAGS+=(CLANG_PROPELLER_PROFILE_PREFIX="${srcdir}/propeller")
        else
            echo "Building a Propeller training kernel..."
        fi
    fi

    make "${BUILD_FLAGS[@]}" -j"$(nproc)" all

    if ! _is_ci_build; then
        make -C tools/bpf/bpftool vmlinux.h feature-clang-bpf-co-re=1
    fi

    local MODULE_FLAGS=(
       KERNEL_UNAME="${_kernuname}"
       IGNORE_PREEMPT_RT_PRESENCE=1
       SYSSRC="${srcdir}/${_srcname}"
       SYSOUT="${srcdir}/${_srcname}"
    )

    if [ "$_build_nvidia_open" = "yes" ]; then
        cd "${srcdir}/${_nv_open_pkg}"
        MODULE_FLAGS+=(IGNORE_CC_MISMATCH=yes)
        CFLAGS= CXXFLAGS= LDFLAGS= make "${BUILD_FLAGS[@]}" "${MODULE_FLAGS[@]}" -j"$(nproc)" modules
    fi

    if [ "$_build_nvidia_580xx" = "yes" ]; then
        cd "${srcdir}/${_nv_580xx_pkg}/kernel"
        CFLAGS= CXXFLAGS= LDFLAGS= make "${BUILD_FLAGS[@]}" "${MODULE_FLAGS[@]}" -j"$(nproc)" modules
    fi

    if [ "$_build_zfs" = "yes" ]; then
        cd ${srcdir}/"zfs"

        local CONFIGURE_FLAGS=()
        [ "$_use_llvm_lto" != "none" ] && CONFIGURE_FLAGS+=("KERNEL_LLVM=1")

        ./autogen.sh
        sed -i "s|\$(uname -r)|${_kernuname}|g" configure
        ./configure "${CONFIGURE_FLAGS[@]}" --prefix=/usr --sysconfdir=/etc --sbindir=/usr/bin \
            --libdir=/usr/lib --datadir=/usr/share --includedir=/usr/include \
            --with-udevdir=/lib/udev --libexecdir=/usr/lib/zfs --with-config=kernel \
            --with-linux="${srcdir}/$_srcname"
        make "${BUILD_FLAGS[@]}"
    fi

    if [ "$_build_r8125" = "yes" ]; then
        cd "${srcdir}/r8125"
        make "${BUILD_FLAGS[@]}" KERNELDIR="$srcdir/$_srcname" modules
    fi

}

_package() {
    pkgdesc="The $pkgdesc kernel and modules"
    depends=('coreutils' 'kmod' 'initramfs')
    optdepends=('wireless-regdb: to set the correct wireless channels of your country'
                'linux-firmware: firmware images needed for some devices'
                'modprobed-db: Keeps track of EVERY kernel module that has ever been probed - useful for those of us who make localmodconfig'
                'scx-scheds: to use sched-ext schedulers')
    provides=(VIRTUALBOX-GUEST-MODULES WIREGUARD-MODULE KSMBD-MODULE V4L2LOOPBACK-MODULE NTSYNC-MODULE VHBA-MODULE ADIOS-MODULE)

    cd "$_srcname"

    local modulesdir="$pkgdir/usr/lib/modules/$(<version)"

    echo "Installing boot image..."
    # systemd expects to find the kernel here to allow hibernation
    # https://github.com/systemd/systemd/commit/edda44605f06a41fb86b7ab8128dcf99161d2344
    if [ -n "$_eac_sbsign_key" ] && [ -n "$_eac_sbsign_cert" ]; then
        echo "Signing boot image..."
        install -dm755 "$modulesdir"
        sbsign "${_eac_sbsign_args[@]}" --key "$_eac_sbsign_key" --cert "$_eac_sbsign_cert" \
            --output "$modulesdir/vmlinuz" "$(make -s image_name)"
        chmod 644 "$modulesdir/vmlinuz"
    else
        # prepare() already stops here, this covers builds that skip it
        [ "$_eac" = "yes" ] && _die "The kernel image is not signed, it does not pass the Easy Anti-Cheat checks"
        install -Dm644 "$(make -s image_name)" "$modulesdir/vmlinuz"
    fi

    # Used by mkinitcpio to name the kernel
    echo "$pkgbase" | install -Dm644 /dev/stdin "$modulesdir/pkgbase"

    echo "Installing modules..."
    ZSTD_CLEVEL=19 make "${BUILD_FLAGS[@]}" INSTALL_MOD_PATH="$pkgdir/usr" INSTALL_MOD_STRIP=1 \
        DEPMOD=/doesnt/exist  modules_install  # Suppress depmod

    # remove build links
    rm "$modulesdir"/build
}

_package-headers() {
    pkgdesc="Headers and scripts for building modules for the $pkgdesc kernel"
    depends=(binutils
      glibc
      libelf
      libgcc
      openssl
      pahole
      xxhash
      zlib
      zstd
     "${pkgbase}")
    provides=(LINUX-HEADERS)

    if _is_lto_kernel; then
        depends+=(clang llvm lld 'pahole>=1:1.32-2')
    fi

    cd "${_srcname}"
    local builddir="$pkgdir/usr/lib/modules/$(<version)/build"

    echo "Installing build files..."
    install -Dt "$builddir" -m644 .config Makefile Module.symvers System.map \
        localversion.* version vmlinux

    if ! _is_ci_build; then
        install -Dt "$builddir" -m644 tools/bpf/bpftool/vmlinux.h
    fi

    install -Dt "$builddir/kernel" -m644 kernel/Makefile
    install -Dt "$builddir/arch/x86" -m644 arch/x86/Makefile
    cp -t "$builddir" -a scripts
    ln -srt "$builddir" "$builddir/scripts/gdb/vmlinux-gdb.py"

    # required when STACK_VALIDATION is enabled
    install -Dt "$builddir/tools/objtool" tools/objtool/objtool

    # required when DEBUG_INFO_BTF_MODULES is enabled
    if [ -f tools/bpf/resolve_btfids/resolve_btfids ]; then
        install -Dt "$builddir/tools/bpf/resolve_btfids" tools/bpf/resolve_btfids/resolve_btfids
    fi

    echo "Installing headers..."
    cp -t "$builddir" -a include
    cp -t "$builddir/arch/x86" -a arch/x86/include
    install -Dt "$builddir/arch/x86/kernel" -m644 arch/x86/kernel/asm-offsets.s

    install -Dt "$builddir/drivers/md" -m644 drivers/md/*.h
    install -Dt "$builddir/net/mac80211" -m644 net/mac80211/*.h

    # https://bugs.archlinux.org/task/13146
    install -Dt "$builddir/drivers/media/i2c" -m644 drivers/media/i2c/msp3400-driver.h

    # https://bugs.archlinux.org/task/20402
    install -Dt "$builddir/drivers/media/usb/dvb-usb" -m644 drivers/media/usb/dvb-usb/*.h
    install -Dt "$builddir/drivers/media/dvb-frontends" -m644 drivers/media/dvb-frontends/*.h
    install -Dt "$builddir/drivers/media/tuners" -m644 drivers/media/tuners/*.h

    # https://bugs.archlinux.org/task/71392
    install -Dt "$builddir/drivers/iio/common/hid-sensors" -m644 drivers/iio/common/hid-sensors/*.h

    echo "Installing KConfig files..."
    find . -name 'Kconfig*' -exec install -Dm644 {} "$builddir/{}" \;

    # Install .rmeta files if they exist
    if compgen -G "rust/*.rmeta" 1>/dev/null; then
        install -Dt "$builddir/rust" -m644 rust/*.rmeta
    fi

    # Install .so files if they exist
    if compgen -G "rust/*.so" 1>/dev/null; then
        install -Dt "$builddir/rust" rust/*.so
    fi

    # Install generated Rust files
    if [ -d rust/kernel ]; then
        while IFS= read -r -d "" _gen; do
            install -Dm644 "$_gen" "$builddir/$_gen"
        done < <(find rust -type f -name 'generated_*.rs' -print0)
    fi

    echo "Installing unstripped VDSO..."
    make INSTALL_MOD_PATH="$pkgdir/usr" vdso_install \
      link=  # Suppress build-id symlinks

    echo "Removing unneeded architectures..."
    local arch
    for arch in "$builddir"/arch/*/; do
        [[ $arch = */x86/ ]] && continue
        echo "Removing $(basename "$arch")"
        rm -r "$arch"
    done

    echo "Removing documentation..."
    rm -r "$builddir/Documentation"

    echo "Removing broken symlinks..."
    find -L "$builddir" -type l -printf 'Removing %P\n' -delete

    echo "Removing loose objects..."
    find "$builddir" -type f -name '*.o' -printf 'Removing %P\n' -delete

    echo "Stripping build tools..."
    local file
    while read -rd '' file; do
        case "$(file -Sib "$file")" in
            application/x-sharedlib\;*)      # Libraries (.so)
                strip -v $STRIP_SHARED "$file" ;;
            application/x-archive\;*)        # Libraries (.a)
                strip -v $STRIP_STATIC "$file" ;;
            application/x-executable\;*)     # Binaries
                strip -v $STRIP_BINARIES "$file" ;;
            application/x-pie-executable\;*) # Relocatable binaries
                strip -v $STRIP_SHARED "$file" ;;
        esac
    done < <(find "$builddir" -type f -perm -u+x ! -name vmlinux -print0)

    echo "Stripping vmlinux..."
    strip -v $STRIP_STATIC "$builddir/vmlinux"

    echo "Adding symlink..."
    mkdir -p "$pkgdir/usr/src"
    ln -sr "$builddir" "$pkgdir/usr/src/$pkgbase"
}

_package-dbg(){
    pkgdesc="Non-stripped vmlinux file for the $pkgdesc kernel"
    depends=("${pkgbase}-headers")

    cd "${_srcname}"
    mkdir -p "$pkgdir/usr/src/debug/${pkgbase}"
    install -Dt "$pkgdir/usr/src/debug/${pkgbase}" -m644 vmlinux
}

_package-zfs(){
    pkgdesc="zfs module for the $pkgdesc kernel"
    depends=('pahole' "${pkgbase}=${_kernver}")
    provides=('ZFS-MODULE')
    license=('CDDL')

    cd "$_srcname"
    local modulesdir="$pkgdir/usr/lib/modules/$(<version)/extramodules"

    cd "${srcdir}/zfs"
    install -dm755 "${modulesdir}"
    install -m644 module/*.ko "${modulesdir}"

    _sign_modules "${modulesdir}"
    find "$pkgdir" -name '*.ko' -exec zstd --rm -19 -T0 {} +
    #  sed -i -e "s/EXTRAMODULES='.*'/EXTRAMODULES='${pkgver}-${pkgbase}'/" "$startdir/zfs.install"
}

_package-nvidia-open(){
    pkgdesc="nvidia open modules of ${_nv_ver} driver for the ${pkgbase} kernel"
    depends=("$pkgbase=$_kernver" "nvidia-utils=${_nv_ver}" "libglvnd")
    provides=('NVIDIA-MODULE')
    conflicts=("$pkgbase-nvidia" "$pkgbase-nvidia-580xx")
    license=('MIT AND GPL-2.0-only')

    cd "$_srcname"
    local modulesdir="$pkgdir/usr/lib/modules/$(<version)/extramodules"

    cd "${srcdir}/${_nv_open_pkg}"
    install -dm755 "${modulesdir}"
    install -m644 kernel-open/*.ko "${modulesdir}"
    install -Dt "$pkgdir/usr/share/licenses/${pkgname}" -m644 COPYING

    _sign_modules "${modulesdir}"
    find "$pkgdir" -name '*.ko' -exec zstd --rm -19 -T0 {} +
}

_package-nvidia-580xx(){
    pkgdesc="nvidia module of ${_nv_580xx_ver} driver for the ${pkgbase} kernel"
    depends=("$pkgbase=$_kernver" "nvidia-580xx-utils=${_nv_580xx_ver}" "libglvnd")
    provides=('NVIDIA-MODULE')
    conflicts=("$pkgbase-nvidia-open")
    license=('custom')

    cd "$_srcname"
    local modulesdir="$pkgdir/usr/lib/modules/$(<version)/extramodules"

    cd "${srcdir}/${_nv_580xx_pkg}"
    install -dm755 "${modulesdir}"
    install -m644 kernel/*.ko "${modulesdir}"
    install -Dt "$pkgdir/usr/share/licenses/${pkgname}" -m644 LICENSE

    _sign_modules "${modulesdir}"
    find "$pkgdir" -name '*.ko' -exec zstd --rm -19 -T0 {} +
}

_package-r8125() {
    pkgdesc="r8125 modules for the $pkgbase kernel"
    depends=("$pkgbase=$_kernver")
    license=('GPL-2.0-only')

    cd "$_srcname"
    local modulesdir="$pkgdir/usr/lib/modules/$(<version)/extramodules"

    cd "${srcdir}/r8125"
    install -dm755 "${modulesdir}"
    install -m644 src/*.ko "${modulesdir}"

    _sign_modules "${modulesdir}"
    find "$pkgdir" -name '*.ko' -exec zstd --rm -19 -T0 {} +

    # Blacklist r8169 so that r8125 is used instead
    install -dm755 "${pkgdir}/usr/lib/modprobe.d"
    echo "install r8169 /usr/bin/modprobe r8125 || /usr/bin/modprobe --ignore-install r8169" > "${pkgdir}/usr/lib/modprobe.d/${pkgname}.conf"
}

pkgname=("$pkgbase")
[ "$_build_debug" = "yes" ] && pkgname+=("$pkgbase-dbg")
pkgname+=("$pkgbase-headers")
[ "$_build_zfs" = "yes" ] && pkgname+=("$pkgbase-zfs")
[ "$_build_nvidia_open" = "yes" ] && pkgname+=("$pkgbase-nvidia-open")
[ "$_build_nvidia_580xx" = "yes" ] && pkgname+=("$pkgbase-nvidia-580xx")
[ "$_build_r8125" = "yes" ] && pkgname+=("$pkgbase-r8125")
for _p in "${pkgname[@]}"; do
    eval "package_$_p() {
    $(declare -f "_package${_p#$pkgbase}")
    _package${_p#$pkgbase}
    }"
done

b2sums=('dd6d5bf09ed0edafd56b8a4421aa9c431e3d169bb3701ad377240edc674ae49b3a92df396a3a2f4b791fbafb6391aeb62f488054285e7910d0c93e75531e214d'
        'SKIP'
        'e6fc382da6b317f14b0ffe1e22e120ea8c9efa03a95ee58360765629b7b81f89e98f04349134232215ae0ff8aa10c2200a7551a3c3aeb1e5d1fb1e4c5673f0e9'
        'c992567bd7dd8553432be496ffa1c17e2f5ebe9c7edb51945cf977e1b742dd6517c210d8843bb82744ca705efd07f8027cd7dde41b50215ebd707a34aa81462e'
        'b280c40607e323e7c1605a1a8f4776709560a1e3d8ade149ef7d79a1bd44bb818a79d9e8b9a14786603d0695bcaf1c9f4ed6a0e2bd936d88fd30b4bd96d76d00'
        '485afc639ad2ea8d28c31e3aed68377789d312cbc62dd0ded2a10bde92767c34bc9c0cddd129b16f28a2035464290fc20f9b0790e002cb65fe851db95c958a2c'
        '43386fb36a975bd5215d477bd2e11d91adbdc20393b9898788ee5734834aaeb6af83e8e493a0d20f6bd7fd6ecbff124f7877ede44c3beafb007b9c7effa44fe6'
        '8106fe252012ca17f32c56877a98e047befe15c71adc0e6c97927760e08bfe7f78a8b71721470564514328c470f26345ec81796bd9dedd47a6c330d57205fae8'
        'a4f5321f838f380fb2c53be2c3a0f7f62ae82c21a3657e2c8124f48a31dae3426d5a66cdfc2ed9f71cae232bebb37029aa29b75fe4f34b217ec30cc092706158'
        '20cd1b28cb0cd0bc2c1c63e40a9721140a23c4f6adc0a303f9c6c89606c2fed26ac29f4b3023732ca050a54386894bb59a799e76971674ccc018070bd489559f'
        '05a3cc4954a37897d08e93e8ea1726fc395a12cfb1509f09560bdcf0ae14ed4ca518fda566a618c92db0fb6573e3ed7d02172dd76a3b145982060e060525365b'
        'e07c8366bb0c8aece1f917d60719fb365e30d5bf652abcb6bc319a08093b172f717c593f8ee108bdce951de8b4800ea4a01f9525df01e5082990327ca58f2f11'
        'd3d1a8371c8c7a217070d0ce52cd4573459bcdb26aaf32a7cb9206ba2d8610d45fdf23dd17fd338df2040c9e7035af5af71799baf2cdba22a43f285f431d1bd6'
        '150f8afcf4fc62b5078ecd29c56debe561ec7294525e187b6102a6b2fa98c4aaee9df4e9ae8e62805f4dfc149266e568fc226cd0bfcb2bec5072f980a478ca07'
        '9fc1c5b6a1ebc8ef1f3ae67beae3b1f3d19aae3775486659ef55574de77db5026a9c0832c137f30292609c98178458bc00e1a976993f1dd7075a0e163ab03c91')
