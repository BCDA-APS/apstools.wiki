## 1.6.16

* **date/time**: 2023-05-23 17:34:34.932411
* **release**: [1.6.16](https://github.com/BCDA-APS/apstools/releases/tag/1.6.16)
* **documentation**: https://bcda-aps.github.io/apstools/latest/
* **milestone**: [1.6.16](https://api.github.com/repos/BCDA-APS/apstools/milestones/55)

section | quantity
---  |  ---
[New Tags](#tags) | 2
[Pull Requests](#pull-requests) | 15
[Issues](#issues) | 13
[Commits](#commits) | 113

### Tags

tag | date | commit
---  |  ---  |  ---
[1.6.16](https://github.com/BCDA-APS/apstools/releases/tag/1.6.16) | 2023-05-23 | [fe12e77](https://github.com/BCDA-APS/apstools/commit/fe12e77aee2b426ef14ef8ce02b2c695df6e39f8)
[1.6.16rc1](https://github.com/BCDA-APS/apstools/releases/tag/1.6.16rc1) | 2023-05-23 | [58a7d94](https://github.com/BCDA-APS/apstools/commit/58a7d9465efef411adb5362e2d6ea9540d1686cc)

### Pull Requests

pull request | date | state | title
---  |  ---  |  ---  |  ---
[#865](https://github.com/BCDA-APS/apstools/pull/865) | 2023-05-23 | merged | Add max_column_width kwarg to 'listdevice()'
[#864](https://github.com/BCDA-APS/apstools/pull/864) | 2023-05-23 | merged | add unit tests for new code in ``listdevice()``
[#863](https://github.com/BCDA-APS/apstools/pull/863) | 2023-05-20 | merged | apply black code style
[#862](https://github.com/BCDA-APS/apstools/pull/862) | 2023-05-20 | merged | define common IOC prefixes in one place
[#861](https://github.com/BCDA-APS/apstools/pull/861) | 2023-05-20 | merged | add 'ensure_AD_plugin_primed()' function
[#858](https://github.com/BCDA-APS/apstools/pull/858) | 2023-05-20 | merged | resolve AD ERROR reports "capture not supported in Single mode"
[#857](https://github.com/BCDA-APS/apstools/pull/857) | 2023-05-18 | merged | add shutter tests and make PSS shutter more flexible
[#856](https://github.com/BCDA-APS/apstools/pull/856) | 2023-05-17 | merged | repair failing unit test
[#854](https://github.com/BCDA-APS/apstools/pull/854) | 2023-05-08 | merged | Add dates for the APS-U dark year and first operating cycle after
[#850](https://github.com/BCDA-APS/apstools/pull/850) | 2023-04-17 | merged | Focus on EPICS details (de-emphasize that docker is used)
[#848](https://github.com/BCDA-APS/apstools/pull/848) | 2023-05-17 | merged | add support for fb epid database in optics
[#846](https://github.com/BCDA-APS/apstools/pull/846) | 2023-05-23 | merged | Added try...except for unconnected components when using apstools.uti…
[#843](https://github.com/BCDA-APS/apstools/pull/843) | 2023-04-11 | merged | HOWTO interrupt/stop/abort & return to safe settings
[#842](https://github.com/BCDA-APS/apstools/pull/842) | 2023-04-10 | merged | Use kind attribute to add plugin to detector.read_attrs list
[#841](https://github.com/BCDA-APS/apstools/pull/841) | 2023-04-07 | merged | update docker IOCs

### Issues

issue | date | label(s) | title
---  |  ---  |  ---  |  ---
[#675](https://github.com/BCDA-APS/apstools/issues/675) | 2023-05-23 | question | suspender to stop RE?
[#639](https://github.com/BCDA-APS/apstools/issues/639) | 2023-05-23 | enhancement | ENH: in listdevice(), can column width be wider?
[#845](https://github.com/BCDA-APS/apstools/issues/845) | 2023-05-23 | enhancement | Make ``listdevice()`` more tolerant of unconnectable lazy signals
[#860](https://github.com/BCDA-APS/apstools/issues/860) | 2023-05-20 | maintenance | apply black code styling
[#859](https://github.com/BCDA-APS/apstools/issues/859) | 2023-05-20 | testing | TST - use common IOC prefixes when testing
[#837](https://github.com/BCDA-APS/apstools/issues/837) | 2023-05-20 | enhancement | make function for AD prime plugin
[#823](https://github.com/BCDA-APS/apstools/issues/823) | 2023-05-20 | bug | AD.HDF1 plugin reports: ERROR: capture not supported in Single mode
[#838](https://github.com/BCDA-APS/apstools/issues/838) | 2023-05-18 | bug | Make PSS Shutter devices more flexible for different beamlines
[#855](https://github.com/BCDA-APS/apstools/issues/855) | 2023-05-17 | bug | BUG new unit test failed
[#847](https://github.com/BCDA-APS/apstools/issues/847) | 2023-05-17 | enhancement | Add support for optics fb_epid database
[#853](https://github.com/BCDA-APS/apstools/issues/853) | 2023-05-08 | bug | BUG APS cycle info out of date
[#849](https://github.com/BCDA-APS/apstools/issues/849) | 2023-04-17 | documentation | DOC: separate docker instructions
[#840](https://github.com/BCDA-APS/apstools/issues/840) | 2023-04-07 | testing | CI can use new docker image

### Commits

commit | date | message
---  |  ---  |  ---
[fe12e77](https://github.com/BCDA-APS/apstools/commit/fe12e77aee2b426ef14ef8ce02b2c695df6e39f8) | 2023-05-23 | 1.6.16
[58a7d94](https://github.com/BCDA-APS/apstools/commit/58a7d9465efef411adb5362e2d6ea9540d1686cc) | 2023-05-23 | DOC version
[614cf70](https://github.com/BCDA-APS/apstools/commit/614cf705daad381ce55fec7768ab8c3dce6fb6e5) | 2023-05-23 | prune
[e5f5ea2](https://github.com/BCDA-APS/apstools/commit/e5f5ea29ef4cb91c6200541d09217799eda36c65) | 2023-05-23 | DOC rewrap
[9a4aef9](https://github.com/BCDA-APS/apstools/commit/9a4aef9302eee3e25bea534dddc8551f60459cc7) | 2023-05-23 | DOC convert md syntax to rst
[2930bb6](https://github.com/BCDA-APS/apstools/commit/2930bb69496bdaa24a01e34224024db7edb0b720) | 2023-05-23 | Merge pull request #865 from BCDA-APS/639-listdevice-column-width
[6564db6](https://github.com/BCDA-APS/apstools/commit/6564db60adad323473caea62ff32948347e1ed37) | 2023-05-23 | STY #639
[791fbb6](https://github.com/BCDA-APS/apstools/commit/791fbb69c4f6dd93e21ec9dee2c0fa448ba1847f) | 2023-05-23 | ENH #639 add max_column_width kwarg
[fcc68b1](https://github.com/BCDA-APS/apstools/commit/fcc68b18e473140fde15d2c583a7a879d54622a9) | 2023-05-23 | TST #639
[7ac769c](https://github.com/BCDA-APS/apstools/commit/7ac769c3702c930b13de19d6b8dae80193432a89) | 2023-05-23 | Merge pull request #864 from BCDA-APS/846-testing
[adedb29](https://github.com/BCDA-APS/apstools/commit/adedb29324107d8ec3fe1b0bf87169fe28bfc876) | 2023-05-23 | STY #846
[5a68526](https://github.com/BCDA-APS/apstools/commit/5a68526ea83a64620a93fb8c10c0f6062b6c9a5f) | 2023-05-23 | TST #846
[3111b4b](https://github.com/BCDA-APS/apstools/commit/3111b4b2d0fbd1187ba04966c86204c58c459b9f) | 2023-05-23 | MNT #846 add unit tests
[99885a0](https://github.com/BCDA-APS/apstools/commit/99885a074778b59e1575b48ee8e0d6a2ffd43707) | 2023-05-23 | TST #846 shorter timeouts during testing
[e04e5bf](https://github.com/BCDA-APS/apstools/commit/e04e5bf6ce522c2aa37ec5a0b9d1db1003a168fc) | 2023-05-23 | DOC #846 add unit tests
[f499726](https://github.com/BCDA-APS/apstools/commit/f499726e9c8080a310a9d4b3e09842370d1f6cc3) | 2023-05-23 | TST #846 add unit tests
[351cdb3](https://github.com/BCDA-APS/apstools/commit/351cdb38ec584d0889d24d1a642675acf2845112) | 2023-05-23 | Merge pull request #846 from spc-group/lazy_listdevice
[a093770](https://github.com/BCDA-APS/apstools/commit/a093770a8396fddd83788ae9916af8698b50e238) | 2023-05-20 | PKG prepare for new versions
[691060f](https://github.com/BCDA-APS/apstools/commit/691060fbdba0ef64facb41486f1881a0a57f7676) | 2023-05-20 | Merge pull request #863 from BCDA-APS/860-code-style-black
[7436a52](https://github.com/BCDA-APS/apstools/commit/7436a52bce3ebe27e7480e6e9795bd7e1b61069b) | 2023-05-20 | STY #860
[588b68a](https://github.com/BCDA-APS/apstools/commit/588b68a2f50a993c7e9f5d30eb39eb7af2a9b821) | 2023-05-20 | CI #860 use official psf/black GHA
[77e3265](https://github.com/BCDA-APS/apstools/commit/77e3265a87c9e83b5e43196f691461728f6bea4c) | 2023-05-20 | STY #860
[7e9d846](https://github.com/BCDA-APS/apstools/commit/7e9d846c685a0f8014455ec223fd477757b573f3) | 2023-05-20 | CI #860 add black to CI suite
[f4021ca](https://github.com/BCDA-APS/apstools/commit/f4021cabc9d368ea62e39a162317f26b5568a1d9) | 2023-05-20 | DOC #860
[96ba9c5](https://github.com/BCDA-APS/apstools/commit/96ba9c5291cc61efc18ea733a4a866e87b72926b) | 2023-05-20 | STY #860
[2841ce8](https://github.com/BCDA-APS/apstools/commit/2841ce816990a8ef3a85e5d5e1e65c19fc130fbc) | 2023-05-20 | Merge pull request #862 from BCDA-APS/859-IOC-prefixes
[ccd3a02](https://github.com/BCDA-APS/apstools/commit/ccd3a023f3834526eba9fc57a7de9e4fead0a0f6) | 2023-05-20 | DOC #859
[aabc5ec](https://github.com/BCDA-APS/apstools/commit/aabc5ecf889c9a5c2ccfbe8848167bcd26b09414) | 2023-05-20 | TST #859 common GP IOC prefix
[71b5596](https://github.com/BCDA-APS/apstools/commit/71b55969f636b2fb7d03496ed9c3ef36dd10ed1a) | 2023-05-20 | TST #859 common AD prefix
[76bce88](https://github.com/BCDA-APS/apstools/commit/76bce88af2735949353f903c19073d601a72aa97) | 2023-05-20 | Merge pull request #861 from BCDA-APS/837-ensure-primed
[7352e7c](https://github.com/BCDA-APS/apstools/commit/7352e7cc12a7b9d5357c426bec43cbb810d9f553) | 2023-05-20 | DOC #837
[82b8ec2](https://github.com/BCDA-APS/apstools/commit/82b8ec2427971cbca6ba97bec96ff2e82790e900) | 2023-05-20 | DOC #837 apply to notebooks
[1ec099f](https://github.com/BCDA-APS/apstools/commit/1ec099facc16ba80aabf8d5130be16112206f073) | 2023-05-20 | MNT #837 rename
[4d9a58e](https://github.com/BCDA-APS/apstools/commit/4d9a58eb354dd0b05e77c455eebace87fd1c51a2) | 2023-05-20 | DOC #837
[8fd7956](https://github.com/BCDA-APS/apstools/commit/8fd79565c1b2bf6396e0e7ddae6a93e1af6ecda6) | 2023-05-20 | DOC #837
[42e1970](https://github.com/BCDA-APS/apstools/commit/42e19703a50aac2e454601775a322c089c9756a6) | 2023-05-20 | ENH #837 add the function
[5a60a7f](https://github.com/BCDA-APS/apstools/commit/5a60a7f91125031f2548892571e7c18585f3ac37) | 2023-05-20 | TST #837
[09f57bd](https://github.com/BCDA-APS/apstools/commit/09f57bda1a235b2ebd5397232a4ba4cc60244d0e) | 2023-05-20 | Merge pull request #858 from BCDA-APS/823-AD-HDF1-plugin-capture-not-in-Single-mode
[f0a9d31](https://github.com/BCDA-APS/apstools/commit/f0a9d313a65ce36504b34b6a67385021b3cd1a91) | 2023-05-20 | DOC #823
[5649075](https://github.com/BCDA-APS/apstools/commit/56490752d5196a5eecd967aa69e2ade8fb724bdd) | 2023-05-20 | TST #823 convert test
[64f64ad](https://github.com/BCDA-APS/apstools/commit/64f64ad82ba946dde4238679aa5e678a600e72ed) | 2023-05-20 | TST #823 reporting method
[b2141db](https://github.com/BCDA-APS/apstools/commit/b2141db7cadb2f277a7f9048b466da928d8fcb9d) | 2023-05-20 | MNT #823 apply upstream unreleased fix
[509f184](https://github.com/BCDA-APS/apstools/commit/509f184f09ed0d646da48ea5e56845f6af38f66a) | 2023-05-20 | TST #823 shift to kwarg
[d3b96cf](https://github.com/BCDA-APS/apstools/commit/d3b96cfe4b11e58e5a43339ee20c175615c7ad3a) | 2023-05-19 | TST #823 needs a constructor
[47bf4f8](https://github.com/BCDA-APS/apstools/commit/47bf4f82165a226eec39c9df4984b562fc166b3a) | 2023-05-18 | STY #823
[3ca8eef](https://github.com/BCDA-APS/apstools/commit/3ca8eefcec274e0ec2d6a0bf866872754bd87635) | 2023-05-18 | TST #823 finish test_count_not_in_catalog
[2fe85fa](https://github.com/BCDA-APS/apstools/commit/2fe85fab17cf0c91c21e7ebcebd58dd074da6d90) | 2023-05-18 | MNT #823 raise if key known
[a55a8d5](https://github.com/BCDA-APS/apstools/commit/a55a8d507cf49c8c2bc7ee2c9ec952e2e72a847b) | 2023-05-18 | MNT #823 remove comment
[adccf51](https://github.com/BCDA-APS/apstools/commit/adccf5133bad32d0ba210ca4fe0c911e4e4cee5c) | 2023-05-18 | TST #823 configure & test adsingle
[88f79e5](https://github.com/BCDA-APS/apstools/commit/88f79e5f40c5bb1577e6a00a823250a95417a9a6) | 2023-05-18 | TST #823 EpicsSignalBase.set_defaults at 1 place
[cdd10ff](https://github.com/BCDA-APS/apstools/commit/cdd10ff6b8856d1fee9b934a67d3459cf00e5722) | 2023-05-18 | Merge branch 'main' into 823-AD-HDF1-plugin-capture-not-in-Single-mode
[6cc78b6](https://github.com/BCDA-APS/apstools/commit/6cc78b68a67201c3012d907897aaa81b5f506b53) | 2023-05-18 | Merge pull request #857 from BCDA-APS/838-PSS-shutter
[5f9ff1e](https://github.com/BCDA-APS/apstools/commit/5f9ff1e5387197e418458846028184a97c978d93) | 2023-05-18 | TST #823 remove unused
[866ea5e](https://github.com/BCDA-APS/apstools/commit/866ea5e1291edae592482b69d04166623cbb807e) | 2023-05-18 | TST #823 refactor
[7968ab8](https://github.com/BCDA-APS/apstools/commit/7968ab86f1b2c0d49a9dbfb7f8e442a59b0efac9) | 2023-05-18 | TST #823 continue generalizing
[7bb467e](https://github.com/BCDA-APS/apstools/commit/7bb467e0d9197522849a75933cba1abc84da992b) | 2023-05-18 | TST #823 generalize common code
[ba52136](https://github.com/BCDA-APS/apstools/commit/ba52136c5fe6543637dea3b13d3de621fb0a145a) | 2023-05-18 | TST #838 separate the test parameters (more tests)
[2590b2d](https://github.com/BCDA-APS/apstools/commit/2590b2da299285fce29503c392de0f86a8afa977) | 2023-05-18 | TST #823 relocate
[aee1052](https://github.com/BCDA-APS/apstools/commit/aee105252a1fabb07eb05e64bc2f8d41a38bf4dc) | 2023-05-17 | TST #823 add tests
[4cbc866](https://github.com/BCDA-APS/apstools/commit/4cbc8660fd87cb52045ac35c6dc951e409f43a4d) | 2023-05-17 | DOC #838 document API of each class
[00b004e](https://github.com/BCDA-APS/apstools/commit/00b004e04bc4c99cbb7e537ef98efabe35ad518b) | 2023-05-17 | TST #838 unknown state and OP's PV names
[a236af1](https://github.com/BCDA-APS/apstools/commit/a236af14ffe5eac7ed516430e77f35dd1ff2d0a0) | 2023-05-17 | STY #838 black format
[ff3976d](https://github.com/BCDA-APS/apstools/commit/ff3976d0ea8117169d2a562954a499d8bb380729) | 2023-05-17 | TST #838 assert not connected
[bb5b3ff](https://github.com/BCDA-APS/apstools/commit/bb5b3ff5aa6e434daf4ee33c616799e08624c8b8) | 2023-05-17 | DOC #838
[bcc29e5](https://github.com/BCDA-APS/apstools/commit/bcc29e5e08e559f09e2c3f0535903b6b85175049) | 2023-05-17 | TST #838 test ApsPssShutter and WithStatus
[fb5e99d](https://github.com/BCDA-APS/apstools/commit/fb5e99df78d20703e0b8cb7b428800157b29dc1e) | 2023-05-17 | ENH #838 use FormattedComponent and kwargs
[aefe019](https://github.com/BCDA-APS/apstools/commit/aefe0198c6d43b21074abd18b681c9d6c722538c) | 2023-05-17 | TST #838 assert state
[86a4fbe](https://github.com/BCDA-APS/apstools/commit/86a4fbe2d0e431b489b37ac531070fffa30486da) | 2023-05-17 | TST #838 refactor
[453e544](https://github.com/BCDA-APS/apstools/commit/453e5447409f0260e2a41a0450cdcd160ace634c) | 2023-05-17 | TST #838 use defined IOC prefix
[3199d0b](https://github.com/BCDA-APS/apstools/commit/3199d0b6c7553a35465584eaf8e6a2302c781308) | 2023-05-17 | DOC #838 wait for EPICS connection
[833c9fa](https://github.com/BCDA-APS/apstools/commit/833c9fafcaf71a824e705ab5d0ffcdea8ed3085a) | 2023-05-17 | TST #838 add unit tests for shutters
[199c178](https://github.com/BCDA-APS/apstools/commit/199c1788435589f29bbebb2344961f278479dde0) | 2023-05-17 | Merge pull request #856 from BCDA-APS/855-unit-test
[27f96dc](https://github.com/BCDA-APS/apstools/commit/27f96dcac2d541a931d968ccb3782b235f0ec4b1) | 2023-05-17 | TST #855 add delay after EPICS put
[c3d0f94](https://github.com/BCDA-APS/apstools/commit/c3d0f943c480b483cc013557e00f8ca822ca4bc3) | 2023-05-17 | Merge pull request #848 from BCDA-APS/847-fb_epid
[9ea6801](https://github.com/BCDA-APS/apstools/commit/9ea68013e22b11da71645855b8b1d16805e74c60) | 2023-05-17 | DOC #847 xref issue in synApps optics module
[644ffc6](https://github.com/BCDA-APS/apstools/commit/644ffc6310b9751b176218494e0149872329988a) | 2023-05-17 | TST #847 reduce number of tested items
[7a9c37b](https://github.com/BCDA-APS/apstools/commit/7a9c37b9ab1e768279d3ee7181500ab82385bf77) | 2023-05-16 | TST #847 remove unused arguments
[50109d4](https://github.com/BCDA-APS/apstools/commit/50109d469ecfc0689a1c304e6464aa0764a744cb) | 2023-05-16 | TST #847
[7806992](https://github.com/BCDA-APS/apstools/commit/78069921e8c6b9fd71067af8be240c035f23fe84) | 2023-05-16 | TST #847 add tests
[065d785](https://github.com/BCDA-APS/apstools/commit/065d7855bc8442c5f07371e1d11dd39b28cbeebe) | 2023-05-16 | MNT #847 add setup & reset methods
[db0c2af](https://github.com/BCDA-APS/apstools/commit/db0c2af9cf4db3586353c90f8770f2efa0b7e56f) | 2023-05-16 | TST #848 adjust tolerance
[6188c7b](https://github.com/BCDA-APS/apstools/commit/6188c7b4880786af8888f9b3e8900a58be191004) | 2023-05-16 | TST #848 replace with math.isclose
[54703f9](https://github.com/BCDA-APS/apstools/commit/54703f95298fe6af21f713d6d0c1543782691fd1) | 2023-05-16 | DOC #848
[8eb23c9](https://github.com/BCDA-APS/apstools/commit/8eb23c9db582236bfdc338dbdd3796bdb9ac9e34) | 2023-05-16 | STY #848 whitespace
[9769084](https://github.com/BCDA-APS/apstools/commit/9769084aa65c9f049991ae890b4dbd3b92a96158) | 2023-05-16 | ENH #848 add atexit handler
[5d2057e](https://github.com/BCDA-APS/apstools/commit/5d2057edc83a4cedde2b7307e7b2689954283f18) | 2023-05-08 | Merge pull request #854 from BCDA-APS/853-aps-cycle
[b98390e](https://github.com/BCDA-APS/apstools/commit/b98390e60f1c6ac6fdc467acbda6a4476d012bf0) | 2023-05-05 | DOC #853 typo
[4511017](https://github.com/BCDA-APS/apstools/commit/4511017174a45576b6bea32573d972cbf8026f74) | 2023-05-05 | TST #853 test the dark year
[e9aea0b](https://github.com/BCDA-APS/apstools/commit/e9aea0ba63b7556cd3315cb499a53f5e9fb35e67) | 2023-05-05 | TST #853 adjust the tests
[4868dc9](https://github.com/BCDA-APS/apstools/commit/4868dc90596d10228a8510fa4332ac56e98b25af) | 2023-05-05 | MNT #853 adjust the data file
[b5f5c2e](https://github.com/BCDA-APS/apstools/commit/b5f5c2eec72116f46e28aa0a828f010f1df6140f) | 2023-05-05 | DOC syntax
[d87ca07](https://github.com/BCDA-APS/apstools/commit/d87ca0782bbcc7339bdda328b90f734f9957eaa6) | 2023-04-17 | Merge pull request #850 from BCDA-APS/849-doc
[d427aa6](https://github.com/BCDA-APS/apstools/commit/d427aa6fb9d48311022e9056f7c758ed210b03b2) | 2023-04-17 | DOC #849
[d5156c6](https://github.com/BCDA-APS/apstools/commit/d5156c6f285a7c6d57b3054148046bcd8f7214bd) | 2023-04-17 | DOC #847
[bdd7b05](https://github.com/BCDA-APS/apstools/commit/bdd7b05904b0f6ef7ad8db86c9afe6fc2809bcb2) | 2023-04-17 | ENH #847 add fb_epid devices
[1882c77](https://github.com/BCDA-APS/apstools/commit/1882c77071c68b136d098d30746fcbaa8108ec1f) | 2023-04-17 | Added try...except for unconnected components when using apstools.utils.listdevice().
[c731ebc](https://github.com/BCDA-APS/apstools/commit/c731ebc299438c52490e7f60cc31f6766b1932b3) | 2023-04-11 | Merge pull request #843 from BCDA-APS/833-contingency
[757c0ec](https://github.com/BCDA-APS/apstools/commit/757c0ec67b31bc85b33235de1ef75b686eef690e) | 2023-04-11 | DOC #833 add execution timer to suspender example
[652723f](https://github.com/BCDA-APS/apstools/commit/652723f24dd1a6511bdcb8701d6b5dde0bce620e) | 2023-04-11 | DOC #833
[3f454e0](https://github.com/BCDA-APS/apstools/commit/3f454e0f89ce479182197e6c7dd40163affc8d7c) | 2023-04-10 | DOC #833 suspenders & abort the RE
[ff73b73](https://github.com/BCDA-APS/apstools/commit/ff73b736336b3d1662889035c71d7ac91da54b4e) | 2023-04-10 | DOC #833 show how to stop the plan and the RE
[4ec8a28](https://github.com/BCDA-APS/apstools/commit/4ec8a28e31f295f8ae9559c861d72d5e00366565) | 2023-04-10 | DOC #833 new HOWTO
[ca60af3](https://github.com/BCDA-APS/apstools/commit/ca60af3d04b95a829db53b1e5cc5d1f62f4bcba3) | 2023-04-10 | Merge pull request #842 from BCDA-APS/829-notebook
[d83928d](https://github.com/BCDA-APS/apstools/commit/d83928ddd6ff46e21c256cfd8d86eb7a869a2436) | 2023-04-10 | DOC #829 note changes
[cfaa96f](https://github.com/BCDA-APS/apstools/commit/cfaa96fea4e2496a2344aa4958ff607cf090e970) | 2023-04-10 | DOC #829
[4be24d1](https://github.com/BCDA-APS/apstools/commit/4be24d1e3b4dd2a3909e49adcbbcdee4c3f7f45d) | 2023-04-07 | Merge pull request #841 from BCDA-APS/840-new-docker-image
[1459874](https://github.com/BCDA-APS/apstools/commit/145987474531aa6d5da1bce3c2a2e779d564ee15) | 2023-04-07 | CI #840 diagnostic tests
[2cad853](https://github.com/BCDA-APS/apstools/commit/2cad853fb8af15ba266d62541cb76e8187290420) | 2023-04-07 | CI #840
[7032ef7](https://github.com/BCDA-APS/apstools/commit/7032ef796aef060ada2b8e64455456d3c4709a5b) | 2023-04-07 | CI #840 insist on correct matrix Python version
[cb98245](https://github.com/BCDA-APS/apstools/commit/cb982458cbaa034f13011a44fa6b3b7abeaf0d60) | 2023-04-07 | CI #840 add PV gp:gp:float1 to confirmation tests
[38a2371](https://github.com/BCDA-APS/apstools/commit/38a237173dbf0d1c7bbdf552186028873a8ee199) | 2023-04-07 | DOC #840
[7f0db6a](https://github.com/BCDA-APS/apstools/commit/7f0db6acd358072ffa916626f517903011f1d06f) | 2023-04-07 | CI #840 update docker IOCs
[c8de7bb](https://github.com/BCDA-APS/apstools/commit/c8de7bbde083073d46b7201779fa89e98fcc8818) | 2023-03-26 | DOC new URL for notebook
