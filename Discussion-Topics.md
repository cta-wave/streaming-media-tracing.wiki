Next focus area - Streaming Media Request Tracing


For each topic - is this a group discussion or a draft proposal written by one or more people for review?

* Broadcast - do we seek to generalize our approach to traditional broadcast in any form?
* Non-functional requirements - efficiency, cost, interoperability, security, privacy
* Graceful degradation - what does this look like?
* Scenarios

Group Discussions

Include in Draft Proposal
* In scope - Protocol/containers - DASH, HLS, CMAF, WebRTC, LL/ULL live streaming options (smooth streaming?)
* Transport - HTTP, QUIC (replacement for tcp - http supported)
* QUIC for non-http, push spec 
* Sampling - smart alignment of whole sessions
  * Arbitrary samples at the request flow level don't need protocol support
  * Coordinated traces across points in the request flow
  * Request or session-based alignment
  * All sessions get a sample number, each node decides what to do

