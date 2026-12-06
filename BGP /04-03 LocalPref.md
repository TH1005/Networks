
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

1. 라우터에서 피어링을 맺은 이웃 AS에게 광고를 수신(**in**)할 때 **route-map** 정책을 생성하여 **localpref**를 설정.
2. 라우터는 특정 프리픽스에 대한 광고를 여러 이웃에게 수신했을 때, 설정된 **localpref** 값을 비교하여 더 높은 경로를 **best path**로 선택.
3. 라우터에서 광고를 받은 프리픽스로 트래픽을 보낼 때 **best path**로 선정된 경로로 트래픽을 전송.


<br>

## 1. 테스트 구성도
<img width="688" height="404" alt="image" src="https://github.com/user-attachments/assets/37aa29b1-cc2f-4ec1-a493-507a33a82a8e" />


- `Edge Router` : `R1`과 `R2`가 `ISP`와 통신하기 위해서 거쳐야 하는 엣지 라우터이다. `10.1.0.0/30`과 ``10.2.0.0/30``을 광고한다.
- `R1`, 'R2' : `ISP`와 통신하기 위한 라우터이며, AS65001로 엣지 라우터와 iBGP 피어링을 맺고 있다.
- `ISP` : 엣지 라우터 넘어 `R1`과 `R2`와 통신할 회선이며 `8.8.8.8`로 가는 경로가 3개 `1.1.1.1`로 가는 경로가 2개이다. **LocalPref**를 테스트하기 위한 다중 경로 구성이다.
- 사용 장비 : CISCO vNXOS(Edge_Router), CISCO vIOS(R1, R2), Arista vEOS(ISP)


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

<img width="1100" height="687" alt="image" src="https://github.com/user-attachments/assets/680d6b3e-737a-43e0-aca3-d7ea212ce66e" />

`ISP1`, `ISP2`는 모두 `8.8.8.8`과 `1.1.1.1`을 광고한다. 여기서 route-map 설정을 통해 `Edge_Router`에서 `8.8.8.8`은 `ISP1`로 `1.1.1.1`은 `ISP2`를 next-hop으로 하는 경로가 best path로 선정되도록 localpref를 설정할 것이다.

<br>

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
`Edge_Router`에서 `8.8.8.8`과 `1.1.1.1`을 매칭하는 prefix-list와, 매칭 시 localpref를 200으로 설정하는 route-map(나머지 경로는 permit)을 생성하였다. `8.8.8.8`은 `ISP1`이, `1.1.1.1`은 `ISP2`가 **best path**가 되도록 각 `ISP` 이웃의 광고에 해당 prefix만 매칭하는 route-map을 적용하였다. 설정된 localpref가 내부 라우터(R1, R2)로 전달되도록 iBGP 피어링을 구성하였다.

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

### R1과 R2의 Next-Hop 확인

```java
R1>show ip bgp 8.8.8.8
BGP routing table entry for 8.8.8.8/32, version 35
Paths: (1 available, no best path)
  Not advertised to any peer
  Refresh Epoch 1
  65002
    20.1.0.2 (inaccessible) from 10.1.0.1 (10.255.0.1)
      Origin IGP, localpref 200, valid, internal
      rx pathid: 0, tx pathid: 0
R1>show ip bgp 1.1.1.1
BGP routing table entry for 1.1.1.1/32, version 34
Paths: (1 available, no best path)
  Not advertised to any peer
  Refresh Epoch 1
  65003
    20.2.0.2 (inaccessible) from 10.1.0.1 (10.255.0.1)
      Origin IGP, localpref 200, valid, internal
      rx pathid: 0, tx pathid: 0
------------------------------------------------------------------------------------------------------------------------------
R2#show ip bgp 8.8.8.8
BGP routing table entry for 8.8.8.8/32, version 35
Paths: (1 available, no best path)
  Not advertised to any peer
  Refresh Epoch 1
  65002
    20.1.0.2 (inaccessible) from 10.2.0.1 (10.255.0.1)
      Origin IGP, localpref 200, valid, internal
      rx pathid: 0, tx pathid: 0
R2#show ip bgp 1.1.1.1
BGP routing table entry for 1.1.1.1/32, version 34
Paths: (1 available, no best path)
  Not advertised to any peer
  Refresh Epoch 1
  65003
    20.2.0.2 (inaccessible) from 10.2.0.1 (10.255.0.1)
      Origin IGP, localpref 200, valid, internal
      rx pathid: 0, tx pathid: 0
```

`R1`과 `R2`에서 `show ip bgp`로 확인한 결과, `Edge_Router`와 동일하게 `8.8.8.8`은 `20.1.0.2(ISP1)`을, `1.1.1.1`은 20.2.0.2(ISP2)를 next-hop으로 하는 경로가 localpref 200으로 best path에 선정되었다. 이를 통해 `Edge_Router`에서 설정한 localpref가 iBGP를 통해 내부 라우터로 전달되며, 내부 라우터는 이 값을 기준으로 경로를 선택함을 확인할 수 있다.

<br>

## ISP2에 8.8.8.8에 대한 MED 값을 적용해보기

localpref는 MED보다 우선 순위를 가지는 속성값이다. ISP2에서 8.8.8.8에 대한 MED값을 설정한 후 localpref를 설정하여 localpref가 med가 무시되고 localpref가 적용되는 것을 확인해볼것이다.

<br>

### Edge_Router Config (변경 부분만)
```java
router bgp 65001
  router-id 10.255.0.1
  bestpath med missing-as-worst
  bestpath always-compare-med

  neighbor 20.1.0.2
    remote-as 65002
    address-family ipv4 unicast
```

---

###  ISP2 Config (변경 부분만)
```java
ip prefix-list Pre_8.8.8.8 seq 10 permit 8.8.8.8/32
!
route-map MAP_MED_8.8.8.8 permit 10
   match ip address prefix-list Pre_8.8.8.8
   set metric 100
!
router bgp 65003
   neighbor 20.2.0.1 route-map MAP_MED_8.8.8.8 out
```

`Edge_Router` 기존 구성에서 MED 값으로 **best path**가 선정되는지 확인하기 위해 localpref를 설정한 route-map을 우선 삭제하였다.
MED는 기본적으로 같은 AS에서 받은 경로끼리만 비교하지만, 현재는 `ISP`마다 AS 번호가 달라 그대로는 비교되지 않는다. 따라서 AS가 달라도 MED를 비교하도록 `bestpath always-compare-med`를 설정하였다.
또한 MED가 없는(not set) 경로는 0으로 취급되어, MED 100을 설정한 경로보다 오히려 우선하게 된다(MED는 낮은 값이 우선). 이를 방지하기 위해 MED가 없는 경로를 가장 나쁜 값으로 취급하는 `bestpath med missing-as-worst`를 설정하였다.

`ISP2`는 `Edge_Router`에게 `8.8.8.8`을 광고할 때 MED 100을 설정하여 광고하도록 정책을 설정하였다.

<br>

### 적용 후 확인 결과
```java
Edge-Router# show ip bgp 8.8.8.8
BGP routing table information for VRF default, address family IPv4 Unicast
BGP routing table entry for 8.8.8.8/32, version 219
Paths: (3 available, best #3)
Flags: (0x8008001a) (high32 00000000) on xmit-list, is in urib, is best urib rou
te, is in HW

  Path type: external, path is valid, not best reason: MED, no labeled nexthop
  AS-Path: 65002 , path sourced external to AS
    20.1.0.2 (metric 0) from 20.1.0.2 (10.255.0.2)
      Origin IGP, MED 4294967295, localpref 100, weight 0

  Path type: external, path is valid, not best reason: newer EBGP path, no label
ed nexthop
  AS-Path: 65004 , path sourced external to AS
    20.3.0.2 (metric 0) from 20.3.0.2 (10.255.0.4)
      Origin IGP, MED 4294967295, localpref 100, weight 0

  Advertised path-id 1
  Path type: external, path is valid, is best path, no labeled nexthop, in rib
  AS-Path: 65003 , path sourced external to AS
    20.2.0.2 (metric 0) from 20.2.0.2 (10.255.0.3)
      Origin IGP, MED 100, localpref 100, weight 0

  Path-id 1 advertised to peers:
    10.1.0.2           10.2.0.2           20.1.0.2           20.3.0.2
-----------------------------------------------------------------------------------------------------------------------------
R1#show ip bgp 8.8.8.8
BGP routing table entry for 8.8.8.8/32, version 0
Paths: (1 available, no best path)
  Not advertised to any peer
  Refresh Epoch 1
  65003
    20.2.0.2 (inaccessible) from 10.1.0.1 (10.255.0.1)
      Origin IGP, metric 100, localpref 100, valid, internal
      rx pathid: 0, tx pathid: 0

----------------------------------------------------------------------------------------------------------------------------
R2#show ip bgp 8.8.8.8
BGP routing table entry for 8.8.8.8/32, version 0
Paths: (1 available, no best path)
  Not advertised to any peer
  Refresh Epoch 1
  65003
    20.2.0.2 (inaccessible) from 10.2.0.1 (10.255.0.1)
      Origin IGP, metric 100, localpref 100, valid, internal
      rx pathid: 0, tx pathid: 0
```

`Edge_Router`에서 `8.8.8.8`에 대한 경로를 확인한 결과, `20.2.0.2(ISP2)`가 MED 100으로 **best path**로 선정된 것을 확인할 수 있다.
또한 iBGP 이웃들에게도 MED 값이 전달되어 `20.2.0.2(ISP2)` 후보로 두고는 있지만 Next-Hop 20.2.0.2에는 도달할 수 없어서 현재 비활성화 상태가 되었다. 이때 `Edge_Router`에서 iBGP neighbor에 `next-hop-self`를 추가하면된다. 그럼 `Edge_Router`가 `ISP`에게 광고를 받아서 iBGP에 전달할 때, Next-Hop을 자신의 ip로 바꿔서 전달하게 된다.

<br>

### 적용 후
```java
R1#show ip bgp 8.8.8.8
BGP routing table entry for 8.8.8.8/32, version 43
Paths: (1 available, best #1, table default)
  Not advertised to any peer
  Refresh Epoch 1
  65003
    10.1.0.1 from 10.1.0.1 (10.255.0.1)
      Origin IGP, metric 100, localpref 100, valid, internal, best
      rx pathid: 0, tx pathid: 0x0
----------------------------------------------------------------------------------------------------------------------------
R2#show ip bgp 8.8.8.8
BGP routing table entry for 8.8.8.8/32, version 43
Paths: (1 available, best #1, table default)
  Not advertised to any peer
  Refresh Epoch 1
  65003
    10.2.0.1 from 10.2.0.1 (10.255.0.1)
      Origin IGP, metric 100, localpref 100, valid, internal, best
      rx pathid: 0, tx pathid: 0x0
```
`Edge_Router`에서 iBGP neighbor에 `next-hop-self` 적용 후 `R1`과 `R2`에서 `8.8.8.8`의 Next-Hop이 Edge_Router의 인터페이스 ip로 변경이 된것을 확인할 수 있으며, **no best path**에서 **best**로 경로가 활성화 된것을 확인할 수 있다.


<br>

### localpref 정책 추가 후 결과
```java
Edge-Router# show ip bgp 8.8.8.8
BGP routing table information for VRF default, address family IPv4 Unicast
BGP routing table entry for 8.8.8.8/32, version 222
Paths: (3 available, best #1)
Flags: (0x8008001a) (high32 00000000) on xmit-list, is in urib, is best urib rou
te, is in HW

  Advertised path-id 1
  Path type: external, path is valid, is best path, no labeled nexthop, in rib
  AS-Path: 65002 , path sourced external to AS
    20.1.0.2 (metric 0) from 20.1.0.2 (10.255.0.2)
      Origin IGP, MED 4294967295, localpref 200, weight 0

  Path type: external, path is valid, not best reason: Local Preference, no labe
led nexthop
  AS-Path: 65004 , path sourced external to AS
    20.3.0.2 (metric 0) from 20.3.0.2 (10.255.0.4)
      Origin IGP, MED 4294967295, localpref 100, weight 0

  Path type: external, path is valid, not best reason: Local Preference, no labe
led nexthop
  AS-Path: 65003 , path sourced external to AS
    20.2.0.2 (metric 0) from 20.2.0.2 (10.255.0.3)
      Origin IGP, MED 100, localpref 100, weight 0

  Path-id 1 advertised to peers:
    10.1.0.2           10.2.0.2           20.2.0.2           20.3.0.2    
----------------------------------------------------------------------------------------------------------------------------
R1#show ip bgp 8.8.8.8
BGP routing table entry for 8.8.8.8/32, version 44
Paths: (1 available, best #1, table default)
  Not advertised to any peer
  Refresh Epoch 1
  65002
    10.1.0.1 from 10.1.0.1 (10.255.0.1)
      Origin IGP, localpref 200, valid, internal, best
      rx pathid: 0, tx pathid: 0x0
----------------------------------------------------------------------------------------------------------------------------
R2#show ip bgp 8.8.8.8
BGP routing table entry for 8.8.8.8/32, version 44
Paths: (1 available, best #1, table default)
  Not advertised to any peer
  Refresh Epoch 1
  65002
    10.2.0.1 from 10.2.0.1 (10.255.0.1)
      Origin IGP, localpref 200, valid, internal, best
      rx pathid: 0, tx pathid: 0x0
```
`Edge_Router`에서 localpref 정책을 다시 적용한 결과, `8.8.8.8`에 대한 **best path**가 MED가 설정 되어있었던 `20.2.0.2(ISP2)`에서 localpref 200이 설정된 `20.1.0.2(ISP1)`로 변경되었다. 그러므로 localpref가 MED보다 우선인 것을 확인할 수 있다.
iBGP 피어인 `R1`, `R2`에서도 동일하게 localpref 200 경로가 best path로 선정되었으며, 정책 적용 전 `ISP2` 경로가 MED 100으로 선택되던 것과 달리 localpref 값이 전달되어 경로 선택에 반영됨을 확인하였다.

