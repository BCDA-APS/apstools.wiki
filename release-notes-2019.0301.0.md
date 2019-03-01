# Release 2019.0301.0

(notes auto-generated using `./create_release_notes.py 2019.0128.0 milestone-2019-03`)

## milestone-2019-03

**milestone**: [milestone-2019-03](https://api.github.com/repos/BCDA-APS/apstools/milestones/3)

section | number
-----  |  -----
New Tags |  9
Pull Requests |  0
Issues |  19
Commits |  114

### Tags

* [05c0bbf](https://github.com/BCDA-APS/apstools/commit/05c0bbf34ac6816e053c748e0509739889568973) 2019.0219.0
* [82e62ad](https://github.com/BCDA-APS/apstools/commit/82e62ad7b4315be66b817abb6919138a13521e84) 2019.0219.1
* [18a5066](https://github.com/BCDA-APS/apstools/commit/18a5066827596ce391888743ed0cd1b74b0aeb5a) 2019.0219.2
* [fe8ccee](https://github.com/BCDA-APS/apstools/commit/fe8ccee3fea05c103ecb11b08b918c0beb3546e1) 2019.0219.3
* [889cc51](https://github.com/BCDA-APS/apstools/commit/889cc51faad1ca8c8da681d5e95687926577c445) 2019.0220.0
* [45b45c3](https://github.com/BCDA-APS/apstools/commit/45b45c397dda872882b91782326125770488187e) 2019.0223.0
* [c14d1d5](https://github.com/BCDA-APS/apstools/commit/c14d1d52ca6903e616e9715ae1551c0a61764d7a) 2019.0225.0
* [dd64b16](https://github.com/BCDA-APS/apstools/commit/dd64b169ecca97e6425a0c966e46e176a8d4e704) 2019.0227.0
* [1f7d981](https://github.com/BCDA-APS/apstools/commit/1f7d981dd7eefd181b4ad34fc3138da097c04ce4) 2019.0228.0

### Pull Requests


### Issues

* [#5](https://github.com/BCDA-APS/apstools/issues/5) create conda channel
* [#68](https://github.com/BCDA-APS/apstools/issues/68) review environment.yml
* [#72](https://github.com/BCDA-APS/apstools/issues/72) SnapshotReport callback should focus on the primary stream
* [#83](https://github.com/BCDA-APS/apstools/issues/83) wrong directory used in ExcelDatabaseFileGeneric
* [#84](https://github.com/BCDA-APS/apstools/issues/84) AxisTunerMixin plans must return at least one BS Message
* [#86](https://github.com/BCDA-APS/apstools/issues/86) shutter devices need a base class
* [#87](https://github.com/BCDA-APS/apstools/issues/87) test ApsPssShutter and ApsPssShutterWithStatus
* [#88](https://github.com/BCDA-APS/apstools/issues/88) remove ProcedureRegistry
* [#89](https://github.com/BCDA-APS/apstools/issues/89) remove file "legacy_code___devices.py"
* [#92](https://github.com/BCDA-APS/apstools/issues/92) sync with USAXS instrument (again)
* [#93](https://github.com/BCDA-APS/apstools/issues/93) refresh the jupyter notebooks
* [#94](https://github.com/BCDA-APS/apstools/issues/94) ValueError from multi_pass_tune()
* [#95](https://github.com/BCDA-APS/apstools/issues/95) DisconnectedError from ApsPssShutterWithStatus Device
* [#97](https://github.com/BCDA-APS/apstools/issues/97) remove these lines in devices
* [#98](https://github.com/BCDA-APS/apstools/issues/98) SimulatedApsPssShutterWithStatus.state raises exception
* [#99](https://github.com/BCDA-APS/apstools/issues/99) Text should re readonly in snapshot_viewer
* [#100](https://github.com/BCDA-APS/apstools/issues/100) SPEC file data columns in wrong places
* [#101](https://github.com/BCDA-APS/apstools/issues/101) ScalerCH shows too many channels in descriptors
* [#102](https://github.com/BCDA-APS/apstools/issues/102) specwriter: set RE's scan_id in newfile()

### Commits

* [db84a4f](https://github.com/BCDA-APS/apstools/commit/db84a4fd52215f43ff3ffc1994e28bed8f616b32) fixes #84
* [3c59934](https://github.com/BCDA-APS/apstools/commit/3c59934a4f2ae3c44884a992959f1201fadbb19a) fixes #83
* [4bc9fec](https://github.com/BCDA-APS/apstools/commit/4bc9fece0597f5226ac0fbd389e7bd6767d16862) fixes #82
* [61ff8f7](https://github.com/BCDA-APS/apstools/commit/61ff8f7a002aa9e77ac1816a155cbe4de1afdb12) #85
* [97ab5b8](https://github.com/BCDA-APS/apstools/commit/97ab5b88e96adccc59b435f4d4110738511676a9) #86 first pass at base class established
* [4c36100](https://github.com/BCDA-APS/apstools/commit/4c361001e7190c372d7bdce44433355d5f9b73a3) #86 allow delay with either open()/close() or set()
* [f5f8539](https://github.com/BCDA-APS/apstools/commit/f5f8539520361eba1e79ac3040eec505d5b1aeb5) #86 docs
* [307d845](https://github.com/BCDA-APS/apstools/commit/307d845b58a307cd4f6e1c08ad2cafdd420f207a) #86 re-group for subclass suggestion
* [94578a6](https://github.com/BCDA-APS/apstools/commit/94578a6d0cf8d8944c508f9be3a52fc79e702ea9) #86 DOC
* [eae52c6](https://github.com/BCDA-APS/apstools/commit/eae52c6bd2da6b9c9ead4593e6c791bb66d3c160) #86
* [b1c0af8](https://github.com/BCDA-APS/apstools/commit/b1c0af8ed4ea4b2fa79a570db74fdbdd3450f0ac) #86 refactor new base class
* [03e367e](https://github.com/BCDA-APS/apstools/commit/03e367e9441d5a05f974329ecfe12eccab911d9a) #86 code simpler and more consistent
* [a27fa02](https://github.com/BCDA-APS/apstools/commit/a27fa029721d0d6a41c25c1b07eb5de108813e64) #86 EpicsMotorShutter
* [a3e6360](https://github.com/BCDA-APS/apstools/commit/a3e63602407b370831034c7e11afbd88408c5191) #86 allow for optional delay after motor moves
* [b7ed396](https://github.com/BCDA-APS/apstools/commit/b7ed396f55aca7f293960c369199824cc4e8f31e) #86 sort methods again
* [72c6153](https://github.com/BCDA-APS/apstools/commit/72c6153bd175adc015b44cc37add424f6a4c43a7) #86 DOC
* [3494f1a](https://github.com/BCDA-APS/apstools/commit/3494f1ac593e5e6448c3c2bf36206e15fea8cb48) #86 SimulatedApsPssShutterWithStatus
* [77700d7](https://github.com/BCDA-APS/apstools/commit/77700d7acd8d0b482a17c4f484d83cc0fe5cec82) #86 compatible call with real APS PSS shutter support
* [5ed80d0](https://github.com/BCDA-APS/apstools/commit/5ed80d0ffe30b098b697c158a6719a5325466927) #86 WIP - newApsPssShutterWithStatus
* [0fa3037](https://github.com/BCDA-APS/apstools/commit/0fa3037e35e3d5e88d2dabfa41a5ae11c64cc7be) #86 ApsPssShutterWithStatus
* [6e7a0d4](https://github.com/BCDA-APS/apstools/commit/6e7a0d414b3331c5146200dc03d972824ff96804) #86 get text values from the PV
* [b1ccac3](https://github.com/BCDA-APS/apstools/commit/b1ccac3a757e9092253e4b20e8f9da32de897b2c) #86 developer tools
* [0496e8f](https://github.com/BCDA-APS/apstools/commit/0496e8feea20d48a789b6d967d3549890c6f4bf4) #86 APS PSS shutter PVs (at 9-ID) use "Open" & "Close"
* [693e05f](https://github.com/BCDA-APS/apstools/commit/693e05fb1734ae6b93bf55bcf9b87a1f4f20ff03) #86 WIP -- APS PSS shutters
* [d8c5cb8](https://github.com/BCDA-APS/apstools/commit/d8c5cb8aa1834f3e0852006628ac23f0a8b20548) #86 ApsPssShutter
* [1fd45c5](https://github.com/BCDA-APS/apstools/commit/1fd45c54e50669a0b1dcce2fe800d21e11f9e580) #86 ApsPssShutterWithStatus(ApsPssShutter)
* [686768a](https://github.com/BCDA-APS/apstools/commit/686768afed32419d01e5bb49510a2154f5ae3f6f) #86 DOC
* [76a42bf](https://github.com/BCDA-APS/apstools/commit/76a42bfff9114fc6f766317174be8f76392bc65f) #86 shuffle
* [a9b384e](https://github.com/BCDA-APS/apstools/commit/a9b384e51b484817db4d480cd2be1afd6073a978) fixes #86 - needs testing
* [107c870](https://github.com/BCDA-APS/apstools/commit/107c870d407d3ea838aed28974edb506ac8030b8) #67 DOC
* [b5705b4](https://github.com/BCDA-APS/apstools/commit/b5705b432942c7f5fd1dc9d863a49258c44ef7a4) fixes #88, fixes #89
* [32e2b42](https://github.com/BCDA-APS/apstools/commit/32e2b42679436c9db470c01c5aa861aaf25961cf) remove suggestion
* [bb54b14](https://github.com/BCDA-APS/apstools/commit/bb54b142d90715cce9f3ab50336dfd857bca1011) #91
* [45bf3a9](https://github.com/BCDA-APS/apstools/commit/45bf3a90cbb4d4c6518511e2f468812bd937793a) #87, put colon with prefix, like the other Devices
* [af1a737](https://github.com/BCDA-APS/apstools/commit/af1a737a6cc16dd40290e4076ed9e3beec1d48da) pairwise
* [f0c03ee](https://github.com/BCDA-APS/apstools/commit/f0c03ee7c0b7260b28cf5e3df4ac9dd4caa49289) #92 MNT
* [91608c8](https://github.com/BCDA-APS/apstools/commit/91608c885681e70a89bc5834222812a4edfa190e) #92 ENH trim_string_for_EPICS
* [430e37b](https://github.com/BCDA-APS/apstools/commit/430e37b4ba18909704f6199bf49ca620996bc964) #92 MNT planify
* [fe4db8f](https://github.com/BCDA-APS/apstools/commit/fe4db8fc793cfc383f0b62180c51d74031972b9d) #92 DOC
* [0a4b239](https://github.com/BCDA-APS/apstools/commit/0a4b23948f3c89692b50935b4b0a927d66905c98) #92 BusyStatus
* [3482556](https://github.com/BCDA-APS/apstools/commit/34825561d49440e15e57dc1f91048cb85e344aab) #92 Struck3820
* [14d9820](https://github.com/BCDA-APS/apstools/commit/14d9820166c557750382d747cd9a415b93cf41e2) #92 KohzuSeqCtl_Monochromator
* [b082b54](https://github.com/BCDA-APS/apstools/commit/b082b54bf554e05d881b434cc421232f1886483a) #92 DCM_Feedback
* [c047f6c](https://github.com/BCDA-APS/apstools/commit/c047f6cf3bfa7cdca71397b418dcf516ef2c9981) #92 sorting the modules
* [05c0bbf](https://github.com/BCDA-APS/apstools/commit/05c0bbf34ac6816e053c748e0509739889568973) #92 move DCM_Feedback back to USAXS
* [82e62ad](https://github.com/BCDA-APS/apstools/commit/82e62ad7b4315be66b817abb6919138a13521e84) DOC
* [7b2f0b2](https://github.com/BCDA-APS/apstools/commit/7b2f0b2c27eb255ddddcf8027b936500972aca4e) pydev is thrashing the .pydevproject file
* [18a5066](https://github.com/BCDA-APS/apstools/commit/18a5066827596ce391888743ed0cd1b74b0aeb5a) MNT versioneer
* [bc07754](https://github.com/BCDA-APS/apstools/commit/bc077544dd8a59ba859cb8094a12f45a6d8caa48) succumbing to the numbness of "dirty" version
* [fe8ccee](https://github.com/BCDA-APS/apstools/commit/fe8ccee3fea05c103ecb11b08b918c0beb3546e1) history again
* [11fbc87](https://github.com/BCDA-APS/apstools/commit/11fbc8759a11fbb310fe2b364f061e6d7c000770) #93 nscan
* [4a86b26](https://github.com/BCDA-APS/apstools/commit/4a86b262dfbb3157079a1b4ec2f2e98a0f2ef8fb) fixes #94
* [3ed69c0](https://github.com/BCDA-APS/apstools/commit/3ed69c05be5a91f9f5fd85d5c18a753cf7e27ec5) #93 tuneaxis
* [f017d88](https://github.com/BCDA-APS/apstools/commit/f017d88bbb25a434da7b946d2475be4f2670ff05) #93 use lesson3 to put something in the new, empty mongodb
* [53ab07b](https://github.com/BCDA-APS/apstools/commit/53ab07b28f32dc50ceff2eb09235b6a387124b1e) fixes #93 SPEC data files
* [9979c52](https://github.com/BCDA-APS/apstools/commit/9979c52dfe0622fb7b68f7de587d1579c02964ad) fixes #95
* [a56547b](https://github.com/BCDA-APS/apstools/commit/a56547bd21bcb6abfa5c69018803a919b86a65dc) simple rename
* [a97f3bd](https://github.com/BCDA-APS/apstools/commit/a97f3bd1800ab8722d0072750c2892cc0a708c3d) DOC
* [fbd0cba](https://github.com/BCDA-APS/apstools/commit/fbd0cbaca4d705cf7c61ce97f0f40a75caeebab2) show how many items in the snapshot
* [69046dd](https://github.com/BCDA-APS/apstools/commit/69046dd41d82c9178699818ba17053c8a4e9a579) fixes #96 with simple Tkinter GUI
* [889cc51](https://github.com/BCDA-APS/apstools/commit/889cc51faad1ca8c8da681d5e95687926577c445) #96
* [e14be6a](https://github.com/BCDA-APS/apstools/commit/e14be6a2d5ffebb495ecebac57cab19cc21a86f4) MNT column headers & full uuid
* [9473769](https://github.com/BCDA-APS/apstools/commit/9473769e8a02ef333d185a6cd29be28d2bcb0c6c) fixes #97
* [7a2b52c](https://github.com/BCDA-APS/apstools/commit/7a2b52c1616959e1967c6c63a54096e5579bfd3e) fixes #98
* [6edce85](https://github.com/BCDA-APS/apstools/commit/6edce85807bc0e5836f149369096316364b6803b) MNT: white space
* [adcd90e](https://github.com/BCDA-APS/apstools/commit/adcd90e22834c5147f443d2c154b9e6f55f0f679) from USAXS
* [a9e80c9](https://github.com/BCDA-APS/apstools/commit/a9e80c9c201405c80d6dbc7fa87aac3e4e4612cb) DOC
* [4f8000f](https://github.com/BCDA-APS/apstools/commit/4f8000f4f90d4a99585708aa435f8863cb3363e9) change newfile signature, switch most to f-strings
* [21ca18b](https://github.com/BCDA-APS/apstools/commit/21ca18ba197b036d9d0887f0153220ee9945fee3) receive comments at any time, not just during a scan
* [3786427](https://github.com/BCDA-APS/apstools/commit/378642715b1c8958504c5aef818cb5a1e273db78) DOC write databroker scan to SPEC file
* [45b45c3](https://github.com/BCDA-APS/apstools/commit/45b45c397dda872882b91782326125770488187e) DOC
* [0780f49](https://github.com/BCDA-APS/apstools/commit/0780f496178fcf6860fe9e9e96487f415795eabf) fixes #72
* [b486998](https://github.com/BCDA-APS/apstools/commit/b486998dd58a35f0e4126dec1ff7344243188f4a) #99 that scheme is no good, can't see or select anything
* [d612b0b](https://github.com/BCDA-APS/apstools/commit/d612b0b776d11a866b1435e7cd33e155275b5acf) #99 no good, still cannot see or control selected text for clipboard
* [fab7ca9](https://github.com/BCDA-APS/apstools/commit/fab7ca97e46803a0ed328a86dc88759dba437a9a) #99 still cannot see what is highlighted
* [212ffb0](https://github.com/BCDA-APS/apstools/commit/212ffb0359dbac86823846dbc392db9de535dfcc) #99 cannot see highlight, copy has no effect, much worse
* [d94a582](https://github.com/BCDA-APS/apstools/commit/d94a582637b4aff4c38fe2933639c006a0f0d1db) #99 restore back to original code for now
* [ecf32f3](https://github.com/BCDA-APS/apstools/commit/ecf32f30eb3f7b6937f0ef633e9019405874ee08) could specify alternate config
* [96dc1a2](https://github.com/BCDA-APS/apstools/commit/96dc1a203a5f3ec2ab57c61e2157fbb94cc3e82c) expose that up the call tree
* [a842eca](https://github.com/BCDA-APS/apstools/commit/a842eca1a1ca7cc600e4ec74e0e5fae196371024) test with other mongodb configurations
* [4121cd8](https://github.com/BCDA-APS/apstools/commit/4121cd876b7fdb6c45b8476f24550863bab74496) thrashing?
* [68021ae](https://github.com/BCDA-APS/apstools/commit/68021aeb82e32660646ceb1f5e879d642c3ac9e6) dot access may be removed in the future, switch to dictionary-style
* [a55bf7b](https://github.com/BCDA-APS/apstools/commit/a55bf7bca5e497dea8ffba290326e3ecd96e63e9) make life a little easier for developer
* [b7ff5c0](https://github.com/BCDA-APS/apstools/commit/b7ff5c018e5b56de28d689c29cfbf32236109f04) simplify for developer
* [507765c](https://github.com/BCDA-APS/apstools/commit/507765c348c8968ffd17d016fab0a63848860493) WIP
* [6cfd3be](https://github.com/BCDA-APS/apstools/commit/6cfd3be04ec7bf8c8a4c0d63f09bf61ded39efc6) fixes #99 (commit d612b0b _was_ good enough)
* [4dcbc63](https://github.com/BCDA-APS/apstools/commit/4dcbc6389c4f35bb54d8caa0407e420621ff0bab) #99 cleanup (aka Columbo)
* [c14d1d5](https://github.com/BCDA-APS/apstools/commit/c14d1d52ca6903e616e9715ae1551c0a61764d7a) DOC
* [d392dd1](https://github.com/BCDA-APS/apstools/commit/d392dd1d112faa7b81bf363e7043d17931bf33ee) #100 prepare a test routine for use in debugger
* [5089964](https://github.com/BCDA-APS/apstools/commit/5089964959742125a4cad2b2eca8d5c4a2ac2083) whitespace
* [893869d](https://github.com/BCDA-APS/apstools/commit/893869de0ef8267eeedbda7a33d77b1159bf1344) #100 WIP works with bp.scan, what about others such as mesh?
* [e1b8127](https://github.com/BCDA-APS/apstools/commit/e1b8127c664acc04c90ea24793cca670b114f2ec) #100: of plans (count, fly, grid, scan, nscan, custom)
* [d33a9b5](https://github.com/BCDA-APS/apstools/commit/d33a9b59e90760b8c108164a40163d7be5f3c8cc) fixes #100  AND code is simpler!
* [60de551](https://github.com/BCDA-APS/apstools/commit/60de551c9ca6c2ebd23f68d074f8e4076e574dc8) Merge branch 'master' of https://github.com/BCDA-APS/apstools
* [7c0a87b](https://github.com/BCDA-APS/apstools/commit/7c0a87b581a4a0bd9f06ee7e4e6cb55316dece75) revised specwriter - update the example
* [0789afd](https://github.com/BCDA-APS/apstools/commit/0789afd0853b73663ef0a34cbf2140dcd4cff61e) #100 re-arrange EPOCH and final keyset
* [fbbcefe](https://github.com/BCDA-APS/apstools/commit/fbbcefe2fe678df53d9b2f8088cc4afa0862c3d7) could become moot anticipating changes in ophyd.scaler.ScalerCH
* [5862823](https://github.com/BCDA-APS/apstools/commit/586282339c16b854586265a5cd664d492e424e73) fixes #102
* [dd64b16](https://github.com/BCDA-APS/apstools/commit/dd64b169ecca97e6425a0c966e46e176a8d4e704) MNT tagging
* [a44ff24](https://github.com/BCDA-APS/apstools/commit/a44ff2461ee811fc4af38f84c7c25ff2c109e990) ENH #5 add CI tests for py3.7
* [72da4d2](https://github.com/BCDA-APS/apstools/commit/72da4d2e51c0b50adf74189c419300950123f765) #5 DOC
* [dcac3b6](https://github.com/BCDA-APS/apstools/commit/dcac3b6d91367ed3c0cb834279e9b546b1afda1f) ignore developer's test code
* [8ef1c51](https://github.com/BCDA-APS/apstools/commit/8ef1c518ec55e442358352c0360d16a0b8e2e449) fixes #5
* [c10183a](https://github.com/BCDA-APS/apstools/commit/c10183a40d6cbd88e3919b2447bf9eb8537610f0) #96 DOC planning is now complete
* [3598af8](https://github.com/BCDA-APS/apstools/commit/3598af8b943864c9886ad51269dbdf4337c730f2) no CI on py3.7 for now
* [cc53dfb](https://github.com/BCDA-APS/apstools/commit/cc53dfb288b696a96b5039794f330dc856be1ea9) DOC on usage
* [1f7d981](https://github.com/BCDA-APS/apstools/commit/1f7d981dd7eefd181b4ad34fc3138da097c04ce4) #103
* [c89a6ca](https://github.com/BCDA-APS/apstools/commit/c89a6cae6de70b33d9134c2152d1c632e58417e4) #103
* [ea5f92d](https://github.com/BCDA-APS/apstools/commit/ea5f92d8708b8581565909d359930e7818aee95f) #103 relocate/rename the LICENSE.txt file
* [2cdaac1](https://github.com/BCDA-APS/apstools/commit/2cdaac1973d77dc022bd76de3e9bdaddc7c6a070) #103 consistent references to LICENSE.txt
* [638c180](https://github.com/BCDA-APS/apstools/commit/638c1808b92672384f2d08faa0354c18b834a1f6) #103 generalize conda-build config file
* [bfebc5b](https://github.com/BCDA-APS/apstools/commit/bfebc5b26f54fd48d0e296f9b174f1f1e0a57149) #103 variants: py36 & py37
* [47cff8a](https://github.com/BCDA-APS/apstools/commit/47cff8a87a15c583d96b74678fa3bd2f2a8bb26b) #103 turning off variants for now
* [bf85d34](https://github.com/BCDA-APS/apstools/commit/bf85d3468d059a15afad8ca09d99c2d185f56295) #103 WIP - failing to build
