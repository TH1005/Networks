
> # 5. Community

## 개요

<img width="1304" height="616" alt="image" src="https://github.com/user-attachments/assets/b5e39050-850c-46a3-8f93-4185f054b50e" />


<br>

BGP는 관리자가 정책을 통해서 경로 광고를 제어한다. 예를 라우터 A는 100개의 프리픽스를 iBGP 피어 라우터 B와 C에게 광고하고 있다. 이때 라우터 A의 프리픽스를 광고 받은 라우터 B와 C가 A의 프리픽스를 eBGP 외부로 광고하지 말아야한다면, 라우터 B와 C에서 prefix-list 100개를 생성하여 route-map에서 match deny를 통해 외부에 광고를 다시 하지 않도록 해야한다. 이렇게 되면 각 라우터에서 100개 씩 총 200번 작업을 해야하며, 라우터 A에서 새로운 프리픽스를 추가하여 광고를 하면 라우터 B와 C에서는 또 새로 광고 받은 프리픽스를 추가를 해줘야 한다.

<br>

이런 작업을 줄일 수 있는 것이 커뮤니티 속성이다. 라우터 A에서 광고할 프리픽스에 대한 prefix-list를 생성하고 route-map에서 커뮤니티 태그를 붙이고 no-export를 하면 라우터 B와 C에서는 별도로 설정할 것이 없이 전달받은 no-export를 보고 eBGP 외부로 전달하지 않게 된다.

<br>


## Comuunity 특징
- **경로에 붙이는 태그** : 특정 프리픽스의 처리 기준을 알려주기 위해서 BGP 경로에 붙여서 광고하는 속성.
- **정책 적용 단순화** : 정책을 적용할 IP 프리픽스를 일일이 생성해서 매칭하는 대신 이 경로들을 그룹으로 묶어서 일관적으로 처리할 수 있음.
-  **AS 간 정책 전달** : eBGP 경계를 넘지 못하는 localpref와 다르게 다른 AS로도 전달되므로, 상대 라우터가 내가 원하는 방식으로 처리하도록 유도할 수 있음.


<br>


## 동작 방식

1. 광고할 프리픽스를 prefix-list로 지정한 뒤, route-map을 통해 커뮤니티 태그를 부착하여 이웃 라우터로 전송
2. 별도의 prefix-list를 생성하지 않고, 전달받은 커뮤니티 태그를 기준으로 경로를 매칭하여 원하는 BGP 속성(Local Preference 변경, 필터링 등)을 적용한다.
3. 커뮤니티는 **선택적 전이** 속성이므로, 별도로 삭제하지 않는 한 다음 AS로 경로가 넘어갈 때 태그도 유지되기 때문에 연쇄적인 정책 제어가 가능하다.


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

## customer 광고 테이블 확인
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
      Community: 65000:666
      Rx SAFI: Unicast
BGP routing table entry for 10.1.3.0/24
 Paths: 1 available
  65001
    10.0.12.1 from - (0.0.0.0)
      Origin IGP, metric -, localpref -, IGP metric -, weight -, tag 0
      Received 4d23h ago, valid, local, best, redistributed (Connected)
      Community: no-export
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
      Community: 65000:666
      Rx SAFI: Unicast
BGP routing table entry for 10.1.4.0/24
 Paths: 1 available
  65001
    10.0.13.1 from - (0.0.0.0)
      Origin IGP, metric -, localpref -, IGP metric -, weight -, tag 0
      Received 4d23h ago, valid, local, best, redistributed (Connected)
      Community: 65000:80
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
      Community: 0:300
      Rx SAFI: Unicast
```

customer에서 `show ip bgp neighbors <이웃IP> advertised-routes detail`로  각 ISP에게 광고하는 광고 테이블을 확인할 수 있다. <br>
- `ISP1` : customer가 가진 모든 프리픽스를 다 광고하고 있음, 설정된 정책에 따라서 10.1.2.0/24는 **666**태그를 10.1.3.0/24는 **no-export** 태그를 달고 광고중이다.
- `ISP2` : deny 시켰던 10.1.3.0/24을 제외한 모든 프리픽스를 광고하고 있다. `ISP2`도 설정된 정책에 따라서 10.1.2.0/24에는 **666**태그를 10.1.4.0/24에는 **80**태그를 달고 광고하고 있다. 광고 테이블을 보면 203.0.113.0/24가 **ISP2**에게 광고 되고 있는데 이는 테이블에서 경로를 확인해보면 `65001 65000 65200`로 해당 프리픽스가 `ISP1`이 **best path**로 선정되어 있기 때문에 `ISP1`에게 받은  `UPSTREAM`의 광고를 다시 `ISP2`에게 광고중인것이다.


<br>

## 3.2 테스트 2 (`8.8.8.8`은 `ISP1`, `1.1.1.1`은 `ISP2`가 best path가 될 수 있도록 ip prefix를 route-map에 적용. 엣지 라우터에서 설정된 **best path**가 iBGP 피어에게 전달되는지 확인.)

<img width="996" height="491" alt="image" src="https://github.com/user-attachments/assets/a9c2c429-a4a2-4fcd-b2dc-8dce7da1e1bc" />

`ISP1`, `ISP2`는 모두 `8.8.8.8`과 `1.1.1.1`을 광고한다. 여기서 route-map 설정을 통해 `Edge_Router`에서 `8.8.8.8`은 `ISP1`로 `1.1.1.1`은 `ISP2`를 next-hop으로 하는 경로가 best path로 선정되도록 Edge_Router에 weight를 설정할 것이다. 

<br>

### Edge_Router Config (AS65001)
```java
ip prefix-list Pre_1.1.1.1 seq 5 permit 1.1.1.1/32 
ip prefix-list Pre_8.8.8.8 seq 5 permit 8.8.8.8/32 
!
route-map MAP_Weight_1.1.1.1 permit 10
  match ip address prefix-list Pre_1.1.1.1 
  set weight 100
route-map MAP_Weight_1.1.1.1 permit 20
route-map MAP_Weight_8.8.8.8 permit 10
  match ip address prefix-list Pre_8.8.8.8 
  set weight 100
route-map MAP_Weight_8.8.8.8 permit 20
!
interface Ethernet1/1
  no switchport
  ip address 10.1.0.1/30
  no shutdown

interface Ethernet1/2
  no switchport
  ip address 20.1.0.1/30
  no shutdown

interface Ethernet1/3
  no switchport
  ip address 20.2.0.1/30
  no shutdown

router bgp 65001
  router-id 10.255.0.1
  bestpath med missing-as-worst
  bestpath always-compare-med
  address-family ipv4 unicast
    network 10.1.0.0/30
  neighbor 10.1.0.2
    remote-as 65001
    address-family ipv4 unicast
  neighbor 20.1.0.2
    remote-as 65002
    address-family ipv4 unicast
      route-map MAP_Weight_8.8.8.8 in
  neighbor 20.2.0.2
    remote-as 65003
    address-family ipv4 unicast
      route-map MAP_Weight_1.1.1.1 in

```

---

**Router, ISP 설정은 테스트 3.1과 동일함**


### 설정 요약
`Edge_Router`에서 `8.8.8.8`과 `1.1.1.1`을 매칭하는 prefix-list와, 매칭 시 weight를 200으로 설정하는 route-map(나머지 경로는 permit)을 생성하였다. `8.8.8.8`은 `ISP1`이, `1.1.1.1`은 `ISP2`가 **best path**가 되도록 각 `ISP` 이웃의 광고에 해당 prefix만 매칭하는 route-map을 적용하였다.

<br>

## best path 확인
```java
Edge_Router# show ip bgp 8.8.8.8
BGP routing table information for VRF default, address family IPv4 Unicast
BGP routing table entry for 8.8.8.8/32, version 42
Paths: (2 available, best #1)
Flags: (0x08001a) (high32 00000000) on xmit-list, is in urib, is best urib route
, is in HW

  Advertised path-id 1
  Path type: external, path is valid, is best path, no labeled nexthop, in rib
  AS-Path: 65002 , path sourced external to AS
    20.1.0.2 (metric 0) from 20.1.0.2 (10.255.1.1)
      Origin IGP, MED 4294967295, localpref 100, weight 100

  Path type: external, path is valid, not best reason: Weight, no labeled nextho
p
  AS-Path: 65003 , path sourced external to AS
    20.2.0.2 (metric 0) from 20.2.0.2 (10.255.1.2)
      Origin IGP, MED 100, localpref 100, weight 0

  Path-id 1 advertised to peers:
    10.1.0.2           20.2.0.2  

------------------------------------------------------------------------------------------------------------------------------

Edge_Router# show ip bgp 1.1.1.1
BGP routing table information for VRF default, address family IPv4 Unicast
BGP routing table entry for 1.1.1.1/32, version 43
Paths: (2 available, best #2)
Flags: (0x08001a) (high32 00000000) on xmit-list, is in urib, is best urib route
, is in HW

  Path type: external, path is valid, not best reason: Weight, no labeled nextho
p
  AS-Path: 65002 , path sourced external to AS
    20.1.0.2 (metric 0) from 20.1.0.2 (10.255.1.1)
      Origin IGP, MED 4294967295, localpref 100, weight 0

  Advertised path-id 1
  Path type: external, path is valid, is best path, no labeled nexthop, in rib
  AS-Path: 65003 , path sourced external to AS
    20.2.0.2 (metric 0) from 20.2.0.2 (10.255.1.2)
      Origin IGP, MED 100, localpref 100, weight 100

  Path-id 1 advertised to peers:
    10.1.0.2           20.1.0.2   
```

`Edge_Router`에서 확인 결과 `8.8.8.8`과 `1.1.1.1`에 대한 **best path**가 `8.8.8.8`은 `20.1.0.2(ISP1)`이 `1.1.1.1`은 `20.2.0.2(ISP2)`가 각각 weight 100으로 **best path**로 선정된 것을 확인할 수 있다. 

<br>

### Router의 next-hop 확인

```java
Router#show ip bgp 8.8.8.8
BGP routing table entry for 8.8.8.8/32, version 0
Paths: (1 available, no best path)
  Not advertised to any peer
  Refresh Epoch 1
  65002
    20.1.0.2 (inaccessible) from 10.1.0.1 (10.255.0.1)
      Origin IGP, localpref 100, valid, internal
      rx pathid: 0, tx pathid: 0
Router#show ip bgp 1.1.1.1
BGP routing table entry for 1.1.1.1/32, version 0
Paths: (1 available, no best path)
  Not advertised to any peer
  Refresh Epoch 1
  65003
    20.2.0.2 (inaccessible) from 10.1.0.1 (10.255.0.1)
      Origin IGP, metric 100, localpref 100, valid, internal
      rx pathid: 0, tx pathid: 0
```

`Router`에서 `show ip bgp`로 확인한 결과, `8.8.8.8`은 `20.1.0.2(ISP1)`을, `1.1.1.1`은 20.2.0.2(ISP2)를 **best path**로 선정 되었다. 이는 Weight 속성의 영향이 아닌 `ISP`에 도달하기 위한 경로가 1개이기 때문에 `Edge_Router`의 경로를 그대로 광고받은 것이다. 

<br>

## 3.3 테스트 3 (`Edge_Router` 2대 구성에서 `8.8.8.8` 경로에 적용한 weight의 iBGP 전달 여부 확인)

<img width="577" height="432" alt="image" src="https://github.com/user-attachments/assets/618da69d-1d10-40ba-b394-c5121003c40d" />

weight는 속성값을 iBGP 내부로 전달하지 않는다. `Edge_Router`가 2대인 환경에서 각 라우터가 `ISP` 방향으로 weight를 설정했을 때, 내부 


### Edge_Router_1 Config (BGP 부분)
```java
route-map MAP_Weight permit 10
  set weight 100
!
router bgp 65001
  router-id 10.255.0.1
  bestpath med missing-as-worst
  bestpath always-compare-med
  address-family ipv4 unicast
    network 10.1.0.0/30
    network 10.3.0.0/30
  neighbor 10.1.0.2
    remote-as 65001
    address-family ipv4 unicast
      next-hop-self
  neighbor 10.3.0.2
    remote-as 65001
    address-family ipv4 unicast
      next-hop-self
  neighbor 20.1.0.2
    remote-as 65002
    address-family ipv4 unicast
      route-map MAP_Weight in
```

---

### Edge_Router_2 Config (BGP 부분)
```java
route-map MAP_Weight permit 10
  set weight 100
!
router bgp 65001
  router-id 10.255.0.3
  address-family ipv4 unicast
    network 10.2.0.0/30
    network 10.3.0.0/30
  neighbor 10.2.0.2
    remote-as 65001
    address-family ipv4 unicast
      next-hop-self
  neighbor 10.3.0.1
    remote-as 65001
    address-family ipv4 unicast
      next-hop-self
  neighbor 20.2.0.2
    remote-as 65003
    address-family ipv4 unicast
      route-map MAP_Weight in
```

---

###  Router Config (BGP 부분)
```java
router bgp 65001
 bgp router-id 10.255.0.2
 bgp log-neighbor-changes
 neighbor 10.1.0.1 remote-as 65001
 neighbor 10.2.0.1 remote-as 65001
 !
 address-family ipv4
  neighbor 10.1.0.1 activate
  neighbor 10.2.0.1 activate
 exit-address-family
```

`Router`와 `Edge_Router`들은 모두 iBGP 피어링을 맺은 상태이다. `ISP1`과 `ISP2`는 각 `Edge_Router_1`과 `Edge_Router_2`에게 `8.8.8.8`을 광고하고 있다. 각 `Edge_Router`는 `ISP` 방향으로 weight값을 잡아 놓은 상태이며 이때 `Router`의 **best path**를 확인해볼것이다.

<br>

### 적용 후 확인 결과
```java
Router#show ip bgp 8.8.8.8
BGP routing table entry for 8.8.8.8/32, version 16
Paths: (2 available, best #2, table default)
  Not advertised to any peer
  Refresh Epoch 1
  65003
    10.2.0.1 from 10.2.0.1 (10.255.0.3)
      Origin IGP, localpref 100, valid, internal
      rx pathid: 0, tx pathid: 0
  Refresh Epoch 1
  65002
    10.1.0.1 from 10.1.0.1 (10.255.0.1)
      Origin IGP, localpref 100, valid, internal, best
      rx pathid: 0, tx pathid: 0x0
```

`Router`에서 show ip bgp 8.8.8.8로 확인한 결과, `Edge_Router_1(10.1.0.1)`을 통해 학습한 `ISP1` 경로가 **best path**로 선정되었다. 두 경로는 모두 iBGP로 수신하였고 localpref 100, MED 없음으로 동일하다. `Edge_Router`에 설정한 weight는 iBGP로 전달되지 않으므로 `Router`는 weight를 알 수 없고, 속성 단계에서는 우선순위가 갈리지 않았다. 따라서 후순위 비교대상인 router-id 비교에서 `Edge_Router_1`의 router-id(10.255.0.1)가 `Edge_Router_2`의 router-id(10.255.0.3)보다 낮아 `ISP1` 경로가 **best path**로 선정되었다. 이를 통해 weight는 해당 장비에서만 유효하며 iBGP 피어에는 영향을 주지 않음을 확인할 수 있다.
<br>



