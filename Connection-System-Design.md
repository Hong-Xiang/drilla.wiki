In DualDrill Engine, we are facing 

The problem is how to pass information between different client/connections and server.

Currently what we found challenging message passing scenearios includes:

* For desktop/mobile Browser Clients, we have low level method to connect them to server: using SignalR and Blazor Server Interactive connection, but they are not sharing same scope in DI system, passing object between them may be challenging.
* We are planning to support XR scenearios, in Unity based XR platform, SignalR and Blazor Server is not supported, thus we need other push mechanism
* Since our we are planning to use WebRTC as our main connection protocol, what we need to care is actually only the signal server.
* In server side, we may change WebRTC implementation (SIPSorcery, WebView2, libdatachannel, etc)

It seems that signal server can be decoupled with other program logic as long as we can pass proper connection identity information to it. All signal server's need is to establish three channels (offer, anwser, icecandidate), those channels only need low bandwith and can tolerate high latency.

It would be better if we can decouple connection related systems to render related systems, we are planning to achieve this by using a combination of HeadlessSurface's Capture method, MediaStream abstraction and IPeerConnection abstraction to achieve this.

If we only use SignalR for signal server and adding clientId related field to messages, we may don't need passing client id to SignalR Context then 
* in the server side, we'd better use a global message broker to avoid coupling RTCConnection implementation with signal server
* in the client side, we need either: 
  * 1. all PeerConnections need to be managed along with SignalR HubConnection 
  * 2. build a global message system
