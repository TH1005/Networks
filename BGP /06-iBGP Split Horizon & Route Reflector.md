
> # 6. iBGP Split Horizon & Route Reflector 

## Split Horizon

## 개요

<img width="2720" height="1530" alt="image" src="https://github.com/user-attachments/assets/1ea5ae42-95c2-48ba-ae01-61f9a276a197" />

<br>

BGP는 이웃에게 받은 광고로 **best path**를 선정하고, 이를 또 다른 이웃에게 모두 전파한다. 이때 광고가 네트워크를 한 바퀴 돌아 출발지로 되돌아오면 문제가 생기므로, BGP에는 이를 막는 장치가 있다.

| 피어 종류 | 루프 방지 장치 |
|---|---|
| eBGP | 광고를 전달할 때마다 자신의 AS 번호를 **AS_PATH**에 붙이고, 자신의 AS 번호가 든 경로는 폐기 |
| iBGP | iBGP로 배운 경로는 다른 iBGP 피어에게 재전달하지 않음 (**Split Horizon**) |

iBGP에서 **AS_PATH** 검사 대신 **Split Horizon**을 쓰는 이유는, 같은 AS 안에서는 광고를 전달해도 **AS_PATH**가 변하지 않아 AS 번호로는 순환을 감지할 수 없기 때문이다.


### 루프 방지 장치가 없을 때의 광고 전파

1. 외부 eBGP 피어(AS 65001)가 `Leaf_1`에게 `10.1.0.0/24`를 광고한다.
2. `Leaf_1`이 `Spine_1`에게 이 프리픽스를 광고한다.
3. Split Horizon이 없으므로 `Spine_1`은 이를 `Leaf_2`에게 그대로 전달한다.
4. `Leaf_2`는 전달받은 광고를 다시 `Spine_2`에게 광고한다.
5. `Spine_2`는 자신과 직결된 `Leaf_1`에게 광고를 넘긴다.

**AS_PATH** 검사도 없으므로 `Leaf_1`은 **자신이 내보낸 경로가 한 바퀴 돌아온 것임을 감지하지 못하고** 정상 경로로 받아들인다.

### 문제

`10.1.0.0/24` 인터페이스가 다운되어 **커넥티드 라우팅이 사라지면**, 돌아온 경로가 `Leaf_1`의 유일한 경로가 된다.

- **포워딩 루프**: `Leaf_1`은 `10.1.0.0/24`가 자신의 프리픽스임에도 이 경로를 **best path**로 선택해 `Spine_2`로 패킷을 보낸다. 패킷은 `Spine_2` → `Leaf_2` → `Spine_1` → `Leaf_1`로 반복되다가 TTL이 소진되어 폐기된다.
- **유령 경로(count-to-infinity)**: 경로의 근원은 사라졌지만 각 라우터가 서로의 광고를 근거로 경로를 붙잡고 있어, 경로철회 이후에도 경로가 지워지지 않고 수렴이 지연된다.

### 결론

- **`AS_PATH` 검사(eBGP)**: 한 바퀴 돌아온 광고에는 자신의 AS 번호가 들어 있으므로 폐기할 수 있다. 순환 경로가 테이블에 들어오지 않으니 근원이 사라지면 withdraw가 깨끗이 전파된다.
- **Split Horizon(iBGP)**: iBGP로 배운 경로를 다른 iBGP 피어에게 넘기지 않으므로, 광고가 AS 내부에서 돌아다니는 일 자체가 생기지 않는다.

즉 두 장치는 모두 **순환 경로가 만들어지는 것을 원천 차단**하여 포워딩 루프와 유령 경로를 막는다.

### 부작용과 해결

**Split Horizon**을 지키면 `Spine`이 `Leaf_1`에게 배운 경로를 `Leaf_2`에게 전달하지 못해, `Leaf_2`는 `10.1.0.0/24`를 학습하지 못한다. 이를 해결하려면 **Route Reflector**를 사용한다.

<br>


## Comuunity 특징
- **경로에 붙이는 태그** : 특정 프리픽스의 처리 기준을 알려주기 위해서 BGP 경로에 붙여서 광고하는 속성.
- **정책 적용 단순화** : 정책을 적용할 IP 프리픽스를 일일이 생성해서 매칭하는 대신 이 경로들을 그룹으로 묶어서 일관적으로 처리할 수 있음.
-  **AS 간 정책 전달** : eBGP 경계를 넘지 못하는 localpref와 다르게 다른 AS로도 전달되므로, 상대 라우터가 내가 원하는 방식으로 처리하도록 유도할 수 있음.


<br>


### 동작 단계

| 단계 | 구분 | 동작 내용 | 비고 |
| :--- | :--- | :--- | :--- |
| **1단계** | **태그 부착 (송신)** | 광고할 프리픽스를 `prefix-list`로 지정한 뒤, `route-map`으로 커뮤니티 태그를 붙여 이웃 라우터로 전송 | 네이버에 `send-community` 설정 필요 |
| **2단계** | **정책 적용 (수신)** | 별도의 `prefix-list` 없이 `community-list`로 태그를 매칭해 `Local Preference` 변경, 블랙홀(`Null0`), 필터링 등 적용 | 프리픽스가 추가되어도 수신 측 정책 수정 불필요 |
| **3단계** | **속성 전파 (전이)** | **선택적 전이(Optional Transitive)** 속성이므로 별도로 삭제하지 않는 한 다음 AS로 넘어갈 때도 태그가 유지되어 연쇄 제어 가능 | `additive` 미사용 시 기존 태그 덮어쓰기 |

### 커뮤니티 유형별 전파 범위

| 커뮤니티 유형 | 대표 값 | 전파 범위 | 동작 설명 |
| :--- | :--- | :--- | :--- |
| **일반 커뮤니티** | `AS:값` (예: `65000:80`, `65000:100`) | **iBGP / eBGP 모두 전파** | 별도로 삭제하지 않는 한 타 AS까지 계속 전달 |
| **NO_EXPORT** | `no-export` | **동일 AS 내부(iBGP)까지만** | 내부 iBGP로는 전파되나 외부 eBGP 피어로는 광고 차단 |
| **NO_ADVERTISE** | `no-advertise` | **전파 안 함 (수신 라우터 한정)** | 수신한 라우터에서만 경로를 유지하고 iBGP/eBGP 모든 이웃으로 광고 차단 |
| **LOCAL_AS** | `local-as` (`no-export-subconfed`) | **로컬 서브 AS 내부까지만** | Confederation 내 다른 멤버 AS 및 외부 eBGP 피어로 광고 차단 |


<br>

## 1. 테스트 구성도
<img width="2720" height="1530" alt="image" src="https://github.com/user-attachments/assets/a6a41880-f45a-4502-b7f3-19c73e63eda4" />





### customer
고객사의 라우터 역할로 `UPSTREAM`과 통신하기 위해서 `ISP` 라우터와 BGP 피어링을 맺고 있으며 총 5개의 프리픽스를 광고한다. <br>
**10.1.0.0/24**는 별도의 정책을 설정하지 않는 광고 대역이다. <br>
**10.1.2.0/24**는 외부(UPSTREAM)에서 공격받고 있는 대역을 가정, 내부에서 ISP에게 인바운드 패킷 폐기 처리를 요청하는 대역이다. <br>
**10.1.3.0/24**는 `ISP1`에게만 광고를 하고 no-export 태그를 붙여서 `ISP`의 eBGP 피어인 `UPSTREAM`에 광고되지 않도록 처리한다. <br>
**10.1.4.0/24**는 `ISP2`에게 80태그를 붙여서 광고하며, `ISP2`는 광고를 받은 10.1.4.0/24에 localpref 80 설정을 한다. <br>
**10.2.0.0/24**는 `ISP`에는 광고를 전송하지만 `ISP`에서는 10.1.0.0/16에 대한 광고만 받도록 설정하여, 해당 광고를 무시한다.

### ISP
`UPSTREAM`과 `customer`의 광고를 전달하는 역할을 한다. 
`UPSTREAM`에서 광고받은 203.0.113.0/24 대역은 300 태그를 붙여서 ISP2가 연결된 다른 `UPSTREAM`으로 보내지 않도록 설정한다. <br>
`customer`에게 받은 광고는 100 태그를 붙여서 UPSTREAM에 올라갈 수 있도록한다.

### UPSTREAM 
203.0.113.0/24 대역을 `ISP2`에게 광고한다.

**사용 장비 : CISCO vNXOS(ISP1, ISP2), Arista vEOS(customer, UPSTEAM1, UPSTEAM2)**


<br>

## 2. 테스트 시나리오

### 트래픽 플로우
<img width="2720" height="1530" alt="image" src="https://github.com/user-attachments/assets/4cbd11a5-3f4f-48d2-aa72-9b6c677411f8" />



> - `customer`에서 광고하는 각 대역과 부착된 태그에 따라서 광고 전파 및 차단, 경로 설정이 올바르게 되는지 확인
> - `UPSTREAM1`에서 광고하는 203.0.113.0/24가 ISP2를 통해서 다시 `UPSTREAM2`로 광고되지 않도록 커뮤니티 설정 


<br>

## 3. 테스트

### customer (AS65001)
<details>
   <summary></summary>
   
```java
interface Ethernet1
   description to-isp1
   no switchport
   ip address 10.0.12.1/30
!
interface Ethernet2
   description to-isp2
   no switchport
   ip address 10.0.13.1/30
   interface Loopback4
   ip address 10.2.0.1/24
!
interface Loopback10
   ip address 10.1.0.1/24
!
interface Loopback13
   ip address 10.1.3.1/24
!
interface Loopback14
   ip address 10.1.4.1/24
!
ip routing
!
ip prefix-list TAG_666 seq 10 permit 10.1.2.0/24
ip prefix-list TAG_80 seq 10 permit 10.1.4.0/24
ip prefix-list TAG_NO-EXPORT seq 10 permit 10.1.3.0/24
!
ip route 10.1.2.1/32 Null0
!
route-map AD_ISP1 permit 10
   match ip address prefix-list TAG_666
   set community 65000:666
!
route-map AD_ISP1 permit 20
   match ip address prefix-list TAG_NO-EXPORT
   set community no-export
!
route-map AD_ISP1 permit 40
!
route-map AD_ISP2 permit 10
   match ip address prefix-list TAG_666
   set community 65000:666
!
route-map AD_ISP2 deny 20
   match ip address prefix-list TAG_NO-EXPORT
!
route-map AD_ISP2 permit 30
   match ip address prefix-list TAG_80
   set community 65000:80
!
route-map AD_ISP2 permit 40
!
router bgp 65001
   router-id 10.255.0.1
   neighbor 10.0.12.2 remote-as 65000
   neighbor 10.0.12.2 description isp1
   neighbor 10.0.12.2 route-map AD_ISP1 out
   neighbor 10.0.12.2 send-community
   neighbor 10.0.13.2 remote-as 65000
   neighbor 10.0.13.2 description isp2
   neighbor 10.0.13.2 route-map AD_ISP2 out
   neighbor 10.0.13.2 send-community
   network 10.1.0.0/24
   network 10.1.2.1/32
   network 10.1.3.0/24
   network 10.1.4.0/24
   network 10.2.0.0/24
!
```

`ISP1`과`ISP2`랑 BGP 피어링을 맺고 있다 기본적으로 5개의 프리픽스를 가지고 있다.<br>
`ISP1`에게는 모든 프리픽스를 다 광고하고 이중 10.1.2.0/24는 666 태그를 10.1.3.0/24은 eBGP로 광고하지 않도록 no-export를 설정했다. <br>
`ISP2`에게는 10.1.3.0/24를 제외하고 광고하며, 이중 10.1.2.0/24는 666 태그를 10.1.4.0/24은 80 태그를 적용하여 `ISP2`에서 localpref 80 설정을 하도록하여 `ISP`에서 10.1.4.0/24로 패킷이 들어올 때 `ISP1` 회선을 이용하도록 설정했다.


</details>

---

### ISP1 Config (AS65002)
<details>
   <summary></summary>

```java
ip prefix-list PRE_10.1.0.0 seq 10 permit 10.1.0.0/16 le 32 
ip community-list standard TAG_666_BH seq 5 permit 65000:666 
ip community-list standard TAG_NO_EXPORT seq 5 permit no-export 
route-map FROM_CUST permit 10
  match community TAG_666_BH 
  set ip next-hop 192.0.2.1    
route-map FROM_CUST permit 20
  match community TAG_NO_EXPORT 
  set community 65000:100 additive 
route-map FROM_CUST permit 30
  match ip address prefix-list PRE_10.1.0.0 
  set community 65000:100 additive 
vrf context management


interface Ethernet1/1
  description to-cust
  no switchport
  ip address 10.0.12.2/30
  no shutdown

interface Ethernet1/2
  description to-isp2
  no switchport
  ip address 10.0.23.1/30
  no shutdown
!
router bgp 65000
  router-id 10.255.0.2
  address-family ipv4 unicast
  neighbor 10.0.12.1
    remote-as 65001
    description cust
    address-family ipv4 unicast
      send-community
      route-map FROM_CUST in
  neighbor 10.0.23.2
    remote-as 65000
    description isp2
    address-family ipv4 unicast
      send-community
      next-hop-self
```

`ISP1`에서는 `customer`에게 10.1.0.0/16에 포함되는 프리픽스 광고만 받도록 설정했다. 또한 666 태그를 달고 광고된 10.1.2.0/24 대역을 Null0으로 `UPSTREAM`에서 통신을 시도해서 `ISP1`로 들어올 때 패킷을 바로 폐기시켜버리도록 설정했다. 
또한 `ISP2`에서 `customer`광고와 `UPSTREAM`광고를 구분할 수 있게 하기 위하여 100 태그를 추가로 붙여서 재광고 하도록 설정했다.


</details>

---

### ISP2 Config (AS65000)
<details>
   <summary></summary>
   
```java
ip prefix-list PRE_10.1.0.0 seq 10 permit 10.1.0.0/16 le 32 
ip prefix-list PRE_203.0.113.0 seq 5 permit 203.0.113.0/24 
ip community-list standard TAG_100 seq 10 permit 65000:100 
ip community-list standard TAG_666_BH seq 10 permit 65000:666 
ip community-list standard TAG_80_PREF seq 10 permit 65000:80 
route-map AD_UPSTREAM permit 10
  match community TAG_100 
route-map FROM_CUST permit 10
  match community TAG_666_BH 
  set ip next-hop 192.0.2.1    
route-map FROM_CUST permit 20
  match ip address prefix-list PRE_10.1.0.0 
  match community TAG_80_PREF 
  set local-preference 80
  set community 65000:100 additive 
route-map FROM_CUST permit 30
  match ip address prefix-list PRE_10.1.0.0 
  set community 65000:100 additive 
route-map FROM_UPSTREAM permit 10
  match ip address prefix-list PRE_203.0.113.0 
  set community 0:300 
vrf context management


interface Ethernet1/1
  description to-isp1
  no switchport
  ip address 10.0.23.2/30
  no shutdown

interface Ethernet1/2
  description to-up1
  no switchport
  ip address 10.0.24.1/30
  no shutdown

interface Ethernet1/3
  description to-up2
  no switchport
  ip address 10.0.25.1/30
  no shutdown

interface Ethernet1/4
  no switchport
  ip address 10.0.13.2/30
  no shutdown
!
router bgp 65000
  router-id 10.255.0.3
  address-family ipv4 unicast
  neighbor 10.0.13.1
    remote-as 65001
    description cust
    address-family ipv4 unicast
      send-community
      route-map FROM_CUST in
  neighbor 10.0.23.1
    remote-as 65000
    description isp1
    address-family ipv4 unicast
      send-community
      next-hop-self
  neighbor 10.0.24.2
    remote-as 65100
    description up1
    address-family ipv4 unicast
      send-community
      route-map FROM_UPSTREAM in
      route-map AD_UPSTREAM out
  neighbor 10.0.25.2
    remote-as 65200
    description up2
    address-family ipv4 unicast
      send-community
      route-map FROM_UPSTREAM in
      route-map AD_UPSTREAM out
```

`ISP2`도 동일하게 `customer`에게 10.1.0.0/16에 포함되는 프리픽스 광고만 받고, 666 태그를 달고 광고된 10.1.2.0/24 대역을 Null0으로 `UPSTREAM`에서 통신을 시도해서 `ISP2`로 들어올 때 패킷을 바로 폐기시켜버리도록 설정했다. 
내.외부에서 들어오고 나갈 때 트래픽을 구분할 수 있도록 `customer`광고와 `UPSTREAM`광고를 구분할 수 있게 하기 위해서 `customer`의 광고에는 100 태그를 `UPSTREAM`의 광고는 300을 설정하도록 했다.

</details>

---

### UPSTREAM1 (AS65100)
<details>
   <summary></summary>

```java
interface Ethernet1
   description to-isp2
   no switchport
   ip address 10.0.24.2/30
!
interface Loopback0
   ip address 203.0.113.1/24
!
router bgp 65100
   router-id 10.255.0.4
   neighbor 10.0.24.1 remote-as 65000
   neighbor 10.0.24.1 description isp2
   neighbor 10.0.24.1 send-community
   network 203.0.113.0/24
```

</details>

---

### UPSTREAM2 (AS65200)
<details>
   <summary></summary>
   
```java
interface Ethernet1
   description to-isp2
   no switchport
   ip address 10.0.25.2/30
!
interface Loopback0
   ip address 203.0.113.1/24
!
router bgp 65200
   router-id 10.255.0.5
   neighbor 10.0.25.1 remote-as 65000
   neighbor 10.0.25.1 description isp2
   neighbor 10.0.25.1 send-community
   network 203.0.113.0/24
!
```

</details>

---

<br>

## customer -> ISP 광고 테이블 확인
```java
cust(config)#show ip bgp neighbors 10.0.12.2 advertised-routes detai
BGP routing table information for VRF default
Router identifier 10.255.0.1, local AS number 65001
Update wait-install is disabled
BGP routing table entry for 10.1.0.0/24
 Paths: 1 available
  65001
    10.0.12.1 from - (0.0.0.0)
      Origin IGP, metric -, localpref -, IGP metric -, weight -, tag 0
      Received 4d23h ago, valid, local, best, redistributed (Connected)
      Rx SAFI: Unicast
BGP routing table entry for 10.1.2.0/24
 Paths: 1 available
  65001
    10.0.12.1 from - (0.0.0.0)
      Origin INCOMPLETE, metric -, localpref -, IGP metric -, weight -, tag 0
      Received 00:00:39 ago, valid, local, best, redistributed (Static)
      Community: 65000:666              # 태그 부착
      Rx SAFI: Unicast
BGP routing table entry for 10.1.3.0/24
 Paths: 1 available
  65001
    10.0.12.1 from - (0.0.0.0)
      Origin IGP, metric -, localpref -, IGP metric -, weight -, tag 0
      Received 4d23h ago, valid, local, best, redistributed (Connected)
      Community: no-export              # 태그 부착
      Rx SAFI: Unicast
BGP routing table entry for 10.1.4.0/24
 Paths: 1 available
  65001
    10.0.12.1 from - (0.0.0.0)
      Origin IGP, metric -, localpref -, IGP metric -, weight -, tag 0
      Received 4d23h ago, valid, local, best, redistributed (Connected)
      Rx SAFI: Unicast
BGP routing table entry for 10.2.0.0/24
 Paths: 1 available
  65001
    10.0.12.1 from - (0.0.0.0)
      Origin IGP, metric -, localpref -, IGP metric -, weight -, tag 0
      Received 3d10h ago, valid, local, best, redistributed (Connected)
      Rx SAFI: Unicast

------------------------------------------------------------------------------------------------------------------------------

cust(config)#show ip bgp neighbors 10.0.13.2 advertised-routes detail
BGP routing table information for VRF default
Router identifier 10.255.0.1, local AS number 65001
Update wait-install is disabled
BGP routing table entry for 10.1.0.0/24
 Paths: 1 available
  65001
    10.0.13.1 from - (0.0.0.0)
      Origin IGP, metric -, localpref -, IGP metric -, weight -, tag 0
      Received 4d23h ago, valid, local, best, redistributed (Connected)
      Rx SAFI: Unicast
BGP routing table entry for 10.1.2.0/24
 Paths: 1 available
  65001
    10.0.13.1 from - (0.0.0.0)
      Origin INCOMPLETE, metric -, localpref -, IGP metric -, weight -, tag 0
      Received 00:01:00 ago, valid, local, best, redistributed (Static)
      Community: 65000:666              # 태그 부착
      Rx SAFI: Unicast
BGP routing table entry for 10.1.4.0/24
 Paths: 1 available
  65001
    10.0.13.1 from - (0.0.0.0)
      Origin IGP, metric -, localpref -, IGP metric -, weight -, tag 0
      Received 4d23h ago, valid, local, best, redistributed (Connected)
      Community: 65000:80              # 태그 부착
      Rx SAFI: Unicast
BGP routing table entry for 10.2.0.0/24
 Paths: 1 available
  65001
    10.0.13.1 from - (0.0.0.0)
      Origin IGP, metric -, localpref -, IGP metric -, weight -, tag 0
      Received 3d10h ago, valid, local, best, redistributed (Connected)
      Rx SAFI: Unicast
BGP routing table entry for 203.0.113.0/24
 Paths: 1 available
  65001 65000 65200
    10.0.13.1 from 10.0.12.2 (10.255.0.2)
      Origin IGP, metric -, localpref -, IGP metric -, weight -, tag 0
      Received 00:15:52 ago, valid, external, best
      Community: 0:300              # 태그 부착
      Rx SAFI: Unicast
```

`customer`에서 `show ip bgp neighbors <이웃IP> advertised-routes detail` 명령어를 통해 각 ISP로 송신하는 광고 테이블을 확인할 수 있다.

- **ISP1** : customer가 보유한 자사 프리픽스를 모두 광고하고 있으며, 설정된 정책에 따라 10.1.2.0/24에는 666 태그를, 10.1.3.0/24에는 no-export 태그를 부착하여 광고 중이다.

- **ISP2** : 아웃바운드 정책에서 차단(deny)한 10.1.3.0/24를 제외한 프리픽스를 광고하고 있으며, 설정된 정책에 따라 10.1.2.0/24에는 666 태그를, 10.1.4.0/24에는 80 태그를 달아 광고하고 있다. 또한 광고 테이블을 보면 외부 대역인 203.0.113.0/24가 `ISP2`에게 함께 광고되고 있는데, BGP 테이블에서 해당 경로`65001 65000 65200`를 확인해 보면 `ISP1` 경유 경로가 **best Path**로 선출되어 있기 때문에 ISP1로부터 수신한 `UPSTREAM`의 경로가 아웃바운드 필터 미적용으로 인해 `ISP2`에게 재광고되고 있는 것이다.

<br>


## ISP1/ISP2 받은 광고 확인 

```java
ISP1# show ip bgp neighbors 10.0.12.1 routes 

Peer 10.0.12.1 routes for address family IPv4 Unicast:
BGP table version is 16, Local Router ID is 10.255.0.2
Status: s-suppressed, x-deleted, S-stale, d-dampened, h-history, *-valid, >-best
Path type: i-internal, e-external, c-confed, l-local, a-aggregate, r-redist, I-i
njected
Origin codes: i - IGP, e - EGP, ? - incomplete, | - multipath, & - backup, 2 - b
est2

   Network            Next Hop            Metric     LocPrf     Weight Path
*>e10.1.0.0/24        10.0.12.1                                      0 65001 i
  e10.1.2.0/24        192.0.2.1                                      0 65001 ?
*>e10.1.3.0/24        10.0.12.1                                      0 65001 i
*>e10.1.4.0/24        10.0.12.1                                      0 65001 i

------------------------------------------------------------------------------------------------------------------------------

ISP2# show ip bgp neighbors 10.0.13.1 routes 

Peer 10.0.13.1 routes for address family IPv4 Unicast:
BGP table version is 25, Local Router ID is 10.255.0.3
Status: s-suppressed, x-deleted, S-stale, d-dampened, h-history, *-valid, >-best
Path type: i-internal, e-external, c-confed, l-local, a-aggregate, r-redist, I-i
njected
Origin codes: i - IGP, e - EGP, ? - incomplete, | - multipath, & - backup, 2 - b
est2

   Network            Next Hop            Metric     LocPrf     Weight Path
*>e10.1.0.0/24        10.0.13.1                                      0 65001 i
  e10.1.2.0/24        192.0.2.1                                      0 65001 ?
* e10.1.4.0/24        10.0.13.1                          80          0 65001 i

```

각 `ISP`에서 `customer`에게 받은 광고를 확인한 결과 `ISP1`에서는 5개의 프리픽스 중 `ISP`에서 허용한 대역이 아닌 10.2.0.0/24을 제외한 모든 프리픽스에 대한 광고를 수신하였다. `ISP2`는 10.1.3.0/24까지 제외한 3개의 프리픽스에 대한 광고를 수신한 것을 확인할 수 있다.
위에서 `customer`는 `ISP2`에게 `ISP1`에게서 받은 203.0.113.0/24를 광고했지만 `ISP2`는 `customer`에게서 받은 203.0.113.0/24 광고의 path에 `65001 65000 65200` 자신의 AS 번호가 붙어있기 때문에 eBGP 루프방지 메커니즘에 의해서 `customer`에게 받은 광고는 폐기 처리된다.




<br>


## ISP에서 태그에 따라 적용된 정책 확인

```java

ISP1# show ip route 10.1.2.0
IP Route Table for VRF "default"
'*' denotes best ucast next-hop
'**' denotes best mcast next-hop
'[x/y]' denotes [preference/metric]
'%<string>' in via output denotes VRF <string>


10.1.2.0/24, ubest/mbest: 1/0
*via 192.0.2.1, [20/0], 00:05:19, bgp-65000, external, tag 65001





ISP1# show ip bgp neighbors 10.0.23.2 advertised-routes



Peer 10.0.23.2 routes for address family IPv4 Unicast:
BGP table version is 18, Local Router ID is 10.255.0.2
Status: s-suppressed, x-deleted, S-stale, d-dampened, h-history, *-valid, >-best
Path type: i-internal, e-external, c-confed, l-local, a-aggregate, r-redist, I-i
njected

Origin codes: i - IGP, e - EGP, ? - incomplete, | - multipath, & - backup, 2 - best2



Network Next Hop Metric LocPrf Weight Path
*>e10.1.0.0/24 10.0.12.1 0 65001 i
*>e10.1.2.0/24 192.0.2.1 0 65001 ?
*>e10.1.3.0/24 10.0.12.1 0 65001 i
*>e10.1.4.0/24 10.0.12.1 0 65001 i



--------------------------------------------------------------------------------------------------------------


ISP2# show ip bgp 10.1.3.0
BGP routing table information for VRF default, address family IPv4 Unicast
BGP routing table entry for 10.1.3.0/24, version 19
Paths: (1 available, best #1)
Flags: (0x8008001a) (high32 00000000) on xmit-list, is in urib, is best urib route, is in HW



Advertised path-id 1
Path type: internal, path is valid, is best path, no labeled nexthop, in rib
AS-Path: 65001 , path sourced external to AS
10.0.23.1 (metric 0) from 10.0.23.1 (10.255.0.2)
Origin IGP, MED not set, localpref 100, weight 0
Community: 65000:100 no-export





ISP2# show ip bgp 10.1.4.0/24
BGP routing table information for VRF default, address family IPv4 Unicast
BGP routing table entry for 10.1.4.0/24, version 18
Paths: (2 available, best #1)
Flags: (0x8008001a) (high32 00000000) on xmit-list, is in urib, is best urib route, is in HW



Advertised path-id 1
Path type: internal, path is valid, is best path, no labeled nexthop, in rib
AS-Path: 65001 , path sourced external to AS
10.0.23.1 (metric 0) from 10.0.23.1 (10.255.0.2)
Origin IGP, MED not set, localpref 100, weight 0
Community: 65000:100



Path type: external, path is valid, not best reason: Local Preference, no labe
led nexthop
AS-Path: 65001 , path sourced external to AS
10.0.13.1 (metric 0) from 10.0.13.1 (10.255.0.1)
Origin IGP, MED not set, localpref 80, weight 0
Community: 65000:80 65000:100


Path-id 1 advertised to peers:
10.0.2.2 10.0.25.2
```

`ISP1`에서는 666 태그가 적용된 10.1.2.0/24의 Next-Hop이 블랙홀 더미 IP인 192.0.2.1(Null0)로 변경되어 라우팅 테이블(*via 192.0.2.1)에 정상 등록되었으며, 해당 블랙홀 경로를 `ISP2`와의 iBGP 광고 테이블로도 동일하게 전파하여 백본 단에서 트래픽이 즉시 폐기되도록 적용되었다.

`ISP2`에서는 `ISP1`로부터 iBGP를 통해 수신한 10.1.3.0/24에 no-export 태그가 유지되면서 advertised to peers 항목이 제외되어 외부 `UPSTREAM`으로의 재광고가 차단되었다. 또한 10.1.4.0/24는 customer 직결 경로가 65000:80 정책에 의해 localpref 80으로 낮아지며 탈락하고, localpref 100을 유지한 ISP1 경유 iBGP 경로가 **best path**로 선출되어 주 회선 우선 처리가 정상 적용되었다.


<br>


## ISP -> UPSTREAM 광고 테이블 확인 

```java
ISP2# show ip bgp neighbors 10.0.24.2 advertised-routes 

Peer 10.0.24.2 routes for address family IPv4 Unicast:
BGP table version is 25, Local Router ID is 10.255.0.3
Status: s-suppressed, x-deleted, S-stale, d-dampened, h-history, *-valid, >-best
Path type: i-internal, e-external, c-confed, l-local, a-aggregate, r-redist, I-i
njected
Origin codes: i - IGP, e - EGP, ? - incomplete, | - multipath, & - backup, 2 - b
est2

   Network            Next Hop            Metric     LocPrf     Weight Path
*>e10.1.0.0/24        10.0.13.1                                      0 65001 i
*>i10.1.4.0/24        10.0.23.1                         100          0 65001 i

-------------------------------------------------------------------------------------------------------------

ISP2# show ip bgp neighbors 10.0.25.2 advertised-routes 

Peer 10.0.25.2 routes for address family IPv4 Unicast:
BGP table version is 25, Local Router ID is 10.255.0.3
Status: s-suppressed, x-deleted, S-stale, d-dampened, h-history, *-valid, >-best
Path type: i-internal, e-external, c-confed, l-local, a-aggregate, r-redist, I-i
njected
Origin codes: i - IGP, e - EGP, ? - incomplete, | - multipath, & - backup, 2 - b
est2

   Network            Next Hop            Metric     LocPrf     Weight Path
*>e10.1.0.0/24        10.0.13.1                                      0 65001 i
*>i10.1.4.0/24        10.0.23.1                         100          0 65001 i
```

`ISP2`에서는 블랙홀 처리된 10.1.2.0/24와 no-export 커뮤니티로 외부 eBGP 전파가 제한된 10.1.3.0/24를 제외하고, 정상 고객사 대역인 10.1.0.0/24와 10.1.4.0/24만 각 `UPSTREAM`으로 광고되고 있다. 또한 기존에는 `ISP2`가 `UPSTREAM1`로부터 수신한 경로를 `UPSTREAM2`로 재광고하는 문제가 있었으나, `ISP2`에서 수신하는 `UPSTREAM` 광고에 **300** 태그를 적용하고 `UPSTREAM` 아웃바운드 정책으로 내부 식별 태그인 100이 적용된 프리픽스만 전달되도록 제한함으로써 `UPSTREAM` 간 경로 재전파를 원천 차단하였다. 


<br>

## UPSTREAM 라우팅 테이블 및 통신 확인

```java
UPSTREAM1#show ip route bgp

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

 B E      10.1.0.0/24 [200/0] via 10.0.24.1, Ethernet1
 B E      10.1.4.0/24 [200/0] via 10.0.24.1, Ethernet1

--------------------------------------------------------------------------------------------------------------

UPSTREAM2#show ip route bgp 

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

 B E      10.1.0.0/24 [200/0] via 10.0.25.1, Ethernet1
 B E      10.1.4.0/24 [200/0] via 10.0.25.1, Ethernet1

```

<br>

각 `UPSTREAM`의 라우팅 테이블에는 최종으로 별도의 정책이 없었던 10.1.0.0/24와 `ISP2`에서 locapref 80을 설정하는 정책이 적용된 10.1.4.0/24가 `UPSTREAM`으로 광고되어 라우팅 테이블에 등록 되엇다. 

<br>

```java
UPSTREAM1#traceroute 10.1.0.1 source 203.0.113.1
traceroute to 10.1.0.1 (10.1.0.1), 30 hops max, 60 byte packets
 1  10.0.24.1 (10.0.24.1)  35.318 ms  40.471 ms  49.258 ms
 2  10.1.0.1 (10.1.0.1)  61.578 ms  71.632 ms  79.267 ms

UPSTREAM1#traceroute 10.1.4.1 source 203.0.113.1
traceroute to 10.1.4.1 (10.1.4.1), 30 hops max, 60 byte packets
 1  10.0.24.1 (10.0.24.1)  31.441 ms  35.775 ms  40.047 ms
 2  10.0.23.1 (10.0.23.1)  46.949 ms  53.088 ms  59.969 ms
 3  10.1.4.1 (10.1.4.1)  69.942 ms  76.503 ms  82.423 ms
```

 `ISP2`에서 203.0.113.0/24의 **best path**로 설정된 `UPSTREAM1`에서 customer 내부로 통신결과 


<br>



