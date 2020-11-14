**[HOME](Home) > [CN] > [v4_CN_Docs](#)**

**代码提交列表** [Commits](https://github.com/ossrs/srs/commits/feature/rtc)  

---

### 2020-11-03

**For [#1657](https://github.com/ossrs/srs/issues/1657), support HTTPS client, for http-callback. 4.0.45**
* commit: []()
* files:  
    > README.md  
    trunk/auto/auto_headers.sh  
    trunk/auto/options.sh  
    trunk/conf/full.conf  
    trunk/configure  
    trunk/src/app/srs_app_heartbeat.cpp  
    trunk/src/app/srs_app_http_hooks.cpp  
    trunk/src/app/srs_app_rtc_dtls.cpp   
    trunk/src/core/srs_core_version4.hpp  
    trunk/src/kernel/srs_kernel_error.hpp  
    trunk/src/main/srs_main_ingest_hls.cpp  
    trunk/src/protocol/srs_service_http_client.cpp  
    trunk/src/protocol/srs_service_http_client.hpp  
    
**For [#1657](https://github.com/ossrs/srs/issues/1657), enable HTTPS by default**
* commit: [d2df045d](https://github.com/ossrs/srs/commit/d2df045d0e6bd087e0d26feccf0f4c614e2e300d)
* files:  
    > trunk/auto/depends.sh  
    trunk/auto/options.sh  
    trunk/src/protocol/srs_service_http_client.cpp  
    trunk/src/protocol/srs_service_http_client.hpp
    
**For [#1657](https://github.com/ossrs/srs/issues/1657), Refine https-client code**
* commit: [5577d19b617](https://github.com/ossrs/srs/commit/5577d19b617fac0fd0ab0e5adc249a7d40cc30b3)
* files:  
    > trunk/src/protocol/srs_service_http_client.cpp  
    

    
**For [#1657](https://github.com/ossrs/srs/issues/1657), support HTTPS client, for http-callback. 4.0.45**
* commit: [d552a1a5f](https://github.com/ossrs/srs/commit/d552a1a5fbb61f2e06c2f1537a4aaf24f28b2c4e)
* files:  
    > README.md  
    trunk/auto/auto_headers.sh  
    trunk/auto/options.sh  
    trunk/conf/full.conf  
    trunk/configure  
    trunk/src/app/srs_app_heartbeat.cpp  
    trunk/src/app/srs_app_http_hooks.cpp  
    trunk/src/app/srs_app_rtc_dtls.cpp  
    trunk/src/core/srs_core_version4.hpp  
    trunk/src/kernel/srs_kernel_error.hpp  
    trunk/src/main/srs_main_ingest_hls.cpp  
    trunk/src/protocol/srs_service_http_client.cpp  
    trunk/src/protocol/srs_service_http_client.hpp

---

### 2020-11-02

**Player: Refine code**
* commit: [08e19406eff](https://github.com/ossrs/srs/commit/08e19406eff93dd6e1a310769f5a00695f75f850)
* files:  
    > trunk/research/players/index.html  
    trunk/research/players/js/srs.page.js  
    trunk/research/players/js/winlin.utility.js  
    trunk/research/players/rtc_player.html  
    trunk/research/players/srs_player.html  
    
---

### 2020-10-31

**Release 3.0-r2, 3.0.153**
* commit: [d98a85b3687a](https://github.com/ossrs/srs/commit/d98a85b3687a492bfc94d87c6e82fa534a106625)
* files:  
    > README.md  
    

**Refine cid for source**
* commit: [a28f98581](https://github.com/ossrs/srs/commit/a28f98581ed8f60e5060753f19865211636c5b25)
* files:  
    > trunk/src/app/srs_app_rtc_conn.cpp  
    trunk/src/app/srs_app_rtc_source.cpp  
    trunk/src/app/srs_app_source.cpp

**Merge SRS3.0**
* commit: [365d3b8bda](https://github.com/ossrs/srs/commit/365d3b8bdaa11ff58f9693b5beb77726916e7a8f)
* files:
    > README.md  
    trunk/.gitignore  
    trunk/auto/depends.sh  
    trunk/src/app/srs_app_server.cpp  
    trunk/src/core/srs_core_version3.hpp

**Fix [#509](https://github.com/ossrs/srs/issues/509), Always malloc stack on heap. 3.0.153**
* commit: [9a963c6](https://github.com/ossrs/srs/commit/9a963c6fd2514bba74548010a27905a92fa600b4)
* files:  
    > README.md  
    trunk/.gitignore  
    trunk/auto/depends.sh  
    trunk/src/app/srs_app_server.cpp


**Update**
* commit: [e71d770a2](https://github.com/ossrs/srs/commit/e71d770a2669bbdbdab39cb0816e296e310542a0)
* files:  
    > trunk/research/st/huge-threads.cpp

**Research: Add huge coroutine test program**
* commit: [e830ca7d0](https://github.com/ossrs/srs/commit/e830ca7d0c0eef25e53517ed0f6c623a0fc63c8d)
* files:  
    > trunk/research/st/huge-threads.cpp  
    

**Support gdb/srs.py to stat coroutines. 4.0.44**
* commit: [71c9732bff](https://github.com/ossrs/srs/commit/71c9732bffcc2b7d29b7e19b57b07a744d9b3ece)
* files:  
    > README.md  
    trunk/gdb/srs.py  
    trunk/src/core/srs_core_version4.hpp

**Merge SRS3.0**
* commit: [8c1eca98b0c](https://github.com/ossrs/srs/commit/8c1eca98b0c3718d5c301d76973cdd684abaf7b1)
* files:  
    > README.md  
    trunk/src/app/srs_app_bandwidth.cpp
    trunk/src/app/srs_app_config.cpp
    trunk/src/app/srs_app_config.hpp
    trunk/src/app/srs_app_http_stream.cpp  
    trunk/src/app/srs_app_rtmp_conn.cpp  
    trunk/src/app/srs_app_source.cpp  
    trunk/src/app/srs_app_source.hpp  
    trunk/src/core/srs_core_version3.hpp  
    trunk/src/kernel/srs_kernel_file.cpp  
    trunk/src/kernel/srs_kernel_file.hpp  
    trunk/src/kernel/srs_kernel_utility.cpp  
    trunk/src/kernel/srs_kernel_utility.hpp  
    trunk/src/main/srs_main_server.cpp  
    trunk/src/protocol/srs_protocol_amf0.cpp  
    trunk/src/protocol/srs_protocol_amf0.hpp  
    trunk/src/protocol/srs_rtmp_handshake.cpp  
    trunk/src/protocol/srs_rtmp_handshake.hpp  
    trunk/src/utest/srs_utest_amf0.cpp  
    trunk/src/utest/srs_utest_config.hpp  
    trunk/src/utest/srs_utest_kernel.cpp  
    trunk/src/utest/srs_utest_protocol.cpp  
    trunk/src/utest/srs_utest_protocol.hpp  

**Remove some global elements for debugging. 3.0.152**
* commit: [86f8cbb5eb](https://github.com/ossrs/srs/commit/86f8cbb5eb2c566005f473765d7e18dda3f9b6d2)
* files:  
    > trunk/src/kernel/srs_kernel_file.cpp  
    trunk/src/kernel/srs_kernel_file.hpp  
    trunk/src/kernel/srs_kernel_utility.cpp  
    trunk/src/kernel/srs_kernel_utility.hpp  
    trunk/src/utest/srs_utest_kernel.cpp  
  

**Remove some global elements for debugging. 3.0.152**
* commit: [b34853968](https://github.com/ossrs/srs/commit/b3485396877f694909a654bf68932d4174abd334)
* files:  
    > README.md
    trunk/src/app/srs_app_bandwidth.cpp  
    trunk/src/app/srs_app_config.hpp  
    trunk/src/app/srs_app_source.cpp  
    trunk/src/protocol/srs_protocol_amf0.cpp  
    trunk/src/protocol/srs_protocol_amf0.hpp  
    trunk/src/protocol/srs_rtmp_handshake.cpp  
    trunk/src/protocol/srs_rtmp_handshake.hpp
    trunk/src/utest/srs_utest_amf0.cpp  
    trunk/src/utest/srs_utest_config.hpp  
    trunk/src/utest/srs_utest_protocol.cpp  
    trunk/src/utest/srs_utest_protocol.hpp

**Use global _srs_server for debugging. 3.0.151**
* commir: [9f9e3a5d4](https://github.com/ossrs/srs/commit/9f9e3a5d42573175168caed9a699bd6a5e14dc8e)
* files:  
    > trunk/src/core/srs_core_version3.hpp  
    trunk/src/main/srs_main_server.cpp

**Refine source cid, track previous one. 3.0.150**
* commit: [bf5e2add](https://github.com/ossrs/srs/commit/bf5e2add83e213e10ae5be4f9eb71dc59dbf2929)
* files:  
    > trunk/src/app/srs_app_http_stream.cpp  
    trunk/src/app/srs_app_rtmp_conn.cpp  
    trunk/src/app/srs_app_source.cpp  

**Research: Add simple ST**
* commit: [ae56293b2](https://github.com/ossrs/srs/commit/ae56293b27c0e4d7c111fbe9689d1ff4e2857db4)
* files:  
    > trunk/research/frame/st0.cpp

---

### 2020-10-30

**Research: Add mmap demo**
* commit: [941fdebd24](https://github.com/ossrs/srs/commit/941fdebd240d3473c47866372c19e4864a143213)
* files:  
    > trunk/research/frame/mmap0.cpp
    trunk/research/frame/mmap1.cpp

**Research: Update players**
* commit: [534fcabbd](https://github.com/ossrs/srs/commit/534fcabbd521523f69efb261914f516493b6123f)
* files:  
    > trunk/research/players/rtc_player.html  
    trunk/research/players/rtc_publisher.html  
    trunk/research/players/srs_gb28181.html  
    trunk/research/players/srs_player.html

---

### 2020-10-29

**Research: Add badalloc**
* commit: [44e550e52](https://github.com/ossrs/srs/commit/44e550e52315b078544bbb39868b02ca641098d7)
* files:  
    > trunk/research/frame/bad_alloc0.cpp
    trunk/research/frame/bad_alloc1.cpp

**Refine comments**
* commit: [a42da5744](https://github.com/ossrs/srs/commit/a42da574482e134103ba61ac254983fd9348bf87)
* files:  
    > trunk/research/frame/frame0.cpp 
    [函数调用过程、参数和寄存器](https://winlin.blog.csdn.net/article/details/109356535)
    trunk/research/frame/frame1.cpp

**Research: Learn about the function call**
* commit: [a7961e558](https://github.com/ossrs/srs/commit/a7961e558be461d41ae39032bded241fcbc26151)
* files:  
    > trunk/research/frame/frame0.cpp  
    trunk/research/frame/frame1.cpp

---

### 2020-10-28

**Merge branch '3.0release' into 4.0release**
* commit: [a060befeb](https://github.com/ossrs/srs/commit/a060befebfa029d9d2838c139731cb816759e9a5)
* files:  
    > trunk/etc/init.d/srs

**Refine player pages**
* commit: [5e7fe096a9](https://github.com/ossrs/srs/commit/5e7fe096a90acc2f3c726368675d5f75587ab05f)
* files:  
    > trunk/research/players/rtc_player.html
    trunk/research/players/rtc_publisher.html  
    trunk/research/players/srs_gb28181.html  
    trunk/research/players/srs_player.html  

---

### 2020-10-27

**Refine etc script to collect stderr logs**
* commit: [f08a1a1b101](https://github.com/ossrs/srs/commit/f08a1a1b101eeeabeb6f3fb97112d74c70a3846f)
    > trunk/etc/init.d/srs

---

### 2020-10-25

**Merge branch '3.0release' into 4.0release**
* commit: [07ecc2507](https://github.com/ossrs/srs/commit/07ecc25071899e57b1b64d61d2fad35044951d05)
* files:  
    > README.md  
    trunk/conf/hls.realtime.conf  
    trunk/src/core/srs_core_version3.hpp

**Add hls.realtime.conf for low-latency HLS. 3.0.149**
* commit: [7b683306519](https://github.com/ossrs/srs/commit/7b6833065190c7d009e874e26fff1e59ed73d947)
* files:  
    > README.md.  
    trunk/conf/hls.realtime.conf  
    trunk/src/core/srs_core_version3.hpp

---

### 2020-10-24

**Merge branch '3.0release' into 4.0release**
* commit: [adadbb7e9c1](https://github.com/ossrs/srs/commit/adadbb7e9c1bd350a34684fb360192ced1eeb5e7)
* files:  
    > README.md  
    trunk/etc/init.d/srs  
    trunk/src/app/srs_app_config.cpp  
    trunk/src/core/srs_core_version3.hpp

**Refine script and startup logs. 3.0.148**
* commit: [8445d5543b](https://github.com/ossrs/srs/commit/8445d5543b35de61fcaac5b7214357a6853ee2a4)
* files:  
    > README.md
    trunk/etc/init.d/srs
    trunk/src/app/srs_app_config.cpp
    trunk/src/core/srs_core_version3.hpp

---

### 2020-10-23

**Merge branch '3.0release' into 4.0release**
* commit: [99afdb361f1](https://github.com/ossrs/srs/commit/99afdb361f17494e7e9437b2b7f8fc16a141b175)
* files:  
    > trunk/auto/depends.sh

**Refine build script**
* commit: [aac170b75](https://github.com/ossrs/srs/commit/aac170b75e631ccffff1bc458a1fbe63621d3647)
* files:  
    > trunk/auto/depends.sh

**Merge branch '3.0release' into 4.0release**
* commit: [bc9896f91](https://github.com/ossrs/srs/commit/bc9896f91c04c645070db7320a89b868e35186e3)

**Refine build script**
* commit: [0a09b53fc](https://github.com/ossrs/srs/commit/0a09b53fc1eaa467219c8a2d7c45602b4040ce38)
* files:  
    > trunk/auto/depends.sh

**Merge SRS3**
* commit: [a51e2754](https://github.com/ossrs/srs/commit/a51e275414dd5279ba3142970f60574ce179fed9)
* files:  
    > README.md  
    trunk/auto/depends.sh  
    trunk/auto/options.sh  
    trunk/src/core/srs_core_version3.hpp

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