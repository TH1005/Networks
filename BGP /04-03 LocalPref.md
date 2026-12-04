
> # 4-3 아웃바운드 경로 제어 (LocalPref)

## 개요
BGP에서 아웃바운드 경로 제어는 내부 네트워크에서 외부로 나가는 트래픽이 어떤 회선을 사용할지 선택하는 것이다. 앞선 인바운드 제어가 인접 AS에 네트워크를 광고할 때 속성값을 부여하여 외부에서 들어오는 경로를 유도하는 방식이었다면, 아웃바운드 제어는 외부 AS로부터 경로를 받을 때 LocalPref와 Weight 값을 부여하여 외부로 나가는 경로의 우선순위를 정한다.

동일한 목적지를 여러 AS가 광고하는 경우 라우터는 같은 프리픽스에 대해 다중 경로를 학습하게 되며, 속성값을 통해 이 중 **best path**를 관리자가 의도한 회선으로 선택하도록 제어한다.

<br>

## Local Preference란

**Local Preference**는 AS 내부에서 외부로 나가는 경로의 우선순위를 정하는 BGP 속성이다. 같은 프리픽스에 대해서 여러개의 경로가 있을 때, 속성값이 더 높은 경로를 **best path**로 선택한다. 기본값은 100을 가진다. **Local Preference**는 설정한 값을 iBGP를 통해 AS 내부에 전파하여, 같은 AS의 모든 라우터가 **best path** 선택 시 동일한 기준으로 사용하게 한다.

### 특징

- **값이 높을수록 우선**한다.
- 경로 우선은 같은 AS 내에서만 유효하다(eBGP로는 전파되지 않고, iBGP에는 전달된다).
- **best path** 선정 순서에서 `Weight` 다음으로 우선을 가지며, `AS-Path`, `Origin`보다 **먼저** 비교된다.

### 같은 아웃바운드 제어인 Local-Pref와 Weight의 차이

| 구분 | Local-Pref | Weight |
|---|---|---|
| 방식 | 경로에 선호도 값을 부여 (높을수록 우선) | 경로에 가중치를 부여 (높을수록 우선) |
| 우선순위 | Weight 다음 | **가장 먼저 비교** (BGP 경로 선택 1순위) |
| 기본값 | 100 | 0 (직접 광고한 경로는 32768) |
| 전파 범위 | AS 내부(iBGP)에 전달, eBGP에는 전달 안 됨 | **해당 라우터 내부에서만 유효**, 어디에도 전달 안 됨 |
| 속성 성격 | BGP 표준 속성 | Cisco 고유 속성 |
| 비교 범위 | AS 내 모든 라우터가 같은 값으로 비교 | 설정한 라우터 한 대만 비교 |
| 용도 | AS 전체의 아웃바운드 경로 통일 | 설정한 라우터 단독의 아웃바운드 제어 |


<br>


## 동작 방식

1. 라우터에서 피어링을 맺은 이웃 AS에게 광고를 수신(**in**)할 때 **route-map** 정책을 생성하여 **Local-Pref**를 설정.
2. 라우터는 특정 프리픽스에 대한 광고를 여러 이웃에게 수신했을 때, 설정된 **Local-Pref** 값을 비교하여 더 높은 경로를 **best path**로 선택.
3. 라우터에서 광고를 받은 프리픽스로 트래픽을 보낼 때 **best path**로 선정된 경로로 트래픽을 전송.


<br>

## 1. 테스트 구성도
<img width="688" height="404" alt="image" src="https://github.com/user-attachments/assets/37aa29b1-cc2f-4ec1-a493-507a33a82a8e" />

<img width="1100" height="687" alt="image" src="https://github.com/user-attachments/assets/680d6b3e-737a-43e0-aca3-d7ea212ce66e" />



- `Edge Router` : `R1`과 `R2`가 `ISP`와 통신하기 위해서 거쳐야 하는 엣지 라우터이다. `10.1.0.0/30`과 ``10.2.0.0/30``을 광고한다.
- `R1`, 'R2' : `ISP`와 통신하기 위한 라우터이며, AS65001로 엣지 라우터와 iBGP 피어링을 맺고 있다.
- `ISP` : 엣지 라우터 넘어 `R1`과 `R2`와 통신할 회선이며 `8.8.8.8`로 가는 경로가 3개 `1.1.1.1`로 가는 경로가 2개이다. **LocalPref**를 테스트하기 위한 다중 경로 구성이다.
- 사용 장비 : CISCO vNXOS(R1, R2), Arista vEOS(ISP, R1, R2)


<br>

## 2. 테스트 시나리오

> 1. **LocalPref**를 설정하여 `8.8.8.8`과 `1.1.1.1`이 `ISP1`을 **best path**로 선정하도록 설정.
> 2. `8.8.8.8`은 `ISP1`, `1.1.1.1`은 `ISP2`가 best path가 될 수 있도록 ip prefix를 route-map에 적용. 엣지 라우터에서 설정된 **best path**가 iBGP 피어인 `R1`과 `R2`에게도 적용이 되었는지 확인.


<br>

## 3. 테스트

## 3.1 테스트 1 (**LocalPref**를 설정하여 `8.8.8.8`과 `1.1.1.1`이 `ISP1`을 **best path**로 선정하도록 설정.)
### Edge_Router Config (AS65001)
```java
route-map MAP_LocalPref permit 10
  set local-preference 200
!

interface Ethernet1/1
  no switchport
  ip address 10.1.0.1/30
  no shutdown

interface Ethernet1/2
  no switchport
  ip address 10.2.0.1/30
  no shutdown

interface Ethernet1/3
  no switchport
  ip address 20.1.0.1/30
  no shutdown

interface Ethernet1/4
  no switchport
  ip address 20.2.0.1/30
  no shutdown

interface Ethernet1/5
  no switchport
  ip address 20.3.0.1/30
  no shutdown

router bgp 65001
  router-id 10.255.0.1
  address-family ipv4 unicast
    network 10.1.0.0/30
    network 10.2.0.0/30
  neighbor 20.1.0.2
    remote-as 65002
    address-family ipv4 unicast
      route-map MAP_LocalPref in
  neighbor 20.2.0.2
    remote-as 65003
    address-family ipv4 unicast
  neighbor 20.3.0.2
    remote-as 65004
    address-family ipv4 unicast
```

---

### ISP1 Config (AS65002)
```java
interface Ethernet1
   no switchport
   ip address 20.1.0.2/30
!
interface Loopback0
   ip address 10.255.0.2/32
!
interface Loopback1
   ip address 8.8.8.8/32
!
interface Loopback2
   ip address 1.1.1.1/32

ip routing
!
router bgp 65002
   router-id 10.255.0.2
   neighbor 20.1.0.1 remote-as 65001
   network 1.1.1.1/32
   network 8.8.8.8/32
```

---

### ISP2 Config (AS65003)
```java
interface Ethernet1
   no switchport
   ip address 20.2.0.2/30
!
interface Loopback0
   ip address 10.255.0.3/32
!
interface Loopback1
   ip address 8.8.8.8/32
!
interface Loopback2
   ip address 1.1.1.1/32
!
router bgp 65003
   router-id 10.255.0.3
   neighbor 20.2.0.1 remote-as 65001
   network 1.1.1.1/32
   network 8.8.8.8/32
!
```

---

### ISP3 Config (AS65004)
```java
interface Ethernet1
   no switchport
   ip address 20.3.0.2/30
!
interface Loopback0
   ip address 10.255.0.4/32
!
interface Loopback1
   ip address 8.8.8.8/32
!
interface Loopback2
   ip address 9.9.9.9/32
!
router bgp 65004
   router-id 10.255.0.4
   neighbor 20.3.0.1 remote-as 65001
   network 8.8.8.8/32
   network 9.9.9.9/32
!
```

### 설정 요약 
`AS65001`인 `Edge_Router`는 각 `ISP`와 eBGP 피어링을 맺고 있다. 각 **ISP1, ISP2**는 `8.8.8.8`과 `1.1.1.1`을 `ISP3`은 `8.8.8.8`과 `9.9.9.9`를 `Edge_Router`에게 광고하고 있고, 여기서 `Edge_Router`에 router-map으로 LocalPref를 설정하여 `8.8.8.8`과 `1.1.1.1`로 통신할 때 `ISP1`회선을 사용할 수 있도록 설정하였다.

<br>

## best path 확인
```java
Edge-Router# show ip bgp 8.8.8.8
BGP routing table information for VRF default, address family IPv4 Unicast
BGP routing table entry for 8.8.8.8/32, version 163
Paths: (3 available, best #3)
Flags: (0x8008001a) (high32 00000000) on xmit-list, is in urib, is best urib rou
te, is in HW

  Path type: external, path is valid, not best reason: Local Preference, no labe
led nexthop
  AS-Path: 65004 , path sourced external to AS
    20.3.0.2 (metric 0) from 20.3.0.2 (10.255.0.4)
      Origin IGP, MED not set, localpref 100, weight 0

  Path type: external, path is valid, not best reason: newer EBGP path, no label
ed nexthop
  AS-Path: 65003 , path sourced external to AS
    20.2.0.2 (metric 0) from 20.2.0.2 (10.255.0.3)
      Origin IGP, MED not set, localpref 100, weight 0

  Advertised path-id 1
  Path type: external, path is valid, is best path, no labeled nexthop, in rib
  AS-Path: 65002 , path sourced external to AS
    20.1.0.2 (metric 0) from 20.1.0.2 (10.255.0.2)
      Origin IGP, MED not set, localpref 200, weight 0

  Path-id 1 advertised to peers:
    20.2.0.2           20.3.0.2    

------------------------------------------------------------------------------------------------------------------------------

Edge-Router# show ip bgp 1.1.1.1
BGP routing table information for VRF default, address family IPv4 Unicast
BGP routing table entry for 1.1.1.1/32, version 162
Paths: (2 available, best #2)
Flags: (0x8008001a) (high32 00000000) on xmit-list, is in urib, is best urib rou
te, is in HW

  Path type: external, path is valid, not best reason: Local Preference, no labe
led nexthop
  AS-Path: 65003 , path sourced external to AS
    20.2.0.2 (metric 0) from 20.2.0.2 (10.255.0.3)
      Origin IGP, MED not set, localpref 100, weight 0

  Advertised path-id 1
  Path type: external, path is valid, is best path, no labeled nexthop, in rib
  AS-Path: 65002 , path sourced external to AS
    20.1.0.2 (metric 0) from 20.1.0.2 (10.255.0.2)
      Origin IGP, MED not set, localpref 200, weight 0

  Path-id 1 advertised to peers:
    20.2.0.2           20.3.0.2  
```

`Edge_Router`에서 `1.1.1.1`와 `8.8.8.8`의 `best path`는 `20.1.0.2(ISP1)`로 선정되었다. 두 경로는 `weight(0)`, `AS-PATH(65003과 65002)`, `Origin(IGP)`이 모두 동일하나  localpref 값이 200과 100으로 설정되어있기 때문에 이 두 값을 비교하여 localpref가 더 높은 `20.1.0.2(ISP1)`이 **best path**로 선정되었다.

<br>

## 3.2 테스트 2 (`8.8.8.8`은 `ISP1`, `1.1.1.1`은 `ISP2`가 best path가 될 수 있도록 ip prefix를 route-map에 적용. 엣지 라우터에서 설정된 **best path**가 iBGP 피어인 `R1`과 `R2`에게도 적용이 되었는지 확인.)

### Edge_Router Config (AS65001)
```java
ip prefix-list Pre_1.1.1.1 seq 5 permit 1.1.1.1/32 
ip prefix-list Pre_8.8.8.8 seq 5 permit 8.8.8.8/32
!
route-map MAP_Pref_1.1.1.1 permit 10
  match ip address prefix-list Pre_1.1.1.1 
  set local-preference 200
route-map MAP_Pref_1.1.1.1 permit 20
route-map MAP_Pref_8.8.8.8 permit 10
  match ip address prefix-list Pre_8.8.8.8 
  set local-preference 200
route-map MAP_Pref_8.8.8.8 permit 20
!
interface Ethernet1/1
  no switchport
  ip address 10.1.0.1/30
  no shutdown

interface Ethernet1/2
  no switchport
  ip address 10.2.0.1/30
  no shutdown

interface Ethernet1/3
  no switchport
  ip address 20.1.0.1/30
  no shutdown

interface Ethernet1/4
  no switchport
  ip address 20.2.0.1/30
  no shutdown

interface Ethernet1/5
  no switchport
  ip address 20.3.0.1/30
  no shutdown

router bgp 65001
  router-id 10.255.0.1
  address-family ipv4 unicast
    network 10.1.0.0/30
    network 10.2.0.0/30
  neighbor 10.1.0.2
    remote-as 65001
    address-family ipv4 unicast
  neighbor 10.2.0.2
    remote-as 65001
    address-family ipv4 unicast
  neighbor 20.1.0.2
    remote-as 65002
    address-family ipv4 unicast
      route-map MAP_Pref_8.8.8.8 in
  neighbor 20.2.0.2
    remote-as 65003
    address-family ipv4 unicast
      route-map MAP_Pref_1.1.1.1 in
  neighbor 20.3.0.2
    remote-as 65004
    address-family ipv4 unicast
```

---

### R1 Config (AS65001)
```java
interface Loopback0
 ip address 100.100.100.100 255.255.255.255
!
interface GigabitEthernet0/0
 ip address 10.1.0.2 255.255.255.252
 duplex auto
 speed auto
 media-type rj45
!
router bgp 65001
 bgp router-id 100.100.100.100
 bgp log-neighbor-changes
 neighbor 10.1.0.1 remote-as 65001
```

---

### R2 Config (AS65001)
```java
interface Loopback0
 ip address 200.200.200.200 255.255.255.255
!
interface GigabitEthernet0/0
 ip address 10.2.0.2 255.255.255.252
 duplex auto
 speed auto
 media-type rj45
!
router bgp 65001
 bgp router-id 200.200.200.200
 bgp log-neighbor-changes
 neighbor 10.2.0.1 remote-as 65001
```

---

**ISP 설정은 테스트 3.1과 동일함**


### 설정 요약
`Edge_Router`에서 `8.8.8.8`과 `1.1.1.1`을 매칭하는 prefix-list와, 매칭 시 localpref를 200으로 설정하는 route-map(나머지 경로는 permit)을 생성하였다. `8.8.8.8`은 `ISP1`이, `1.1.1.1`은 `ISP2`가 **best path**가 되도록 각 `ISP` neighbor의 inbound에 해당 prefix만 매칭하는 route-map을 적용하였다. 설정된 localpref가 내부 라우터(R1, R2)로 전달되도록 iBGP 피어링을 구성하였다.

<br>

## best path 확인
```java
Edge-Router# show ip bgp 8.8.8.8
BGP routing table information for VRF default, address family IPv4 Unicast
BGP routing table entry for 8.8.8.8/32, version 173
Paths: (3 available, best #2)
Flags: (0x08001a) (high32 00000000) on xmit-list, is in urib, is best urib route
, is in HW

  Path type: external, path is valid, not best reason: Local Preference, no labe
led nexthop
  AS-Path: 65004 , path sourced external to AS
    20.3.0.2 (metric 0) from 20.3.0.2 (10.255.0.4)
      Origin IGP, MED not set, localpref 100, weight 0

  Advertised path-id 1
  Path type: external, path is valid, is best path, no labeled nexthop, in rib
  AS-Path: 65002 , path sourced external to AS
    20.1.0.2 (metric 0) from 20.1.0.2 (10.255.0.2)
      Origin IGP, MED not set, localpref 200, weight 0

  Path type: external, path is valid, not best reason: Local Preference, no labe
led nexthop
  AS-Path: 65003 , path sourced external to AS
    20.2.0.2 (metric 0) from 20.2.0.2 (10.255.0.3)
      Origin IGP, MED not set, localpref 100, weight 0

  Path-id 1 advertised to peers:
    10.1.0.2           10.2.0.2           20.2.0.2           20.3.0.2      

------------------------------------------------------------------------------------------------------------------------------

Edge-Router# show ip bgp 1.1.1.1
BGP routing table information for VRF default, address family IPv4 Unicast
BGP routing table entry for 1.1.1.1/32, version 174
Paths: (2 available, best #1)
Flags: (0x08001a) (high32 00000000) on xmit-list, is in urib, is best urib route
, is in HW

  Advertised path-id 1
  Path type: external, path is valid, is best path, no labeled nexthop, in rib
  AS-Path: 65003 , path sourced external to AS
    20.2.0.2 (metric 0) from 20.2.0.2 (10.255.0.3)
      Origin IGP, MED not set, localpref 200, weight 0

  Path type: external, path is valid, not best reason: Local Preference, no labe
led nexthop
  AS-Path: 65002 , path sourced external to AS
    20.1.0.2 (metric 0) from 20.1.0.2 (10.255.0.2)
      Origin IGP, MED not set, localpref 100, weight 0

  Path-id 1 advertised to peers:
    10.1.0.2           10.2.0.2           20.1.0.2           20.3.0.2    
```

`Edge_Router`에서 확인 결과 `8.8.8.8`과 `1.1.1.1`에 대한 **best path**가 `8.8.8.8`은 `20.1.0.2(ISP1)`이 `1.1.1.1`은 `20.2.0.2(ISP2)`가 각각 localpref 200으로 **best path**로 선정된 것을 확인할 수 있다. 



<br>

## 패킷 캡쳐

<img width="914" height="682" alt="image" src="https://github.com/user-attachments/assets/5ebefd5c-ae51-4de9-9b37-91f70cb93910" />
<img width="899" height="683" alt="image" src="https://github.com/user-attachments/assets/2839da97-a639-4e1b-b1df-8768a87bd7cc" />


`ISP`가 `R1`과 `R2`에게 받은 업데이트 메세지를 보면 `Path attribute`에 MED위에 모든 속성은 동일한 값을 가지고 있으며, `Path Attribute - MULTI_EXIT_DISC` 값만 정책을 적용한대로 속성값이 적용되어 업데이트 메세지를 보낸것을 확인할 수 있다. 이 패킷을 수신한 `ISP`는 **MED** 값에 따라 라우팅 테이블을 구성한다.

<br>

## 라우팅 테이블 확인

```java
ISP#show ip route bgp

VRF: default
Codes: C - connected, S - static, K - kernel, 
       O - OSPF, IA - OSPF inter area, E1 - OSPF external type 1,
       E2 - OSPF external type 2, N1 - OSPF NSSA external type 1,
       N2 - OSPF NSSA external type2, B - Other BGP Routes,
       B I - iBGP, B E - eBGP, R - RIP, I L1 - IS-IS level 1,
       I L2 - IS-IS level 2, O3 - OSPFv3, A B - BGP Aggregate,
       A O - OSPF Summary, NG - Nexthop Group Static Route,
       V - VXLAN Control Service, M - Martian,
       DH - DHCP client installed default route,
       DP - Dynamic Policy Route, L - VRF Leaked,
       G  - gRIBI, RC - Route Cache Route

 B E      20.20.20.1/32 [200/100] via 10.0.10.1, Ethernet1
 B E      30.30.30.1/32 [200/100] via 10.0.20.1, Ethernet2
```

`ISP`의 라우팅 테이블을 보면  `[200/100]` 부분에서 200은 vEOS의 기본 AD 값이 설정되어있고, `R1(10.0.10.1)`, `R2(10.0.20.1)`에게 받은 `Metric` 값인 100이 목적지에 적용이 되어있는 것을 확인할 수 있다.





