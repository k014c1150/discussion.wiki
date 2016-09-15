v=0
o=mozilla...THIS_IS_SDPARTA-47.0 691365645621630524 0 IN IP4 0.0.0.0
s=-
t=0 0
a=sendrecv
a=fingerprint:sha-256 FD:F9:FE:8C:DE:52:49:1A:30:0C:EF:DA:73:F8:55:B1:51:90:05:43:F4:D5:B8:17:AD:34:A6:9E:CF:2B:5A:43
a=ice-options:trickle
a=msid-semantic:WMS *
m=video 40808 UDP/TLS/RTP/SAVPF 120 126 97
c=IN IP4 10.0.67.24
a=candidate:0 1 UDP 2122252543 10.0.67.24 40808 typ host
a=candidate:0 2 UDP 2122252542 10.0.67.24 51015 typ host
a=sendrecv
a=end-of-candidates
a=fmtp:126 profile-level-id=42e01f;level-asymmetry-allowed=1;packetization-mode=1
a=fmtp:97 profile-level-id=42e01f;level-asymmetry-allowed=1
a=fmtp:120 max-fs=12288;max-fr=60
a=ice-pwd:9f16d46435b5b58c4332d756fb939be1
a=ice-ufrag:cf459af5
a=mid:sdparta_0
a=msid:{127d80ab-5d09-4a44-8108-278deb5b1a08} {8e8b9ddc-5a8c-4444-90b1-469b748566a7}
a=rtcp:51015 IN IP4 10.0.67.24
a=rtcp-fb:120 nack
a=rtcp-fb:120 nack pli
a=rtcp-fb:120 ccm fir
a=rtcp-fb:126 nack
a=rtcp-fb:126 nack pli
a=rtcp-fb:126 ccm fir
a=rtcp-fb:97 nack
a=rtcp-fb:97 nack pli
a=rtcp-fb:97 ccm fir
a=rtcp-mux
a=rtpmap:120 VP8/90000
a=rtpmap:126 H264/90000
a=rtpmap:97 H264/90000
a=setup:actpass
a=ssrc:466355219 cname:{74b4d778-6817-4b19-b3eb-e271a986946e}
