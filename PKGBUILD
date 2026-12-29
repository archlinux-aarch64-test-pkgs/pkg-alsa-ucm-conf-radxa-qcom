pkgname=alsa-ucm-conf-radxa-qcom
pkgbasename="alsa-ucm-conf"
pkgver=1.2.16.1.radxa5
pkgrel=1
# The former VCS version used the commit count as its fourth component.
epoch=1
pkgdesc="ALSA Use Case Manager configuration (and topologies), for Radxa QCOM devices"
provides=("alsa-ucm-conf")
conflicts=("alsa-ucm-conf")
arch=(any)
url="https://alsa-project.org/"
license=(BSD)
makedepends=('git')
# Patches imported from https://github.com/radxa-pkg/alsa-ucm-conf/tree/94e50592180c65c3ed521549896001356972572d/debian/patches/radxa
_commit=c68dcb174f432234dd224a3dc5270fa1f4856afd
source=(
    "${pkgbasename}::git+https://github.com/alsa-project/alsa-ucm-conf.git#commit=${_commit}"
    "0001-remove-exec-bit.patch"
    "0003-ucm2-Qualcomm-qcs6490-Add-DMI-match-for-Radxa-Dragon.patch"
    "0004-ucm2-Qualcomm-add-Radxa-Dragon-Q8B.patch"
    "0005-ucm2-Qualcomm-add-Radxa-CM-Q64.patch"
    "0006-ucm2-codecs-wcd938x-change-CLS_AB_LOHIFI-to-CLS_AB_H.patch"
    "0007-ucm2-Qualcomm-radxa-dragon-q8b-Use-the-CLS_AB_HIFI-w.patch"
    "0008-ucm2-Qualcomm-add-Radxa-DragonBay-4-Pro.patch"
    "0009-ucm2-Qualcomm-add-Radxa-DragonStation-6.patch"
    "0010-ucm2-Qualcomm-add-Radxa-VMARC-Q9075-IO.patch"
    "0011-ucm2-Qualcomm-add-Radxa-AIRbox-Q900.patch"
)
b2sums=(
    'SKIP'
    'd651213507685eb8040bd4705e1eaea8fa4a723fa6474958cdac20534a436915ebd7bfed5b61594302ea5798b6af9583e8d71b01b7114aa8abf376b193a15e4d'
    'bc7d1dff88681b2c812fdb572e80bdfea4fb582728bc331c6ef4188afac8f35690e088b58c57b9c9d24a07c8681c34fdc49f60b18d56116bec34053c3b850e70'
    'e1f24e0e8f3957d64c1368b9efe815dfa2edb402558b940e2a2d2afed0d7c8f7d33b4f606c1ed1cc9aff05344f6870a8eba32ae4d6bfaa4b2cfc90f6bcd08787'
    '15468abefab13c851fa54edd28a219cc4ff1cdd1221263c0e876865b6521f7c1ca33b4ece29a99dd185c98c41b33f2db0119ef461141fa41f3a495aa89c888de'
    'b006ed22c2ff665a8115a10fe2f16b9e394f6a5d0d2ed8e15330bb28ab77caadd4c8351ff50bb52436d25b2026a5a0f376baf541685046206aa3c27ae8c344bb'
    'f9706129b35b1aeec78a93915b6df8dfa29435e696178dfd629ee3e78c1ed499e29996fba5184c48203a97e9ce2c4ac5feabbe7332868fefe62b58f21d054841'
    '616ef14b3fcdfcd864f2a2d651b34ccd385fe815cd7b91d0ecce903912db0ea8cd40135dc45eeadd92daf802a02cb715fc7cb98f01cbd9166aba41b62cc2313c'
    'b49df1b9c55c8a5b9326ff07c2755961b1060d1baf62a62fc6c5ef21664093a3a433da986cd906d58bd99c591c7549f9d3a584e2a650c5a17c2c43cbe4811955'
    'e3c3b4344a73d9deffa3b9b83c5299c5b45b2bcd9e64843c4f14c113f2c50f2cd94daa442f457683538d46bd8925ac7e5b5feb1070faaf9716504bdeca710bce'
    'd408062d1e023e01c550980442a67e784923e3158c622ff3b9901151f606945d6f8cc823ae6958d5acc98464af85db29d139c45d7ffae5e3570a20943bd13eef'
)

prepare() {
    local _patchfile
    for _patchfile in "${source[@]}"; do
        _patchfile="${_patchfile%%::*}"
        _patchfile="${_patchfile##*/}"
        [[ $_patchfile = *.patch ]] || continue
        echo "Applying patch $_patchfile..."
        patch --batch --directory="${pkgbasename}" --forward --strip=2 --input="${srcdir}/${_patchfile}"
    done
}

package() {
  cd $srcdir/${pkgbasename}
  install -vdm 755 "${pkgdir}/usr/share/alsa/"
  cp -av ucm2 "${pkgdir}/usr/share/alsa/"
  install -vDm 644 LICENSE -t "$pkgdir/usr/share/licenses/$pkgbasename"
  install -vDm 644 README.md -t "$pkgdir/usr/share/doc/$pkgbasename"
  install -vDm 644 ucm2/README.md -t "$pkgdir/usr/share/doc/$pkgbasename/ucm2"
}
