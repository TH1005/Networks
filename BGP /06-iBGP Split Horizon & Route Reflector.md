
> # 6. iBGP Split Horizon & Route Reflector 

## Split Horizon

## 개요

<img width="2720" height="1530" alt="image" src="https://github.com/user-attachments/assets/1ea5ae42-95c2-48ba-ae01-61f9a276a197" />

<br>

BGP는 이웃에게 받은 광고로 **best path**를 선정하고, 이를 또 다른 이웃에게 모두 전파한다. 이때 광고가 네트워크를 한 바퀴 돌아 출발지로 되돌아오면 문제가 생기므로, BGP에는 이를 막는 장치가 존재한다.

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
- **유령 경로**: 인터페이스는 다운 됐지만, 광고를 전달하는 각 라우터가 서로의 광고로 경로를 붙잡고 있어, 경로 철회 이후에도 경로가 지워지지 않고 철회 수렴이 지연된다.

### 결론

- **`AS_PATH` 검사(eBGP)**: 한 바퀴 돌아온 광고에는 자신의 AS 번호가 들어 있으므로 폐기할 수 있다. 순환 경로가 테이블에 들어오지 않으니 근원이 사라지면 경로 철회 깨끗이 전파된다.
- **Split Horizon(iBGP)**: iBGP로 배운 경로를 다른 iBGP 피어에게 넘기지 않으므로, 광고가 AS 내부에서 돌아다니는 일 자체가 생기지 않는다.

즉 두 장치는 모두 **순환 경로가 만들어지는 것을 원천 차단**하여 포워딩 루프와 유령 경로를 막는다.

### 부작용

**Split Horizon**을 지키면 `Spine`이 `Leaf_1`에게 배운 경로를 `Leaf_2`에게 전달하지 못해, `Leaf_2`는 `10.1.0.0/24`를 학습하지 못한다. 이를 해결하려면 **Route Reflector**를 사용한다.


<br>

## 테스트 구성도
<img width="2720" height="1530" alt="image" src="https://github.com/user-attachments/assets/a74175c6-decf-4f8a-b826-29e2bd6e4711" />

Spine, Leaf 스위치 각 2대를 iBGP(65000)로 구성하였다. `Leaf_1`에서는 `192.168.10.0/24`을 광고 하고 있다. 이 광고가 `Leaf_2`에게 전달되는지 확인할 것이다.


**사용 장비 : CISCO vNXOS(Spine_1, Spine_2, Leaf_1, Leaf_2)**


<br>

## 테스트 시나리오

> -  각 `Spine` 스위치에서 `192.168.10.0/24` 광고를 수신했는지 확인, 이를 `Leaf_2`에 전달하는지 확인.


<br>

## 테스트

### Spine_1 (AS65000)
<details>
   <summary></summary>
   
```java
interface Ethernet1/1
  no switchport
  ip address 10.1.1.1/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown

interface Ethernet1/2
  no switchport
  ip address 10.2.1.1/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown

interface loopback0
  ip address 10.0.0.1/32
  ip router ospf 1 area 0.0.0.0

router ospf 1
  router-id 10.0.0.1
router bgp 65000
  router-id 10.0.0.1
  neighbor 10.0.0.11
    remote-as 65000
    update-source loopback0
    address-family ipv4 unicast
  neighbor 10.0.0.12
    remote-as 65000
    update-source loopback0
    address-family ipv4 unicast
!
```

### Config 요약
ospf로 모든 스위치끼리 루프백과 인터페이스 ip를 광고하여 라우팅 정보를 교환하고 루프백끼리 통신이 가능하도록 설정 후, iBGP 피어링을 루프백으로 맺도록 하였다.

</details>

---

### Spine_2 Config (AS65000)
<details>
   <summary></summary>

```java
interface Ethernet1/1
  no switchport
  ip address 10.1.2.1/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown

interface Ethernet1/2
  no switchport
  ip address 10.2.2.1/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown

interface loopback0
  ip address 10.0.0.2/32
  ip router ospf 1 area 0.0.0.0
!
router ospf 1
  router-id 10.0.0.2
router bgp 65000
  router-id 10.0.0.2
  neighbor 10.0.0.11
    remote-as 65000
    update-source loopback0
    address-family ipv4 unicast
  neighbor 10.0.0.12
    remote-as 65000
    update-source loopback0
    address-family ipv4 unicast
```

### Config 요약
`Spine_1` 과 동일 

</details>

---

### Leaf_1 Config (AS65000)
<details>
   <summary></summary>
   
```java
interface Ethernet1/1
  no switchport
  ip address 10.1.1.0/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown

interface Ethernet1/2
  no switchport
  ip address 10.1.2.0/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown

interface loopback0
  ip address 10.0.0.11/32
  ip router ospf 1 area 0.0.0.0

interface loopback1
  ip address 192.168.10.1/24
icam monitor scale

router ospf 1
  router-id 10.0.0.11
router bgp 65000
  router-id 10.0.0.11
  address-family ipv4 unicast
    network 192.168.10.0/24
  neighbor 10.0.0.1
    remote-as 65000
    update-source loopback0
    address-family ipv4 unicast
  neighbor 10.0.0.2
    remote-as 65000
    update-source loopback0
    address-family ipv4 unicast
```

### Config 요약
`Spine`과 동일하게 ospf와 iBGP 세션을 맺은 후, 192.168.10.0/24을 광고한다.

</details>

---

### Leaf_2 (AS65000)
<details>
   <summary></summary>

```java
interface Ethernet1/1
  no switchport
  ip address 10.2.1.0/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown

interface Ethernet1/2
  no switchport
  ip address 10.2.2.0/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown
!
interface loopback0
  ip address 10.0.0.12/32
  ip router ospf 1 area 0.0.0.0

interface loopback1
  ip address 192.168.20.1/24

router ospf 1
  router-id 10.0.0.12
router bgp 65000
  router-id 10.0.0.12
  address-family ipv4 unicast
    network 192.168.20.0/24
  neighbor 10.0.0.1
    remote-as 65000
    update-source loopback0
    address-family ipv4 unicast
  neighbor 10.0.0.2
    remote-as 65000
    update-source loopback0
    address-family ipv4 unicast
```

## Config 요약
`Leaf_1`과 동일하게 ospf와 iBGP 세션을 맺은 후, 192.168.20.0/24을 광고한다.

</details>

---

<br>

## Leaf_1 -> Spine_1, Spine_2 광고 테이블 확인
```java
Spine_1# show ip bgp neighbors 10.0.0.1 routes 
Can't find neighbor 10.0.0.1 in VRF default
Spine_1# show ip bgp neighbors 10.0.0.11 routes 

Peer 10.0.0.11 routes for address family IPv4 Unicast:
BGP table version is 18, Local Router ID is 10.0.0.1
Status: s-suppressed, x-deleted, S-stale, d-dampened, h-history, *-valid, >-best
Path type: i-internal, e-external, c-confed, l-local, a-aggregate, r-redist, I-i
njected
Origin codes: i - IGP, e - EGP, ? - incomplete, | - multipath, & - backup, 2 - b
est2

   Network            Next Hop            Metric     LocPrf     Weight Path
*>i192.168.10.0/24    10.0.0.11                         100          0 i

------------------------------------------------------------------------------------------------------------------------------

Spine_2# show ip bgp neighbors 10.0.0.11 routes 

Peer 10.0.0.11 routes for address family IPv4 Unicast:
BGP table version is 13, Local Router ID is 10.0.0.2
Status: s-suppressed, x-deleted, S-stale, d-dampened, h-history, *-valid, >-best
Path type: i-internal, e-external, c-confed, l-local, a-aggregate, r-redist, I-i
njected
Origin codes: i - IGP, e - EGP, ? - incomplete, | - multipath, & - backup, 2 - b
est2

   Network            Next Hop            Metric     LocPrf     Weight Path
*>i192.168.10.0/24    10.0.0.11                         100          0 i
```

`Spine`에서 확인 결과 `10.0.0.11(Leaf_1)`에서 받은 `192.168.10.0/24` 광고를 받고있는 것을 확인할 수 있다.

<br>


## Spine -> Leaf_2로 광고를 전달하는지 확인

```java
Spine_1# show ip bgp neighbors 10.0.0.12 advertised-routes 

Peer 10.0.0.12 routes for address family IPv4 Unicast:
BGP table version is 18, Local Router ID is 10.0.0.1
Status: s-suppressed, x-deleted, S-stale, d-dampened, h-history, *-valid, >-best
Path type: i-internal, e-external, c-confed, l-local, a-aggregate, r-redist, I-i
njected
Origin codes: i - IGP, e - EGP, ? - incomplete, | - multipath, & - backup, 2 - b
est2

   Network            Next Hop            Metric     LocPrf     Weight Path


------------------------------------------------------------------------------------------------------------------------------

Spine_2# show ip bgp neighbors 10.0.0.12 advertised-routes 

Peer 10.0.0.12 routes for address family IPv4 Unicast:
BGP table version is 13, Local Router ID is 10.0.0.2
Status: s-suppressed, x-deleted, S-stale, d-dampened, h-history, *-valid, >-best
Path type: i-internal, e-external, c-confed, l-local, a-aggregate, r-redist, I-i
njected
Origin codes: i - IGP, e - EGP, ? - incomplete, | - multipath, & - backup, 2 - b
est2

   Network            Next Hop            Metric     LocPrf     Weight Path

```

`Spine`에서 확인 결과 `Leaf_1`에게 광고 받은 `192.168.10.0/24`에 대해서 다른 이웃인 `Leaf_2`에게 다시 광고를 하지 않고 있는 것을 확인 할 수 있다. `Spine`과 `Leaf`는 모두 iBGP로 구성되어있기 때문에 **iBGP Split Horizon** 규칙에 따라서 `Spine`은 `Leaf_1`에게 받은 광고를 `Leaf_2`에게 전달하지 않는다.

<br>


## Route Reflector

## 개요

이전에서 iBGP는 같은 AS 내에서 광고를 전달할 때 `AS_PATH`가 변하지 않아 AS 번호로 루프를 감지할 수 없고, 그렇게 때문에 iBGP에게 받은 광고를 다른 iBGP 이웃에게 광고하지 않는 **Split Horizon** 규칙을 적용하여 루프를 차단하는 것을 확인하였다. 하지만 이 규칙이 적용되면 특정 라우터는 일부 피어의 프리픽스 정보를 가지지 못한다. 이를 해결하기 위해서 `AS_PATH`가 변하지 않는 iBGP 내에서 광고를 전달할 때 별도의 식별자를 붙여서 전달하는 **Route Reflector**를 사용한다.


### 역할 구분 
| 역할 | 대상 | 설명 |
|---|---|---|
| **Route Reflector (RR)** | `Spine` | iBGP로 전달 받은 광고를 다른 iBGP 피어에게 반사(reflect)해 주는 라우터. Split Horizon의 예외를 허용하며, RR 관련 설정은 이 장비에만 들어간다. |
| **Client** | `Leaf_1`, `Leaf_2` | RR과만 iBGP 세션을 맺는 라우터. 자신이 Client인지 알 필요 없이 일반 iBGP 피어처럼 동작하며, 다른 Client와 직접 피어링하지 않아도 RR을 통해 경로를 학습한다. |
| **Non-Client** | (해당 없음) | RR의 클라이언트로 지정되지 않은 일반 iBGP 피어. Non-client로부터 받은 광고는 Client에게는 반사하지만, 다른 Non-client에게는 반사하지 않는다. |

**Client와 Non-Client는 Reflector에서 BGP neighbor에게 설정을 하는것이다. Client에서는 별도의 설정이 필요없다.**

### RR (Route Reflector) 동작
- Client가 RR에게 자신의 프리픽스를 광고.
- RR이 광고를 수신하고 반사할 때, `ORIGINATOR_ID`(최초 광고 송신 이웃의 Router-ID)와 `CLUSTER_LIST`(반사하는 RR 자신의 Cluster ID, 기본값: Router-ID)를 기록한다. (`CLUSTER_LIST`는 eBGP `AS_PATH`처럼 반사하며 지나온 모든 RR의 Cluster ID를 누적 기록)
- RR은 기록을 마친 후 `route-reflector-client`로 설정된 이웃, Non-client(일반 iBGP 이웃), eBGP 피어 모두에게 광고를 전달한다. (IGP 등 별도 라우팅이 없어 Next-Hop 도달성이 없다면 RR에서 `next-hop-self all` 설정 필요)
- Client가 광고를 수신했을 때, `ORIGINATOR_ID`가 자신의 Router-ID와 같다면 광고를 폐기한다. (RR 또한 광고를 받았을 때 `CLUSTER_LIST`에 자신의 Cluster ID가 이미 기록되어 있다면 폐기함)


<br>

## 테스트 구성도.

<img width="2720" height="1530" alt="image" src="https://github.com/user-attachments/assets/7331a5e5-080c-4ded-86c4-8b59a8c84bd5" />


**사용 장비 : CISCO vNXOS(Spine_1, Spine_2, Leaf_1, Leaf_2)**


<br>

## 테스트 시나리오

> -  `Leaf_2`스위치에서 `192.168.20.0/24`를 광고하고 `Leaf_1`에서 이 광고가 수렴되는지 확인


<br>

## 테스트

### Spine_1 (AS65000)
<details>
   <summary></summary>
   
```java
interface Ethernet1/1
  no switchport
  ip address 10.1.1.1/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown

interface Ethernet1/2
  no switchport
  ip address 10.2.1.1/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown

interface loopback0
  ip address 10.0.0.1/32
  ip router ospf 1 area 0.0.0.0

router ospf 1
  router-id 10.0.0.1
router bgp 65000
  router-id 10.0.0.1
  neighbor 10.0.0.11
    remote-as 65000
    update-source loopback0
    address-family ipv4 unicast
      route-reflector-client
  neighbor 10.0.0.12
    remote-as 65000
    update-source loopback0
    address-family ipv4 unicast
      route-reflector-client
!
```

### Config 요약
기존 iBGP만 맺어놓은 상태에서 각 iBGP 피어인 `Leaf_1`과 `Leaf_2`를 Client로 지정해주었다.


</details>

---

### Spine_2 Config (AS65000)
<details>
   <summary></summary>

```java
interface Ethernet1/1
  no switchport
  ip address 10.1.2.1/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown

interface Ethernet1/2
  no switchport
  ip address 10.2.2.1/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown

interface loopback0
  ip address 10.0.0.2/32
  ip router ospf 1 area 0.0.0.0
!
router ospf 1
  router-id 10.0.0.2
router bgp 65000
  router-id 10.0.0.2
  neighbor 10.0.0.11
    remote-as 65000
    update-source loopback0
    address-family ipv4 unicast
      route-reflector-client
  neighbor 10.0.0.12
    remote-as 65000
    update-source loopback0
    address-family ipv4 unicast
      route-reflector-client

```

### Config 요약
동일하게 각 iBGP 피어인 `Leaf_1`과 `Leaf_2`를 Client로 지정해주었다.

</details>

---


## Spine에서 광고 테이블 확인 및 Leaf_1 라우팅 테이블 확인 
```java
Spine_1# show ip bgp neighbors 10.0.0.11 advertised-routes 

Peer 10.0.0.11 routes for address family IPv4 Unicast:
BGP table version is 39, Local Router ID is 10.0.0.1
Status: s-suppressed, x-deleted, S-stale, d-dampened, h-history, *-valid, >-best
Path type: i-internal, e-external, c-confed, l-local, a-aggregate, r-redist, I-i
njected
Origin codes: i - IGP, e - EGP, ? - incomplete, | - multipath, & - backup, 2 - b
est2

   Network            Next Hop            Metric     LocPrf     Weight Path
*>i192.168.20.0/24    10.0.0.12                         100          0 i

--------------------------------------------------------------------------------------------------------------------------

Spine_2# show ip bgp nei 10.0.0.11 advertised-routes 

Peer 10.0.0.11 routes for address family IPv4 Unicast:
BGP table version is 43, Local Router ID is 10.0.0.2
Status: s-suppressed, x-deleted, S-stale, d-dampened, h-history, *-valid, >-best
Path type: i-internal, e-external, c-confed, l-local, a-aggregate, r-redist, I-i
njected
Origin codes: i - IGP, e - EGP, ? - incomplete, | - multipath, & - backup, 2 - b
est2

   Network            Next Hop            Metric     LocPrf     Weight Path
*>i192.168.20.0/24    10.0.0.12                         100          0 i

-------------------------------------------------------------------------------------------------------------------------

Leaf_1# show ip route 192.168.20.0/24
IP Route Table for VRF "default"
'*' denotes best ucast next-hop
'**' denotes best mcast next-hop
'[x/y]' denotes [preference/metric]
'%<string>' in via output denotes VRF <string>

192.168.20.0/24, ubest/mbest: 1/0
    *via 10.0.0.12, [200/0], 08:10:10, bgp-65000, internal, tag 65000

```

`Spine_1`과 `Spine_2`에서 `Leaf_1`에게 보내는 광고 확인 결과 `Leaf_2`의 `192.168.20.0/24` 프리픽스를 광고하고 있으며, `Leaf_1`에서도 `192.168.20.0/24`에 대한 Next-hop을 `10.0.0.12(Leaf_2)`로 기록되어 있다.




