# 1주차
## 계층 7 : 응용 계층(Application Layer)
```
~ 단위(PDU) : 데이터(Data)
~ 주요 프로토콜 : TELNET, FTP, SMTP, HTTP 등
~ 주요 장비 : 해당사항 없음
```

## 계층 6 : 표현 계층(Presentation Layer)
* 데이터 표현방식, 상이한 부호체계 간의 변화에 대해 규정한다.
* 인코딩/디코딩, 압축/해제, 암호화/복호화 등의 역할을 수행한다.
```
~ 단위(PDU) : 데이터(Data)
~ 주요 프로토콜 : 해당사항 없음
~ 주요 장비 : 해당사항 없음
```

## 계층 5 : 세션 계층(Session Layer)
* 응용 프로그램간의 논리적인 연결(세션) 생성 및 제어를 담당한다.
```
~ 단위(PDU) : 데이터(Data) 또는 메세지(Message)
~ 주요 프로토콜 : 해당사항 없음
~ 주요 장비 : 해당사항 없음
```

## 계층 4 : 전송 계층(Transport Layer)
* 종단간 신뢰성 있는 데이터 전송을 담당한다. (End-To-End Reliable Delivery)
* 종단(Host)의 구체적인 목적지(Process)까지 데이터가 도달할 수 있도록 한다. (Process-To-Process Communication)
* Process를 특정하기 위한 주소로 Port Number를 이용한다.
* 신뢰성 있는 데이터 전송을 위해 분할과 재조합, 연결제어, 흐름제어, 오류제어, 혼잡제어를 수행한다.
```
~ 단위(PDU) : 세그먼트(Segment)
~ 주요 프로토콜 : TCP, UDP
~ 주요 장비 : L4 Switch
```

## 계층 3 : 네트워크 계층(Network Layer)
* 종단간 전송을 위한 경로 설정을 담당한다. (End-To-End 혹은 Host-To-Host Delivery)
* 호스트로 도달하기 위한 최적의 경로를 라우팅 알고리즘을 통해 선택하고 제어한다.
* 종단간 전송을 위한 주소로 IP주소를 사용한다.
```
~ 단위(PDU) : 패킷(Packet)
~ 주요 프로토콜 - IP, ARP, ICMP, IGMP, RIP, RIP v2, OSPF, IGRP, EIGRP, BGP 등
~ 주요 장비 : 라우터(Router), L3 Switch
```

## 계층 2 : 데이터 링크 계층(Data Link Layer)
* 인접간 노드간의 신뢰성 있는 데이터(단위: 프레임) 전송을 제어(Nod-To-Nod Delivery)
* 네트워크 카드의 MAC(Media Access Control)주소를 통해 목적지를 찾아간다.
* 신뢰성 있는 전송을 위해 흐름제어(Flow Control), 오류제어(Error Control), 회선제어(Line Control)을 수행한다.
* 논리링크제어계층, 매체접근제어계층이라는 두 개의 부계층으로 나뉜다.
```
~ 단위(PDU) : 프레임(Frame)
~ 주요 프로토콜 : HDLC, X.25, Ethernet, TokenRing, DFFI, FrameRelay 등
~ 주요 장비 : 브리지(Bridge), L2 Switch 등
```

## 계층 1 : 물리 계층(Physical Layer)
* 물리적인 장치의 전기적, 전자적 연결에 대한 명세
* 디지털 데이터를 아날로그적인 전기적 신호로 변환하여 물리적인 전송이 가능케함
* 주소 개념이 없으며 물리적으로 연결된 노드간에 신호를 주고 받음
```
 ~ 단위(PDU) : 비트(Bit)
 ~ 주요 프로토콜 : x.21, RS-232C 등
 ~ 주요 장비 : 허브(HUB), 리피터(Repeater), 네트워크 카드(NIC, Netwrok Interface Card) 등
```

# 2주차

## 계층 7 : 응용 계층(Application Layer)

## 계층 6 : 표현 계층(Presentation Layer)

## 계층 5 : 세션 계층(Session Layer)

## 계층 4 : 전송 계층(Transport Layer)

## 계층 3 : 네트워크 계층(Network Layer)

## 계층 2 : 데이터 링크 계층(Data Link Layer)

## 계층 1 : 물리 계층(Physical Layer)



# 참고한 페이지
> 공대위키 OSI 7계층 : http://itwiki.kr/w/OSI_7%EA%B3%84%EC%B8%B5

> 전송 제어 프로토콜 TCP : https://ko.wikipedia.org/wiki/%EC%A0%84%EC%86%A1_%EC%A0%9C%EC%96%B4_%ED%94%84%EB%A1%9C%ED%86%A0%EC%BD%9C

> 사용자 데이터그램 프로토콜 UDP : https://ko.wikipedia.org/wiki/%EC%82%AC%EC%9A%A9%EC%9E%90_%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B7%B8%EB%9E%A8_%ED%94%84%EB%A1%9C%ED%86%A0%EC%BD%9C