v=0
o=mozilla...THIS_IS_SDPARTA-47.0 3359004114646107335 0 IN IP4 0.0.0.0
s=-
t=0 0
a=sendrecv
a=fingerprint:sha-256 66:1D:0F:A3:95:5A:83:D6:E8:41:48:74:44:3E:97:D5:E6:21:D5:B7:09:52:96:E4:EE:03:9B:CB:C9:90:1A:9D
a=ice-options:trickle
a=msid-semantic:WMS *
m=video 49387 UDP/TLS/RTP/SAVPF 120 126 97
c=IN IP4 10.0.67.12
a=candidate:0 1 UDP 2122252543 10.0.67.12 49387 typ host
a=candidate:0 2 UDP 2122252542 10.0.67.12 58632 typ host
a=sendrecv
a=end-of-candidates
a=fmtp:126 profile-level-id=42e01f;level-asymmetry-allowed=1;packetization-mode=1
a=fmtp:97 profile-level-id=42e01f;level-asymmetry-allowed=1
a=fmtp:120 max-fs=12288;max-fr=60
a=ice-pwd:c2dd7480da9620125892b8759f2ab4c0
a=ice-ufrag:107ef878
a=mid:sdparta_0
a=msid:{82c98551-105c-4e8d-ad97-9494f1401866} {eb47d966-46f3-4fcc-8614-bbd4c8df3b68}
a=rtcp:58632 IN IP4 10.0.67.12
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
a=ssrc:2023940599 cname:{4f724a59-cfcd-4bbd-b326-40044179d2b7}