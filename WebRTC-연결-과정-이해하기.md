## WebRTC 연결 과정 이해하기

<img src="https://github.com/user-attachments/assets/a2e5ebd1-dbc0-4cac-a395-443908d0a6d3" width=50%>

[지난 글](https://github.com/boostcampwm-2024/iOS04-PhotoGether/wiki/%EC%8B%A4%EC%8B%9C%EA%B0%84-%ED%86%B5%EC%8B%A0-%ED%94%84%EB%A1%9C%ED%86%A0%EC%BD%9C%EB%A1%9C-WebRTC%EB%A5%BC-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B2%8C-%EB%90%9C-%EC%9D%B4%EC%9C%A0)
에서 살펴보았듯 우리 포토게더에서는 **참여자의 화면을 공유**하고, **동시 편집 기능**을 위해 `WebRTC` 이용하여 P2P 통신을 하고자 한다. 

이에 따라 피어 간 연결을 위해서는 가장 먼저 `Signaling 과정`이 필요하다.

### **Signaling 과정**

- `SDP` : 두 피어가 어떤 미디어 정보를 공유할 지
- `ICE Candidate` : 어떤 루트로 통신을 할 지

두 피어가 협상을 통해, 위 두 가지를 공유하며 통신할 수 있는 경로를 찾는 과정이다.

<br>

### SDP

`SDP`는 *Session Description Protocol*의 약자로, 
어떤 미디어 정보를 공유할 지를 비롯한 연결하고자 하는 세션의 정보를 담고 있다.
예를 들어, 통신하고자 하는 동영상의 품질, 코덱 등의 Media Constraints가 그 예시이다.

`SDP`의 경우 각 피어가 로컬에서 어떤 미디어 정보를 사용할지 결정하여 바로 생성할 수 있다.

<br>

### ICE Candidate

`ICE` 는 *Interactive Connectivity Establishment* 의 약자로, 상호 연결 수립을 위한 프로토콜이고, 이러한 ICE 프로토콜을 사용해 두 피어가 연결될 수 있는 경로의 후보를 ICE Candidate라고 한다.

`ICE Candidate`는 “두 피어가 연결될 수 있는 경로의 후보”이며, 이 때 경로로 사용되는 것이 **Public IP**이다.

하지만, 일반적인 NAT 환경에서는 각 피어들이 자신의 Public IP를 알아낼 수 없다.

<br>

### NAT(Network Address Translation)

<img src="https://github.com/user-attachments/assets/ba385887-bd30-4c9e-9826-1fbe5023e203" width=50%>


**NAT**란 각 Private IP들이 인터넷에 접속하여 네트워크 통신을 위해 Public IP로 **네트워크 주소를 변환**하는 것을 말한다.

**Private IP**는 **Public IP**와 달리 인터넷 상에서 고유하지 않기 때문에 직접 피어 간 연결이 불가능하다.

따라서 피어간 연결을 위해 반드시 자신의 Public IP를 알아야 한다. 

하지만 NAT 환경에서 각 피어는 직접 Public IP를 알 수 없으며, 이 때 사용하는것이 `STUN 서버`이다.

<br>

### STUN

> Session Traversal Utilities for NAT (STUN) is a protocol that serves as a tool for other protocols in dealing with NAT traversal.
> 

번역해보면 **STUN**은 *Session Traversal Utilities for NAT*의 약자로, NAT를 통과하여 ICE 프로토콜을 돕기 위한 프로토콜이다.

<img src="https://github.com/user-attachments/assets/804a0bd8-4f45-4dcb-8083-889d8b9e4e1b" width=50%>


이러한 STUN 프로토콜을 구현하는 대표적인 방법으로는 STUN 서버를 이용하는 방식이 있다.

**STUN 서버**를 통해서 피어는 자신의 **Public IP**와 **Port정보**를 알아낼 수 있고, 해당 정보들을 통해 다른 피어가 인터넷 상에서 나를 특정하여 **ICE Candidate**를 구성할 수 있게 된다.

<br>

### P2P 연결 :: Offer / Answer

이제 각 피어는 `SDP`와 `ICE Candidate`를 생성하였고, `WebRTC`를 이용하여 P2P 통신을 하기 위한 시그널링 과정을 위한 준비를 완료했다.

이제 각 피어는 **Offer**와 **Answer**를 통해 SDP와 ICE Candidate를 교환하여 통신할 수 있는 경로를 협상해야한다. **Offer**는 협상을 시도하는 피어가 보내는 요청이며 상대 피어에게 SDP와 ICE Candidate을 제안하는 것을 말하며, **Answer**는 Offer를 수신한 쪽에서 이에 대한 응답으로 SDP와 ICE Candidate를 보내주는 것을 말한다.

> [!NOTE]
> 1. SDP를 생성한뒤 이를 시그널링 서버를 통해 보내준다.
> 2. Candidates를 생성한 뒤 시그널링 서버를 통해 보내준다.

이러한 과정은 Offer를 보내는 피어와 Answer를 받으려는 피어가 함께 진행하며, Candidate들 중 두 피어가 통신할 수 있는 최적의 경로를 찾아서 Peer connection을 이룬다. 이를 통해 두 피어는 서버를 거치지 않고, 연결된 Peer Connection을 통해 P2P 연결이 이뤄져 실시간으로 더 빠르게 미디어를 전송할 수 있게 된다.

<br>

### TURN 서버

만약 피어 간의 P2P 연결이 실패하게 될 경우 TURN 서버를 통해 피어 간 연결을 할 수 있다.

TURN 서버는 **Peer-to-Peer 통신이 불가능한 경우**에도 연결을 보장하기 위한 중계 서버 역할을 하지만, iOS 개발자로만 이뤄진 우리 포토게더 팀은 서버 사이드 개발을 지향하지 않기 때문에 TURN 서버를 구현하지 않았다.

대신 **STUN 서버를 이용한 Public IP 획득과 ICE Candidate 교환**으로 가능한 경우에만 P2P 통신을 구성하여 실시간 미디어 스트리밍 및 필요한 데이터 통신을 진행할 계획이다.

## 참고 링크

https://datatracker.ietf.org/doc/html/rfc8866

[SDP Session Description Protocol 세션 묘사 프로토콜, 세션 기술 프로토콜](http://www.ktword.co.kr/test/view/view.php?no=2114)

[RFC 8656: Traversal Using Relays around NAT (TURN): Relay Extensions to Session Traversal Utilities for NAT (STUN)](https://datatracker.ietf.org/doc/html/rfc8656)](https://datatracker.ietf.org/doc/html/rfc8656)

[RFC 8445: Interactive Connectivity Establishment (ICE): A Protocol for Network Address Translator (NAT) Traversal](https://datatracker.ietf.org/doc/html/rfc8445#section-2.3)

[RFC 8489: Session Traversal Utilities for NAT (STUN)](https://datatracker.ietf.org/doc/html/rfc8489#section-2)

[Using Multicast DNS to protect privacy when exposing ICE candidates](https://datatracker.ietf.org/doc/html/draft-ietf-rtcweb-mdns-ice-candidates-04)

https://tech.kakaoenterprise.com/159

https://webrtc.ventures/2024/11/mastering-stun-turn-servers-a-guide-to-proper-integration-for-webrtc-applications/

https://andonekwon.tistory.com/59

https://velog.io/@gojaegaebal/210307-%EA%B0%9C%EB%B0%9C%EC%9D%BC%EC%A7%8090%EC%9D%BC%EC%B0%A8-%EC%A0%95%EA%B8%80-%EB%82%98%EB%A7%8C%EC%9D%98-%EB%AC%B4%EA%B8%B0-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-WebRTC%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%B8%EA%B0%802-ICE-SDP-Signalling