# IPTV Smart Playlist - Round 3 Report

- Last update: 2026-12-18 16:32:52 PST (America/Los_Angeles)
- Verification scope: **Cloud Verified only - NOT California Verified.** Streams were tested from this cloud environment; playback in California is not guaranteed.
- Sources: Guovin iptv-api result.m3u (primary) + iptv-org cn/hk/tw (second source) + public aggregator music hunt (see Round 2 section) + Round 3: iptv-org US & documentary, Free-TV, Radio Browser (see Round 3 section)

## Totals
- Candidate streams: 1024
- Working streams: 321
- Failed streams: 703
- Unique logical channels after dedup: 415
- Duplicate entries folded: 609
- Working streams >=1920x1080 (all, incl. backups): 165
- Working streams >=3840 wide / 4K (all, incl. backups): 4

## Output files (validated M3U entry counts)
- smart.m3u: 313 entries (top 3 working per channel)
- 1080p.m3u: 165 entries
- 4k.m3u: 4 entries
- backup.m3u: 31 entries

## Groups in smart.m3u (pure-Chinese group titles)
- 港澳频道: 18
- 央视: 60
- 广东频道: 20
- 地方卫视: 119
- 台湾频道: 4
- 体育频道: 4
- 新闻频道: 0
- 影视频道: 21
- 纪录频道: 5
- 少儿频道: 6
- 音乐频道: 6
- 电台: 25
- 美国频道: 25
- 其他: 0
- 其他 count in smart.m3u: 0

## Must-have channels (Stanley priority)
- 翡翠台: VERIFIED via direct (1920x1080 h264 50.0fps), 4 working source(s)
- 明珠台: VERIFIED via direct (1920x1080 h264 25.0fps), 1 working source(s)
- 无线新闻: VERIFIED via direct (1920x1080 h264 25.0fps), 2 working source(s)
- TVB星河: VERIFIED via direct (1280x720 h264 25.0fps), 2 working source(s)
- 凤凰中文: VERIFIED via direct (1920x1080 h264 50.0fps), 6 working source(s)
- 凤凰卫视: 本源中与上一频道为同一信号 (tvg-id 相同), 已由其可用源覆盖, 无独立源
- 凤凰资讯: VERIFIED via direct (1920x1080 h264 50.0fps), 1 working source(s)
- 凤凰香港: VERIFIED via direct (1920x1080 h264 25.0fps), 3 working source(s)
- ViuTV: VERIFIED via direct (1920x1080 h264 50.0fps), 1 working source(s)

## Round 2 upgrades
### Music channels （音乐频道）
- Category rule changed: 风云音乐 and CCTV-15 now classify into 音乐频道 (previously swallowed by 央视）. 音乐频道 entries in smart.m3u: 6
- CCTV-15 verdict: 4/10 sources working after full-ladder retest (best 1920x1080 h264 via direct)
- Music hunt source fanmingming: 82 entries scanned, 1 music candidates, 0 new candidate streams added to the pool
- Music hunt source vbskycn: 329 entries scanned, 2 music candidates, 1 new candidate streams added to the pool
- Music hunt source zbefine: 1286 entries scanned, 1 music candidates, 1 new candidate streams added to the pool
- Music hunt source yang-goodiptv: PENDING - fetch failed (HTTPError: HTTP Error 404: Not Found); its candidates were NOT included.
- Hunt-verified music channel: AMC音乐 (1920x1080 h264, 1 working source(s))
- Hunt-verified music channel: CGTN纪录 (1280x720 h264, 1 working source(s))

### Second source: iptv-org
- iptv-org (cn/hk/tw) fetched: 214 streams; 37 skipped as exact-URL duplicates of the Guovin pool; 100 skipped unmapped/ambiguous; 80 candidate streams tested with the full ladder
- iptv-org verified working: 11; of those, 6 became NEW working backups for existing channels
- Channels gaining the most iptv-org backups: 文化精品 +1, 高尔夫网球 +1, 内蒙古卫视 +1, 康巴卫视 +1, 安多卫视 +1, TVBS亚洲 +1
- NEW channels added (verified working, not present in the Guovin pool):
  - AMC音乐 [音乐频道] best 1920x1080 (source: hunt:vbskycn)
  - Bloomberg TV [美国频道] best 1920x1080 (source: free-tv+iptv-org-us)
  - CCTV-8K [央视] best 1920x1080 (source: iptv-org)
  - CCTV世界地理 [纪录频道] best 1920x1080 (source: iptv-org)
  - CGTN纪录 [纪录频道] best 1280x720 (source: hunt:vbskycn+hunt:zbefine)
  - Fubo Sports Network [美国频道] best 1920x1080 (source: iptv-org-us)
  - KALW电台 [电台] best 0x0 (source: radio-browser)
  - KQED公共电台 [电台] best 0x0 (source: radio-browser)
  - Real America's Voice [美国频道] best 1280x720 (source: free-tv+iptv-org-us)
  - 中国之声 [电台] best 0x0 (source: radio-browser)
  - 人间卫视 [台湾频道] best 1280x720 (source: iptv-org)
  - 北京音乐广播 [电台] best 0x0 (source: radio-browser)
  - 华语金曲500首 [电台] best 0x0 (source: radio-browser)
  - 原住民电视台 [台湾频道] best 1280x720 (source: iptv-org)
  - 新唐人亚太台 [台湾频道] best 854x480 (source: iptv-org)
  - 旧金山湾区中文电台KVTO [电台] best 0x0 (source: radio-browser)
  - 环球资讯广播 [电台] best 0x0 (source: radio-browser)
  - 纽约中国广播网 [电台] best 0x0 (source: radio-browser)
  - 经典音乐广播 [电台] best 0x0 (source: radio-browser)
  - 经济之声 [电台] best 0x0 (source: radio-browser)
  - 美国中文电台（西雅图） [电台] best 0x0 (source: radio-browser)
  - 音乐之声 [电台] best 0x0 (source: radio-browser)
  - 香港电台普通话台 [电台] best 0x0 (source: official+radio-browser)
  - 香港电台第一台 [电台] best 0x0 (source: official+radio-browser)
  - 香港电台第二台 [电台] best 0x0 (source: official+radio-browser)

### Quality labels
- Display names in all M3U files now carry a verified-resolution tag (·4K / ·1080p / ·720p / ·标清； ·未验 for kept-unverified must-have fallbacks). tvg-id/tvg-name are unchanged; sources of a channel stay consecutive, best first.
- Backup-source name tags: in smart.m3u / 1080p.m3u / 4k.m3u, duplicate sources of a channel are tagged ·备用1 / ·备用2 before the quality tag (e.g. 翡翠台·备用1·1080p) so the best source (untagged) is easy to spot; backup.m3u itself carries no tags.

## Round 3 expansion
### US channels （美国频道）
- iptv-org US fetched 1539 entries -> 39 curated candidate streams; Free-TV USA group 28 entries -> 9 curated candidates; US-Chinese hunt in Chinese aggregators -> 0 candidates
- Extra-source US candidates tested with the full ladder: 48 (+0 hunt) -> verified working: 3
  - 美国之音: 0/1 working - all candidates failed the ladder (dead or geo-blocked from the cloud)
  - ABC News Live: 0/11 working - all candidates failed the ladder (dead or geo-blocked from the cloud)
  - AccuWeather NOW: 0/1 working - all candidates failed the ladder (dead or geo-blocked from the cloud)
  - Bloomberg TV: 1/2 working (best 1920x1080 h264)
  - CBS News: 0/2 working - all candidates failed the ladder (dead or geo-blocked from the cloud)
  - CBS Sports HQ: 0/1 working - all candidates failed the ladder (dead or geo-blocked from the cloud)
  - Cheddar News: 0/1 working - all candidates failed the ladder (dead or geo-blocked from the cloud)
  - Court TV: 0/2 working - all candidates failed the ladder (dead or geo-blocked from the cloud)
  - FOX Live Now: 0/1 working - all candidates failed the ladder (dead or geo-blocked from the cloud)
  - Fox Weather: 0/4 working - all candidates failed the ladder (dead or geo-blocked from the cloud)
  - Fubo Sports Network: 1/2 working (best 1920x1080 h264)
  - HSN: 0/1 working - all candidates failed the ladder (dead or geo-blocked from the cloud)
  - HSN2: 0/1 working - all candidates failed the ladder (dead or geo-blocked from the cloud)
  - NBC News NOW: 0/2 working - all candidates failed the ladder (dead or geo-blocked from the cloud)
  - Newsmax 2: 0/1 working - all candidates failed the ladder (dead or geo-blocked from the cloud)
  - Newsmax TV: 0/2 working - all candidates failed the ladder (dead or geo-blocked from the cloud)
  - PBS: 0/1 working - all candidates failed the ladder (dead or geo-blocked from the cloud)
  - PBS Kids: 0/1 working - all candidates failed the ladder (dead or geo-blocked from the cloud)
  - Pac-12 Insider: 0/1 working - all candidates failed the ladder (dead or geo-blocked from the cloud)
  - QVC: 0/1 working - all candidates failed the ladder (dead or geo-blocked from the cloud)
  - QVC2: 0/1 working - all candidates failed the ladder (dead or geo-blocked from the cloud)
  - QVC3: 0/1 working - all candidates failed the ladder (dead or geo-blocked from the cloud)
  - Real America's Voice: 1/3 working (best 1280x720 h264)
  - Scripps News: 0/1 working - all candidates failed the ladder (dead or geo-blocked from the cloud)
  - Stadium: 0/2 working - all candidates failed the ladder (dead or geo-blocked from the cloud)
  - The Weather Channel: 0/1 working - all candidates failed the ladder (dead or geo-blocked from the cloud)
  - beIN Sports Xtra: 0/1 working - all candidates failed the ladder (dead or geo-blocked from the cloud)

### Round 3 补充：美国未验频道 (US unverified - home test)
- Stanley approved (2026-10-20): curated US channels walled off from this cloud by their CDNs (master playlist loads, variant/segment layer refuses) are included in smart.m3u ONLY, tagged ·未验， for home testing. A channel graduates when Stanley confirms it plays at home (config user_verified_channels -> normal quality tag); it is dropped if it fails at home too. Hard-dead candidates (master playlist itself 404 / DNS / connection refused) stay excluded. Never in 1080p.m3u / 4k.m3u (resolution unknown).
- Shopping channels excluded per Stanley's preference (2026-10-20, "购物的不要 只要主流的" - mainstream channels only; config us_unverified_exclude): HSN, HSN2, QVC, QVC2, QVC3.
  - ABC News Live: 2 unverified URL(s) included （未验）
  - NBC News NOW: 2 unverified URL(s) included （未验）
  - CBS News: 1 unverified URL(s) included （未验）
  - CBS Sports HQ: 1 unverified URL(s) included （未验）
  - Fox Weather: 2 unverified URL(s) included （未验）
  - FOX Live Now: 1 unverified URL(s) included （未验）
  - Scripps News: 1 unverified URL(s) included （未验）
  - Court TV: 2 unverified URL(s) included （未验）
  - PBS: 1 unverified URL(s) included （未验）
  - PBS Kids: 1 unverified URL(s) included （未验）
  - Newsmax TV: 2 unverified URL(s) included （未验）
  - Newsmax 2: 1 unverified URL(s) included （未验）
  - AccuWeather NOW: 1 unverified URL(s) included （未验）
  - The Weather Channel: 1 unverified URL(s) included （未验）
  - beIN Sports Xtra: 1 unverified URL(s) included （未验）
  - Stadium: 1 unverified URL(s) included （未验）
  - Pac-12 Insider: 1 unverified URL(s) included （未验）
- Total unverified US entries added to smart.m3u: 22
- Pending deep test (new hosts, zero-disturbance): 1 stream(s) listed with ·待深测 tag across 1 host(s): 221.120.140.115:8000
  (Hosts accumulate in output/pending_domains.txt for batch approval; deep test runs once approved via config pending_approved_hosts.)
- US hard-dead candidates excluded this round: 3 URL(s); 11 additional wall-passing URL(s) left out by the 2-per-channel cap

### Documentary channels （纪录频道 - new group)
- Category rule: CCTV-9 and CCTV世界地理 moved out of 央视； all 纪实/纪录/地理 channels classify here. iptv-org documentary category fetched 239 entries -> 3 China-related candidates; aggregator doc hunt -> 7 candidates
  - CCTV-9: 4/5 working (best 1920x1080 h264 via direct)
  - CCTV-9纪录: 0/1 working - failed the full ladder (http://[2409:8087:8:21::18]:6610 End of file)
  - CCTV世界地理: 1/1 working (best 1920x1080 h264 via direct)
  - CGTN纪录: 1/2 working (best 1280x720 h264 via direct)
  - CGTN纪录片: 0/1 working - failed the full ladder (https://amg00405-rakutentv-cgtndocumentary-rakuten-0ql8j.ama)
  - China Travel: 0/1 working - failed the full ladder (timeout >8s)
  - Discovering China: 0/1 working - failed the full ladder (https://fastlive.cctvplus.com Connection timed out)
  - NewTV精品纪录: 0/1 working - failed the full ladder (http://39.135.138.58:18890 Connection timed out)
  - 上海纪实: 0/1 working - failed the full ladder (skipped_this_round (host_down))
  - 上海纪实人文: 0/2 working - failed the full ladder (http://39.135.138.58:18890 Connection timed out)
  - 之江纪录: 0/2 working - failed the full ladder (timeout >8s)
  - 纪实人文: 0/1 working - failed the full ladder (http://ottrrs.hl.chinamobile.com Connection timed out)
  - 金鹰纪实: 0/2 working - failed the full ladder (http://iptv.huuc.edu.cn Connection timed out; http://rrs01.hw.gmcc.net:8088 Connection timed out)

### Radio （电台 - new group, audio-only)
- Method: candidates refreshed from the Radio Browser API at run time (curated station list in config) + official direct URLs; a station URL counts as working only if ffprobe finds a healthy audio stream and an 8s audio decode passes scoring. Display label = verified bitrate (·128k style) or ·电台音频 when the bitrate is not measurable.
  - 中国之声: 2/3 URLs working (best aac 130kbps)
  - 经济之声: 2/2 URLs working (best aac 194kbps)
  - 音乐之声: 3/3 URLs working (best aac 192kbps)
  - 经典音乐广播: 1/1 URLs working (best aac ?kbps)
  - 环球资讯广播: 2/2 URLs working (best aac 258kbps)
  - 珠江经济台: 0/2 URLs working - DEAD this round (all candidates failed the audio ladder)
  - 广东音乐之声: 0/2 URLs working - DEAD this round (all candidates failed the audio ladder)
  - 北京音乐广播: 3/3 URLs working (best mp3 64kbps)
  - 上海动感101: 0/2 URLs working - DEAD this round (all candidates failed the audio ladder)
  - 香港电台第一台: 1/4 URLs working (best mp3 32kbps)
  - 香港电台第二台: 2/2 URLs working (best aac 67kbps)
  - 香港电台普通话台: 2/3 URLs working (best aac ?kbps)
  - 新城电台知讯台: 0/1 URLs working - DEAD this round (all candidates failed the audio ladder)
  - 新城电台财经台: 0/1 URLs working - DEAD this round (all candidates failed the audio ladder)
  - 商业电台: 0/2 URLs working - DEAD this round (all candidates failed the audio ladder)
  - 华语金曲500首: 1/1 URLs working (best aac ?kbps) (music-loop station)
  - 星岛中文电台（国语）: 0/1 URLs working - DEAD this round (all candidates failed the audio ladder)
  - 星岛中文电台（粤语）: 0/1 URLs working - DEAD this round (all candidates failed the audio ladder)
  - 美国中文电台（旧金山）: 0/1 URLs working - DEAD this round (all candidates failed the audio ladder)
  - 美国中文电台（西雅图）: 1/1 URLs working (best mp3 128kbps)
  - 洛杉矶中文广播电台: 0/1 URLs working - DEAD this round (all candidates failed the audio ladder)
  - 旧金山湾区中文电台KVTO: 1/1 URLs working (best mp3 64kbps)
  - 纽约中国广播网: 2/2 URLs working (best mp3 128kbps)
  - KQED公共电台: 1/3 URLs working (best aac 127kbps)
  - KALW电台: 1/1 URLs working (best aac 127kbps)
- Radio totals: 15/25 curated stations verified working, 25 working URLs

## Round 1.5 correction
- Round 1 falsely killed a class of streams: HLS segments disguised as .jpg/.php (rejected by ffprobe's default extension check) and CDNs that cut ffprobe's TLS connection. Retest used `-extension_picky 0` + a browser User-Agent, plus a segment-file fallback (curl-fetch playlist, download first segment, ffprobe locally).
- Streams rescued by the correction retest: 58 (of which 3 verified via segment_fallback)
- 翡翠台 4K finding: verified 3840x2160 hevc 50.0fps via direct - genuine 4K, included in 4k.m3u.

## Subtitle tiebreak （字幕优先）
- Rule (Stanley, 2026-10-20): "有字幕的优先做 primary, 如果画质一样的话" - within a channel, sources sort by (resolution tier, has_subtitles, total score): at equal picture quality the subtitled stream becomes the primary. Config: subtitle_tiebreak=on.
- Detection: has_subtitles per stream from the final master playlist (EXT-X-MEDIA TYPE=SUBTITLES / CLOSED-CAPTIONS, or CLOSED-CAPTIONS attribute != NONE on EXT-X-STREAM-INF; redirects followed) and from ffprobe subtitle streams; stored in the probe cache. Burned-in subtitles cannot be detected this way. Tri-state: yes / no / unknown (media-playlist URLs and failed manifest fetches stay unknown).
- Working streams classified: 19 with subtitles, 26 without, 276 unknown (of 321 working).
- Channels whose PRIMARY changed because of the subtitle tiebreak (same tier, new primary has subtitles, old did not): 1
  - 西游记: http://173.208.234.146/live/vlxyj.m3u8 -> http://live.ottiptv.cc/huya/20985836 (both FHD tier; new primary has subtitles)
- Channels whose primary changed due to the resolution-tier-first key (not the subtitle tiebreak): 4 (湖南卫视, 广东体育, 翡翠台, 无线星河)
- Channels whose top-3 membership changed under the new key: 3 (广东珠江, 广东体育, 翡翠台)

## Priority channels (working / tested streams)
- CCTV: 76/165 streams working
- Guangdong: 23/46 streams working
- Shandong: 4/17 streams working
- Hunan: 4/10 streams working
- Hong Kong & Macau / Taiwan: 31/106 streams working

## Slowest working streams (startup latency)
- 香港电台第二台 (https://rthkaudio2-lh.akamaihd.net/i/radio2_1@355865/index_56_a-p.m3u8) - 68.618s, 0x0
- KQED公共电台 (https://hls.kqed.org/hls/kqed_app/playlist.m3u8) - 40.422s, 0x0
- 香港电台第二台 (https://rthkradio2-live.akamaized.net/hls/live/2040078/radio2/master.m3u8) - 36.315s, 0x0
- 音乐之声 (https://satellitepull.cnr.cn/live/wxyyzs/playlist.m3u8#id-7d117266b1) - 35.116s, 0x0
- 环球资讯广播 (https://sk.cri.cn/905.m3u8) - 35.093s, 0x0
- 中国之声 (https://piccpndali.v.myalicdn.com/audio/cctv2_2.m3u8#id-528e8d721b) - 34.850s, 0x0
- 音乐之声 (https://ngcdn001.cnr.cn/live/yyzs/index.m3u8) - 34.619s, 0x0
- 经济之声 (https://satellitepull.cnr.cn/live/wxjjzs/playlist.m3u8#id-0c58e890ca) - 33.922s, 0x0
- 经济之声 (https://ngcdn002.cnr.cn/live/jjzs/index.m3u8) - 32.983s, 0x0
- 北京音乐广播 (https://ls-hw.qtfm.cn/live/332/64k.m3u8) - 32.297s, 0x0

## Hosts with most failures
- zby.130519.xyz: 60 failed
- [2409:8087:8:21::18]:6610: 35 failed
- iptv.huuc.edu.cn: 33 failed
- live.264788.xyz: 30 failed
- ls.qingting.fm: 20 failed
- php.jdshipin.com: 17 failed
- epg.pw: 15 failed
- jwcdnqx.hebyun.com.cn: 15 failed
- gslbmgsplive.miguvideo.com: 14 failed
- hls-gateway.vpstv.net: 13 failed

## Method
- ffprobe probe (-extension_picky 0 + browser User-Agent), 8s timeout, concurrency 10, 1 retry; TLS/IO/Invalid-data failures fall back to segment-file probing (verification_method column in diagnostics.csv).
- Engine v2: canary pre-flight, Stage-A triage for ordering only (never eliminates), host circuit-breaker + channel early-stop mark streams skipped/not_tested (previous verified state kept, never counted as failures; priority/must-have channels exempt), death verdict requires the full rescue ladder, IPv6-only failures are environment_unverifiable. Host profiles persist in hosts.json.
- Streams not tested this round (breaker/early-stop): 70
- Priority channels additionally decoded with ffmpeg for ~15s for stability.
- Extra sources (iptv-org + music hunt) are fetched every run, URL-deduped against the Guovin pool, name-mapped to logical channels (explicit alias table; local-channel translations only accepted when the exact Chinese channel already exists in the pool), and probed with the same full ladder; diagnostics carry a source_origin column (guovin / iptv-org / hunt:<name>).
- Round 3 sources follow the same discipline: US channels are a curated allowlist matched against iptv-org US + Free-TV (no wholesale import of local affiliates); documentary takes only China-related entries from iptv-org's documentary category plus a 纪实/纪录 aggregator hunt; radio candidates come from a curated station list refreshed via the Radio Browser API plus official URLs, are probed with the audio ladder (audio stream required, video not required; pointer .m3u/.pls playlists resolved first), and get an 8s audio-decode stability check. source_origin values: iptv-org-us / free-tv / radio-browser / official / iptv-org / hunt:<name>.
- Scoring weights: reliability 0.35, resolution 0.25, stability 0.2, startup 0.1, history 0.1 (neutral in round 1).
