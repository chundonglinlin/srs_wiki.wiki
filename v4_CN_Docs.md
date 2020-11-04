**[HOME](Home) > [CN] > [v4_CN_Docs](#)**

**代码提交列表** [Commits](https://github.com/ossrs/srs/commits/feature/rtc)  
---

### 2020-10-23

---

### 2020-10-22

**RTC: Use FFmpeg to transcode aac to opus**
* commit: [d5a0ad3](https://github.com/ossrs/srs/commit/d5a0ad3dd8b6234011737c86027091f296783f7d)
* files:  
    > trunk/src/app/srs_app_rtc_codec.cpp  
    trunk/src/app/srs_app_rtc_codec.hpp  
    trunk/src/app/srs_app_rtc_source.cpp

**ST: Allow set the default stack size**
* commit: [97880f6bb7](https://github.com/ossrs/srs/commit/97880f6bb7fbe247c628459a62933970e9497a27)
* files:  
    > trunk/src/app/srs_app_recv_thread.cpp  
    trunk/src/app/srs_app_st.cpp  
    trunk/src/app/srs_app_st.hpp  

***

### 2020-10-19

**RTC: add comment for DTLS packet**
* commit: [a14f26971b](https://github.com/ossrs/srs/commit/a14f26971bf448f27d7f37318b1d30bf89da857f)
* files:  
    > trunk/src/app/srs_app_rtc_dtls.cpp


***

### 2020-10-14

**RTC: Refine js for player** 
* commit: [9ef8e1bd86](https://github.com/ossrs/srs/commit/9ef8e1bd862206393bab9b532e7c824f1e8f5227)
* files:  
    > trunk/research/players/rtc_player.html

**RTC: Refine js for player** 
* commit: [72f87e7cbc](https://github.com/ossrs/srs/commit/72f87e7cbc0966987648959187c156a9d6840690)
* files:  
    > trunk/research/players/rtc_player.html

**Merge branch 'develop' into feature/rtc**
* commit: [07ea73390](https://github.com/ossrs/srs/commit/07ea733901fff41706e9fb11ce5ac61dff94b341)
* files:  
    > README.md  
    trunk/src/core/srs_core_version3.hpp

**Merge branch '4.0release' into develop**
* commit: [bce55d278](https://github.com/ossrs/srs/commit/bce55d27898270d2bdb4e7d88f6d9a705a390dc7)
* files:  
    > README.md  
    trunk/src/core/srs_core_version3.hpp
    trunk/src/protocol/srs_protocol_kbps.cpp

**Merge branch '3.0release' into 4.0release**
* commit: [913d920ec](https://github.com/ossrs/srs/commit/913d920ec5844c2a33dffec414caf4b3741cf204)
* files:  
    > README.md  
    trunk/src/core/srs_core_version3.hpp  
    trunk/src/protocol/srs_protocol_kbps.cpp

**Fix [#1987](https://github.com/ossrs/srs/issues/1987), Fix Kbps resample bug. 3.0.145**
* commit: [3f3a23f9](https://github.com/ossrs/srs/commit/3f3a23f97808afdef95ba0a7db0e71fc5347a7e6)
* files:  
    > README.md  
    trunk/src/core/srs_core_version3.hpp

**Fix Kbps resample bug**
* commit: [9c11e507](https://github.com/ossrs/srs/commit/9c11e5077f5f73550df6e3f0b2d1a1270eef95ed)
* files:  
    > trunk/src/protocol/srs_protocol_kbps.cpp
---
### 2020-10-10

**Merge branch 'develop' into feature/rtc**
* commit: [b602aef](https://github.com/ossrs/srs/commit/b602aef56f88d2570b35a139bcb4d2ac486db828)
* files:  
    > README.md  
    trunk/src/core/srs_core.hpp  
    trunk/src/core/srs_core_version3.hpp  
    trunk/src/kernel/srs_kernel_utility.cpp  
    trunk/src/main/srs_main_server.cpp

**Merge branch '4.0release' into develop**
* commit: [39dc118](https://github.com/ossrs/srs/commit/39dc118c007c1c4389e7ec205c3613b4ef3df57b)
* files:  
    > README.md  
    trunk/src/core/srs_core.hpp  
    trunk/src/core/srs_core_version3.hpp  
    trunk/src/kernel/srs_kernel_utility.cpp  
    trunk/src/main/srs_main_server.cpp

**Merge 3.0release**
* commit: [20293e7e](https://github.com/ossrs/srs/commit/20293e7e5dcdc6837b40ef202ee9ace50c3e2c00)
* files:  
    > README.md  
    trunk/src/core/srs_core.hpp  
    trunk/src/core/srs_core_version3.hpp  
    trunk/src/kernel/srs_kernel_utility.cpp  
    trunk/src/main/srs_main_server.cpp

**Release 3.0r1, 3.0.144**
* commit: [3809d43](https://github.com/ossrs/srs/commit/3809d43ee5a721f25d4d3ca985dfffd306d22166)
* files:  
    > README.md  

**Update README for (#1780](https://github.com/ossrs/srs/issues/1780)**
* commit: [3809d43](https://github.com/ossrs/srs/commit/5342596fc07de2f524dcf9be3b4283ec3dd4146d)
* files:  
    > README.md  
    trunk/src/core/srs_core_version3.hpp

**Change stable release to 3.0**
* commit: [726ac03e](https://github.com/ossrs/srs/commit/726ac03e2279793ba513493a2dfaa9cda7a078fa)
* files:  
    > trunk/configure  
    trunk/src/core/srs_core.hpp  
    trunk/src/main/srs_main_server.cpp  

**For [#1780](https://github.com/ossrs/srs/issues/1780), build fail on ubuntu:focal. 3.0.144**
* commit: [13af54171](https://github.com/ossrs/srs/commit/13af54171f2f809015560db88a55252c28c9ab85)
* files:  
    > trunk/src/core/srs_core.hpp  
    trunk/src/kernel/srs_kernel_utility.cpp  
    trunk/src/protocol/srs_protocol_utility.cpp

---
### 2020-10-03

**RTC: Refine DTLS ARQ, use step interval**
* commit: [ba6462aa](https://github.com/ossrs/srs/commit/ba6462aab477eaf26813b9b25d5feef4c2dab66d)
* files:  
    > trunk/src/app/srs_app_log.hpp  
    trunk/src/app/srs_app_rtc_dtls.cpp  
    trunk/src/app/srs_app_rtc_dtls.hpp  
    trunk/src/utest/srs_utest.hpp
    trunk/src/utest/srs_utest_rtc.cpp

**RTC: Refine utest for DTLS**
* commit: [e6139102](https://github.com/ossrs/srs/commit/e61391028ea4d0617ab3c718b667afa5842f12ac)
* files:  
    > trunk/src/utest/srs_utest_rtc.cpp

---
### 2020-10-02

**Refine resource manager, ignore unsubscribed handler**
* commit: [776f24cf3](https://github.com/ossrs/srs/commit/776f24cf3de45297f2d946f29da5efeb0480e420)
* files:  
    > trunk/src/app/srs_app_conn.cpp  
    trunk/src/app/srs_app_conn.hpp  
    trunk/src/app/srs_app_log.hpp  
    trunk/src/utest/srs_utest_rtc.cpp  
    

---