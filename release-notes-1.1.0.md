## milestone-1.1.0

It takes a couple steps to upgrade a conda installation from version 2019.nnnn to newer version 1.1.0

- add a declaration of `apstools < 2000` in the `conda-meta/pinned` file in the conda environment
- `conda update -c aps-anl-tag -c aps-anl-dev apstools` (should change to 1.1.0)

It may still be necessary to uninstall and reinstall apstools to effect an update:

    conda uninstall -y apstools
    conda install -c aps-anl-tag -c aps-anl-dev apstools


**milestone**: [milestone-1.1.0](https://api.github.com/repos/BCDA-APS/apstools/milestones/5)

section | number
-----  |  -----
New Tags |  2
Pull Requests |  0
Issues |  19
Commits |  64

### Tags

* [4d87c56](https://github.com/BCDA-APS/apstools/commit/4d87c56471258927e9decd8c28f66f970859bc47) 2019.0320.0
* [b9f3d19](https://github.com/BCDA-APS/apstools/commit/b9f3d19656bc6dd8bf2977153b71400d2fb96bc4) 2019.0321.1

### Pull Requests


### Issues

* [#76](https://github.com/BCDA-APS/apstools/issues/76) configure & use custom conda enviro on RTD
* [#90](https://github.com/BCDA-APS/apstools/issues/90) avoid running blocking code during *summarize_plan()*
* [#96](https://github.com/BCDA-APS/apstools/issues/96) need a GUI to browse and display snapshots
* [#103](https://github.com/BCDA-APS/apstools/issues/103) create conda recipe
* [#104](https://github.com/BCDA-APS/apstools/issues/104) in sscanDevice, add signals for collected array
* [#105](https://github.com/BCDA-APS/apstools/issues/105) sscanDevice: add select_channels() method
* [#106](https://github.com/BCDA-APS/apstools/issues/106) need support for synApps saveData
* [#108](https://github.com/BCDA-APS/apstools/issues/108) plans.sscan_step_1D(): generalize
* [#110](https://github.com/BCDA-APS/apstools/issues/110) bluesky_snapshot_viewer : Exception in Tkinter callback
* [#111](https://github.com/BCDA-APS/apstools/issues/111) show software license in documentation
* [#112](https://github.com/BCDA-APS/apstools/issues/112) hangs while installing mono_shutter.pss_state suspender
* [#114](https://github.com/BCDA-APS/apstools/issues/114) make a plan to run batch of scans from a spreadsheet file
* [#116](https://github.com/BCDA-APS/apstools/issues/116) in ExcelDatabaseFileBase, ignore data outside of table boundaries
* [#117](https://github.com/BCDA-APS/apstools/issues/117) sscan exsc attribute renamed - .set() method needs to change with this
* [#118](https://github.com/BCDA-APS/apstools/issues/118) bluesky_snapshot_viewer GUI needs documentation
* [#119](https://github.com/BCDA-APS/apstools/issues/119) DOC: Describe how to format Excel spreadsheet
* [#120](https://github.com/BCDA-APS/apstools/issues/120) DOC: Describe which Excel support to use.
* [#121](https://github.com/BCDA-APS/apstools/issues/121) revise sample_example.xlsx spreadsheet
* [#123](https://github.com/BCDA-APS/apstools/issues/123) switch to semantic versioning

### Commits

* [67f815a](https://github.com/BCDA-APS/apstools/commit/67f815a7a0f36871e16d9f8f867a89524609d128) DOC: white space between lines
* [5e0fdad](https://github.com/BCDA-APS/apstools/commit/5e0fdade401c41d3af681b9b4b20645b511cbebf) DOC: indentation
* [39f9f44](https://github.com/BCDA-APS/apstools/commit/39f9f44322c809309302814d6b8b84e4c3c5d18c) fixes #104
* [cccd036](https://github.com/BCDA-APS/apstools/commit/cccd036b12dde63224222f2a30d11ddf0e3a5127) #105 WIP
* [c870fe2](https://github.com/BCDA-APS/apstools/commit/c870fe2eb7ef4f67fa51252728f0237592d49d64) fixes #105
* [dcd8500](https://github.com/BCDA-APS/apstools/commit/dcd85000a1823e6e37ac5451387faa60610f5463) #105
* [1885065](https://github.com/BCDA-APS/apstools/commit/1885065eb18809d39fe1de0bc6174ca829740a65) #105 WIP
* [35f4277](https://github.com/BCDA-APS/apstools/commit/35f427718848bc2d92180bae6862d70813d4fa1c) #105 more descriptive names
* [85231cc](https://github.com/BCDA-APS/apstools/commit/85231ccb5fb82acd51e248fe4d0f400b6b4bce11) #105 support for saveData
* [234c269](https://github.com/BCDA-APS/apstools/commit/234c26941a6b588e7e6c1a42e6ac8072227d1ea2) #105 end with blank line
* [eaf30aa](https://github.com/BCDA-APS/apstools/commit/eaf30aafec4ca7a5c03d6871215116ac7c0fd037) #105 DOC
* [182674f](https://github.com/BCDA-APS/apstools/commit/182674f5740acfac4eedaed147551a922edaf429) WIP
* [82bd8ea](https://github.com/BCDA-APS/apstools/commit/82bd8ea7e0d979bd4d50b6373ebe80de172636e1) #91 move here
* [3de4770](https://github.com/BCDA-APS/apstools/commit/3de4770030b82939536555850dfbaf4e818c4e91) #91 #91 move here - WIP
* [4670659](https://github.com/BCDA-APS/apstools/commit/467065972eede56da1bc63083f85100d484bb2cf) #91 WIP
* [3275ae6](https://github.com/BCDA-APS/apstools/commit/3275ae6918fd344edeb5847498f1fd42f327cf8d) #91 should use a plan for simple 1D step sscan
* [315ab9d](https://github.com/BCDA-APS/apstools/commit/315ab9d0cfee4abc9d2350fb7249fb4cf0869e30) #91 phoenix (again)
* [9bf25f8](https://github.com/BCDA-APS/apstools/commit/9bf25f8e45126ed64d131a3fb9fc798cb7b99f35) #91 working Flyer - still use a plan instead
* [14cb6de](https://github.com/BCDA-APS/apstools/commit/14cb6de44682a72fbf25e9802f607991a3d8a248) #61 WIP
* [0d1b343](https://github.com/BCDA-APS/apstools/commit/0d1b34309885f6c1b82ecf2ed95d8de18871e0d8) #91 demo of working plan
* [77411a3](https://github.com/BCDA-APS/apstools/commit/77411a37156f7d48e0a3c1d791e98586e345d032) fixes #91
* [b5cc57c](https://github.com/BCDA-APS/apstools/commit/b5cc57cee754d42d75ee9a07db2d5f9b9dd5e02f) #91 DOC
* [83ef4e9](https://github.com/BCDA-APS/apstools/commit/83ef4e924147166e9e97ab3282ce31d01b987e02) #108 change plan name
* [f119ee8](https://github.com/BCDA-APS/apstools/commit/f119ee8dec396807da8fbadeabd00a335a6e8230) #108 setup working notebook
* [e1bb7df](https://github.com/BCDA-APS/apstools/commit/e1bb7dfd3d220c0b0b62bf28297fb5bc7ff04b89) #108 add kwarg: poll_delay_s
* [ef66072](https://github.com/BCDA-APS/apstools/commit/ef660725c8c2facf9b3a271701c15bb40a028700) #108 added kwarg: device_settings_stream
* [bfa26d9](https://github.com/BCDA-APS/apstools/commit/bfa26d9661f79c4e82514971fc35d3916065fcdd) #108 added kwarg: running_stream
* [d6de309](https://github.com/BCDA-APS/apstools/commit/d6de309a312389dbf22ada23765e2a2c4f15ed08) #108 added kwarg: final_array_stream
* [fe4c40f](https://github.com/BCDA-APS/apstools/commit/fe4c40f9bfcd0237fd8690b5129d888639812ad4) #108 adjust device_settings_stream
* [6876c0f](https://github.com/BCDA-APS/apstools/commit/6876c0fc6a81b652c7ff8a3f1cd52d8a522676db) fixes #108 added kwarg: phase_timeout_s
* [ad4423f](https://github.com/BCDA-APS/apstools/commit/ad4423f916589c6bbb94683d4f133c58a46d81c9) #91 relocate this developer code
* [4d87c56](https://github.com/BCDA-APS/apstools/commit/4d87c56471258927e9decd8c28f66f970859bc47) #108 minor
* [d457a77](https://github.com/BCDA-APS/apstools/commit/d457a775d9406c992498eaf62c67908bb9274df1) #103 applying lessons learned from pyRestTable
* [f39a7f3](https://github.com/BCDA-APS/apstools/commit/f39a7f3eab0abdeefde2e39fe2c9caecb78e1cdc) #103
* [b9f3d19](https://github.com/BCDA-APS/apstools/commit/b9f3d19656bc6dd8bf2977153b71400d2fb96bc4) #103 DOC
* [29cacff](https://github.com/BCDA-APS/apstools/commit/29cacfffa6c165661a04ffa18aeadef19a4d2ac0) badges
* [a898bb6](https://github.com/BCDA-APS/apstools/commit/a898bb6ccc772a088da694dde742eae331771859) tag v release conda package badges
* [06c54d6](https://github.com/BCDA-APS/apstools/commit/06c54d6701d97ab2137bb706f8a4be0d47e39cb9) fixes #111
* [441469d](https://github.com/BCDA-APS/apstools/commit/441469d914caa6f6e19bf13367476d06bd531806) fixes #113
* [d4c6b4a](https://github.com/BCDA-APS/apstools/commit/d4c6b4a8432395067972c727845330cc75255b8c) fix #110 use correct databroker search syntax
* [aa9c8e9](https://github.com/BCDA-APS/apstools/commit/aa9c8e9dda102e27e8ecc4a1bd4116f1a008405c) column heads in words
* [39962ee](https://github.com/BCDA-APS/apstools/commit/39962ee1af4799d4797c2913391d869b5f232a4a) #114 add example spreadsheet
* [161a7f1](https://github.com/BCDA-APS/apstools/commit/161a7f12ebe898568cbaf2b3cda1a5eaa38188b6) #114 add example using a notebook
* [ca86b34](https://github.com/BCDA-APS/apstools/commit/ca86b34bc81d9edbfdaa06c6a98d46a0a3bf7ceb) fixes #114
* [2bbadba](https://github.com/BCDA-APS/apstools/commit/2bbadba643949a0fcba704971dbd65088917f34b) #114 stragglers ... always
* [7974578](https://github.com/BCDA-APS/apstools/commit/7974578bb6c237660b2349fd6e376649e36ef704) #114
* [f16c237](https://github.com/BCDA-APS/apstools/commit/f16c237e9214865ba247643b59cb04703e16f344) #114 DOC
* [ebe4ca2](https://github.com/BCDA-APS/apstools/commit/ebe4ca289ed817b457b9ad401b811e7d18bd0119) #114
* [b8441cf](https://github.com/BCDA-APS/apstools/commit/b8441cf80630a47298cb6a701cd82b73ba92d861) #114 DOC
* [6fe9bbe](https://github.com/BCDA-APS/apstools/commit/6fe9bbee7104a46ee07dbf064369b01b5ba3deca) #114 move metadata gethering point
* [485c648](https://github.com/BCDA-APS/apstools/commit/485c6486b5f386ca0ac52885314206bb3ff98a5b) fixes #117
* [49954d1](https://github.com/BCDA-APS/apstools/commit/49954d1f77c97271ee49098970777b1ca641b2c9) #114 DOC
* [0b810f7](https://github.com/BCDA-APS/apstools/commit/0b810f72078cd23ea6976c0eeb9b0d4299118f03) #114 DOC SYNC
* [7f017bf](https://github.com/BCDA-APS/apstools/commit/7f017bf255a3b6680b972c9c62aab2cd715365db) #116 Excel spreadsheet for testing
* [fcff17c](https://github.com/BCDA-APS/apstools/commit/fcff17c401558f862e3d6a8a46cf42755ce4bd47) #116 add feature
* [8a17419](https://github.com/BCDA-APS/apstools/commit/8a1741924a992c1bbe0a947411d9e70cfd02d324) fixes #116 add unit testing
* [6fd10e2](https://github.com/BCDA-APS/apstools/commit/6fd10e259edce77abe62c787170970ade3385cfd) #116 disable excel unit test for now
* [fa0c82e](https://github.com/BCDA-APS/apstools/commit/fa0c82e5333067c10e7d097001fd46bb64d5d5f9) PKG more requirements
* [95383d8](https://github.com/BCDA-APS/apstools/commit/95383d8c7e1ceda31c3df9782a5aaeaedd9c0b2e) #118 screenshot
* [f06b974](https://github.com/BCDA-APS/apstools/commit/f06b9741a98f0268b2016a39bf66c1cfbc33e28d) fixes #118
* [8602238](https://github.com/BCDA-APS/apstools/commit/860223827837ebb39de1119dfa2c0866fcdb18e9) fixes #121
* [eb37185](https://github.com/BCDA-APS/apstools/commit/eb37185f8e6a5e630fe0a72529a32cb24656c60b) DOC #123
* [54d1512](https://github.com/BCDA-APS/apstools/commit/54d1512b875e8459fdc34ec8fc27637a33a4703e) DOC fixes #120
* [edc7486](https://github.com/BCDA-APS/apstools/commit/edc7486a535370d3687005374cf939f7807cddc9) DOC fixes #119

