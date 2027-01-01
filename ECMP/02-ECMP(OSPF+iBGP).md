>  # 1. ECMP(OSPF + iBGP)

## 개요
ECMP는 특정 목적지로 가는 경로가 다수일 때, **경로 비용이 동일한 경로를 모두 라우팅 테이블에 등록하여 세션 단위로 부하분산 처리**를 하는 기술이다.

`OSPF`와 `iBGP`를 분리한 **Spine-Leaf** 구조에서 실제 ECMP 부하분산은 주로 **OSPF 계층**에서 동작한다. Route Reflector는 기본적으로 경로 반사 시 `next-hop`을 변경하지 않기 때문에, 서비스 대역(iBGP)은 라우팅 테이블에 상대 Leaf의 `Loopback0`을 가리키는 **단일 경로**로 표시된다. 대신 해당 `Loopback0`까지 도달하는 **OSPF 경로들이 동일 비용으로 다수 등록**되고, 트래픽 전송 시 **재귀 조회**를 거쳐 동일 비용으로 연결된 `Spine`들로 분산된다.

이를 통해 대역폭을 효율적으로 활용하고 빠른 경로 이중화를 구현할 수 있다. 단일 경로 환경에서는 장애 감지 후 경로를 재계산하여 반영하는 시간이 필요하지만, ECMP 환경에서는 이미 여러 정상 경로가 FIB에 활성화되어 있어 **특정 Spine 또는 링크 장애 시 살아 있는 경로로 빠르게 우회**된다. 상대 Leaf의 `Loopback0` 도달성과 다른 Spine의 경로 정보가 유지되는 동안에는 iBGP 경로 재수렴을 기다리지 않고도 통신이 지속된다.



### OSPF+iBGP ECMP 동작 방식

#### 1. OSPF 언더레이 네트워크 구성
* 각 `Leaf`와 `Spine`의 인터페이스와 loopback 중 **ospf area 0** 에 포함시킨 인터페이스들 끼리 **LSA**를 공유해 이웃 및 인접한 장비와 동일한 **LSDB** 지도를 만든다.
* 이 과정에서 하나의 장비는 다른 모든 장비의 인터페이스 IP와 loopback ip에 대한 라우팅 정보를 가지게 된다.

#### 2. iBGP 세션 수립 및 서비스 경로 광고
* 각 `Leaf` 스위치는 상단의 `Spine` 스위치 3대와 세션을 수립하고 자신의 서비스 프리픽스를 모든 `Spine`에게 광고한다.
* `Spine`은 각 `Leaf` 스위치를 **route-reflector-client**로 설정하여 광고를 전달한다.
* 상대 `Leaf` 스위치의 서비스 프리픽스 광고를 3개의 `Spine`에게 전달받는다.

#### 3. OSPF, iBGP 경로 비교
* 3개의 `Spine`으로부터 전달받은 상대 Leaf의 서비스 프리픽스 사본 3개는 경로 속성과 **next-hop(상대 Leaf의 Loopback0 IP)**이 동일하므로, Tie-Breaker를 거쳐 best path 1개만 선출한다. (나머지 2개 사본은 RR 장애 대비용으로 BGP 테이블에 유지)
* 트래픽을 분산할 물리 경로의 비용은 iBGP가 아니라 OSPF에서 비교한다. 완성된 LSDB를 기반으로 상대 `Leaf`의 Loopback0까지 가는 3개 `Spine` 경유 경로 비용을 계산한다.
* 3개 `Spine`을 거치는 경로의 OSPF 누적 비용이 모두 동일하므로, 3개의 경로가 ECMP 후보가 된다.

#### 4. maximum-paths 확인
* OSPF 설정의 maximum-paths N 값을 확인해 결정한다.
* 설정된 maximum-paths N 값 이내에서 동일 비용 경로를 그룹으로 묶는다 (3이면 최대 3개 경로까지).

#### 5. RIB, FIB 등록 (재귀 조회)
* 상대 Leaf의 서비스 프리픽스는 iBGP **best path**를 통해 논리적 next-hop(상대 Leaf의 Loopback0 IP) 단일 경로로 RIB에 등록된다. 동시에 해당 Loopback0 목적지는 4번에서 선정된 OSPF 3개 `Spine` 물리 경로가 동시 등록된다.
* 패킷을 내보낼 때 물리 출구를 선택하기 위해서, 서비스 프리픽스의 **next-hop**인 상대 Leaf의 Loopback0 IP를  RIB에서 조회하여 직결된 물리 인터페이스와 next-hop 3개를 확인한다.
* 재귀 조회 결과가 반영되어, 실제 패킷 처리를 담당하는 FIB 구성단계에서 서비스 프리픽스의 출구로 3개 `Spine` 물리 **next-hop**이 ECMP 그룹으로 함께 등록된다.

#### 6. 해시기반 세션 단위 부하분산
* 실제 트래픽이 유입되면 라우터/스위치는 패킷 헤더(출발지/목적지 IP, 포트, 프로토콜 등)를 해시 알고리즘으로 계산해 특정 next-hop에 매핑한다.  (eBGP와 동일하게 TCP 5-tuple로 처리)
* 패킷의 순서가 섞이는 문제를 방지하기 위해서 동일한 세션은 동일한 경로로 보내는 세션 단위 처리를 한다.

#### 7. 장애 감지 및 경로 제외
* 특정 경로에 장애가 발생한다면, 해당 **next-hop**만 기존 RIB에서 경로 삭제 후 FIB도 갱신이 이루어진다.
* 장애로 인해 이웃과 통신이 끊겼더라도 중간 장비의 장애나 상대 장비의 문제 등으로 로컬 인터페이스가 up 상태로 유지되는 경우, **OSPF Dead Interval(기본 40초, Hello 10초)** 만료까지 대기 했다가 다시 최단거리를 계산하고 RIB, FIB를 갱신 후 나머지 정상 경로로 트래픽을 포워딩한다.
* 케이블이나 포트의 문제로 링크가 다운되었을 때는 eBGP의 링크 다운 케이스와 유사하게 **OSPF Dead Interval** 없이 바로 최단거리 계산 후 다른 경로로 이어서 포워딩을 시작한다.
* 직결된 물리 링크가 끊겨도 iBGP 세션은 해당 Loopback 과 통신할 수 있는 우회 경로가 있다면 세션은 유지된다.

<br>

## 테스트 

### 테스트 구성도 

<img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/215d3818-e0f4-4b55-88ea-12068036fd84" />



<details>
   <summary>랩 구성</summary>
 <img width="832" height="535" alt="image" src="https://github.com/user-attachments/assets/2b9d2f44-a8c7-4886-b99f-ab933f878f51" />

</details>


eBGP로 `Spine` 3대와 `Leaf` 2대 Full Mesh 구조로 구성하였다. `Leaf_1`에 위치한 클라이언트는 `Leaf_2`에 위치한 웹서버로 통신할 수 있는 경로를 3개로 구성했다. 

<br>

### 테스트 시나리오
> * ECMP 구성 후 `Client(172.20.10.0/24)`에서 WerServer(172.20.20.0/24)로 CURL요청 후 트래픽 분산 확인
> * 해싱으로 선택되어 트래픽이 흐르는 포트에 장애를 발생 시켜 다른 경로로 우회하는지 확인

<br>

### 장비 Config

#### Spine_1 (AS65000)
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
  ip address 1.1.1.1/32
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0


router ospf 1
  router-id 1.1.1.1
router bgp 65000
  router-id 1.1.1.1
  timers bgp 5 15
  address-family ipv4 unicast
  neighbor 10.10.10.10
    remote-as 65000
    update-source loopback0
    address-family ipv4 unicast
      route-reflector-client
  neighbor 20.20.20.20
    remote-as 65000
    update-source loopback0
    address-family ipv4 unicast
      route-reflector-client
```
</details>

---

#### Spine_2 Config (AS65000)
<details>
   <summary></summary>

```java
interface Ethernet1/1
  no switchport
  ip address 10.1.3.0/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown

interface Ethernet1/2
  no switchport
  ip address 10.1.4.0/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown
  
interface loopback0
  ip address 2.2.2.2/32
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0

router ospf 1
  router-id 2.2.2.2
router bgp 65000
  router-id 2.2.2.2
  timers bgp 5 15
  address-family ipv4 unicast
  neighbor 10.10.10.10
    remote-as 65000
    update-source loopback0
    address-family ipv4 unicast
      route-reflector-client
  neighbor 20.20.20.20
    remote-as 65000
    update-source loopback0
    address-family ipv4 unicast
      route-reflector-client
```

</details>

---

#### Spine_3 Config (AS65000)
<details>
   <summary></summary>

```java
interface Ethernet1/1
  no switchport
  ip address 10.1.5.0/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown

interface Ethernet1/2
  no switchport
  ip address 10.1.6.0/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown

interface loopback0
  ip address 3.3.3.3/32
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0

router ospf 1
  router-id 3.3.3.3
router bgp 65000
  router-id 3.3.3.3
  timers bgp 5 15
  address-family ipv4 unicast
  neighbor 10.10.10.10
    remote-as 65000
    update-source loopback0
    address-family ipv4 unicast
      route-reflector-client
  neighbor 20.20.20.20
    remote-as 65000
    address-family ipv4 unicast
      route-reflector-client
```
</details>

---

#### Leaf_1 Config (AS65001)
<details>
   <summary></summary>
   
```java
vlan 1,10

interface Vlan10
  no shutdown
  ip address 172.20.10.254/24

interface Ethernet1/1
  no switchport
  ip address 10.1.1.1/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown

interface Ethernet1/2
  no switchport
  ip address 10.1.3.1/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown

interface Ethernet1/3
  no switchport
  ip address 10.1.5.1/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown

interface Ethernet1/4
  switchport access vlan 10

interface Ethernet1/5
  switchport access vlan 10

router ospf 1
  router-id 10.10.10.10
  maximum-paths 3
router bgp 65000
  router-id 10.10.10.10
  timers bgp 5 15
  address-family ipv4 unicast
    network 172.20.10.0/24
    maximum-paths ibgp 3
  neighbor 1.1.1.1
    remote-as 65000
    update-source loopback0
    address-family ipv4 unicast
  neighbor 2.2.2.2
    remote-as 65000
    update-source loopback0
    address-family ipv4 unicast
  neighbor 3.3.3.3
    remote-as 65000
    update-source loopback0
    address-family ipv4 unicast
```
</details>

---

#### Leaf_2 (AS65002)
<details>
   <summary></summary>

```java
vlan 1,20

interface Vlan20
  no shutdown
  ip address 172.20.20.254/24

interface Ethernet1/1
  no switchport
  ip address 10.1.2.1/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown

interface Ethernet1/2
  no switchport
  ip address 10.1.4.1/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown

interface Ethernet1/3
  no switchport
  ip address 10.1.6.1/31
  ip ospf network point-to-point
  ip router ospf 1 area 0.0.0.0
  no shutdown

interface Ethernet1/4
  switchport access vlan 20

interface Ethernet1/5
  switchport access vlan 20

!
router ospf 1
  router-id 20.20.20.20
  maximum-paths 3
router bgp 65000
  router-id 20.20.20.20
  timers bgp 5 15
  address-family ipv4 unicast
    network 172.20.20.0/24
    maximum-paths ibgp 3
  neighbor 1.1.1.1
    remote-as 65000
    update-source loopback0
    address-family ipv4 unicast
  neighbor 2.2.2.2
    remote-as 65000
    update-source loopback0
    address-family ipv4 unicast
  neighbor 3.3.3.3
    remote-as 65000
    update-source loopback0
    address-family ipv4 unicast

```
</details>

---

<br>

### 스위치 LSDB 확인

#### Spine_1
<details>
   <summary></summary>
   
```java
Spine_1# show ip ospf database 
        OSPF Router with ID (1.1.1.1) (Process ID 1 VRF default)

                Router Link States (Area 0.0.0.0)

Link ID         ADV Router      Age        Seq#       Checksum Link Count
1.1.1.1         1.1.1.1         387        0x8000009b 0xdd48   5   
2.2.2.2         2.2.2.2         668        0x80000099 0x61b2   5   
3.3.3.3         3.3.3.3         649        0x80000096 0xe61c   5   
10.10.10.10     10.10.10.10     399        0x8000009b 0x8601   7   
20.20.20.20     20.20.20.20     399        0x80000098 0xa467   7   
```
</details>

---

#### Spine_2
<details>
   <summary></summary>
   
```java
Spine_2# show ip ospf database 
        OSPF Router with ID (2.2.2.2) (Process ID 1 VRF default)

                Router Link States (Area 0.0.0.0)

Link ID         ADV Router      Age        Seq#       Checksum Link Count
1.1.1.1         1.1.1.1         583        0x8000009b 0xdd48   5   
2.2.2.2         2.2.2.2         861        0x80000099 0x61b2   5   
3.3.3.3         3.3.3.3         843        0x80000096 0xe61c   5   
10.10.10.10     10.10.10.10     593        0x8000009b 0x8601   7   
20.20.20.20     20.20.20.20     594        0x80000098 0xa467   7 
```
</details>

---

#### Spine_3
<details>
   <summary></summary>
   
```java
Spine_3# show ip ospf database 
        OSPF Router with ID (3.3.3.3) (Process ID 1 VRF default)

                Router Link States (Area 0.0.0.0)

Link ID         ADV Router      Age        Seq#       Checksum Link Count
1.1.1.1         1.1.1.1         601        0x8000009b 0xdd48   5   
2.2.2.2         2.2.2.2         881        0x80000099 0x61b2   5   
3.3.3.3         3.3.3.3         860        0x80000096 0xe61c   5   
10.10.10.10     10.10.10.10     611        0x8000009b 0x8601   7   
20.20.20.20     20.20.20.20     612        0x80000098 0xa467   7   
```
</details>

---

#### Leaf_1
<details>
   <summary></summary>
   
```java
Leaf_1# show ip ospf database 
        OSPF Router with ID (10.10.10.10) (Process ID 1 VRF default)

                Router Link States (Area 0.0.0.0)

Link ID         ADV Router      Age        Seq#       Checksum Link Count
1.1.1.1         1.1.1.1         613        0x8000009b 0xdd48   5   
2.2.2.2         2.2.2.2         892        0x80000099 0x61b2   5   
3.3.3.3         3.3.3.3         873        0x80000096 0xe61c   5   
10.10.10.10     10.10.10.10     623        0x8000009b 0x8601   7   
20.20.20.20     20.20.20.20     626        0x80000098 0xa467   7   
```
</details>

---

#### Leaf_2
<details>
   <summary></summary>
   
```java
Leaf_2# show ip ospf database 
        OSPF Router with ID (20.20.20.20) (Process ID 1 VRF default)

                Router Link States (Area 0.0.0.0)

Link ID         ADV Router      Age        Seq#       Checksum Link Count
1.1.1.1         1.1.1.1         624        0x8000009b 0xdd48   5   
2.2.2.2         2.2.2.2         903        0x80000099 0x61b2   5   
3.3.3.3         3.3.3.3         884        0x80000096 0xe61c   5   
10.10.10.10     10.10.10.10     636        0x8000009b 0x8601   7   
20.20.20.20     20.20.20.20     634        0x80000098 0xa467   7  
```
</details>


**LSDB** 확인 결과, **Area 0.0.0.0** 내 `Spine(1.1.1.1, 2.2.2.2, 3.3.3.3)`과 `Leaf(10.10.10.10, 20.20.20.20)`의 **Type-1 Router-LSA** 5개가 모두 등록되어 있는 것을 확인할 수 있다. 이때 각 **Router-LSA**의 **Link Count**가 `Spine`은 5, `Leaf`는 7로 표시되는데, 이는 IP가 할당된 P2P 링크 1개가 하나의 **Router-LSA** 내부에 2개의 링크 항목(**Link Type 1: Point-to-Point 이웃 연결 정보 + Link Type 3: Stub Network 링크 IP 대역 정보**)으로 나누어 기록되기 때문이다. 여기에 Loopback0(/32)이 Stub Network 1개 항목으로 추가되므로, Spine은 2(Leaf 연결 링크) × 2 + 1(Loopback0) = 5, Leaf는 3(Spine 연결 링크) × 2 + 1(Loopback0) = 7로 계산된다.

<br>

### 스위치 라우팅 테이블 확인 

#### Spine_1
<details>
   <summary></summary>
   
```java
Spine_1# show ip route ospf-1 
IP Route Table for VRF "default"
'*' denotes best ucast next-hop
'**' denotes best mcast next-hop
'[x/y]' denotes [preference/metric]
'%<string>' in via output denotes VRF <string>

2.2.2.2/32, ubest/mbest: 2/0
    *via 10.1.1.1, Eth1/1, [110/81], 21:30:20, ospf-1, intra
    *via 10.1.2.1, Eth1/2, [110/81], 21:30:23, ospf-1, intra
3.3.3.3/32, ubest/mbest: 2/0
    *via 10.1.1.1, Eth1/1, [110/81], 02:03:56, ospf-1, intra
    *via 10.1.2.1, Eth1/2, [110/81], 02:03:53, ospf-1, intra
10.1.3.0/31, ubest/mbest: 1/0
    *via 10.1.1.1, Eth1/1, [110/80], 21:30:20, ospf-1, intra
10.1.4.0/31, ubest/mbest: 1/0
    *via 10.1.2.1, Eth1/2, [110/80], 21:30:23, ospf-1, intra
10.1.5.0/31, ubest/mbest: 1/0
    *via 10.1.1.1, Eth1/1, [110/80], 21:30:20, ospf-1, intra
10.1.6.0/31, ubest/mbest: 1/0
    *via 10.1.2.1, Eth1/2, [110/80], 21:30:23, ospf-1, intra
10.10.10.10/32, ubest/mbest: 1/0
    *via 10.1.1.1, Eth1/1, [110/41], 21:30:20, ospf-1, intra
20.20.20.20/32, ubest/mbest: 1/0
    *via 10.1.2.1, Eth1/2, [110/41], 21:30:23, ospf-1, intra
```
</details>

---

#### Spine_2
<details>
   <summary></summary>
   
```java
Spine_2# show ip route ospf-1 
IP Route Table for VRF "default"
'*' denotes best ucast next-hop
'**' denotes best mcast next-hop
'[x/y]' denotes [preference/metric]
'%<string>' in via output denotes VRF <string>

1.1.1.1/32, ubest/mbest: 2/0
    *via 10.1.3.1, Eth1/1, [110/81], 21:30:46, ospf-1, intra
    *via 10.1.4.1, Eth1/2, [110/81], 21:30:49, ospf-1, intra
3.3.3.3/32, ubest/mbest: 2/0
    *via 10.1.3.1, Eth1/1, [110/81], 02:04:22, ospf-1, intra
    *via 10.1.4.1, Eth1/2, [110/81], 02:04:20, ospf-1, intra
10.1.1.0/31, ubest/mbest: 1/0
    *via 10.1.3.1, Eth1/1, [110/80], 1d02h, ospf-1, intra
10.1.2.0/31, ubest/mbest: 1/0
    *via 10.1.4.1, Eth1/2, [110/80], 1d02h, ospf-1, intra
10.1.5.0/31, ubest/mbest: 1/0
    *via 10.1.3.1, Eth1/1, [110/80], 1d02h, ospf-1, intra
10.1.6.0/31, ubest/mbest: 1/0
    *via 10.1.4.1, Eth1/2, [110/80], 1d02h, ospf-1, intra
10.10.10.10/32, ubest/mbest: 1/0
    *via 10.1.3.1, Eth1/1, [110/41], 1d02h, ospf-1, intra
20.20.20.20/32, ubest/mbest: 1/0
    *via 10.1.4.1, Eth1/2, [110/41], 1d02h, ospf-1, intra
```
</details>

---

#### Spine_3
<details>
   <summary></summary>
   
```java
Spine_3# show ip route ospf-1 
IP Route Table for VRF "default"
'*' denotes best ucast next-hop
'**' denotes best mcast next-hop
'[x/y]' denotes [preference/metric]
'%<string>' in via output denotes VRF <string>

1.1.1.1/32, ubest/mbest: 2/0
    *via 10.1.5.1, Eth1/1, [110/81], 02:04:37, ospf-1, intra
    *via 10.1.6.1, Eth1/2, [110/81], 02:04:35, ospf-1, intra
2.2.2.2/32, ubest/mbest: 2/0
    *via 10.1.5.1, Eth1/1, [110/81], 02:04:37, ospf-1, intra
    *via 10.1.6.1, Eth1/2, [110/81], 02:04:35, ospf-1, intra
10.1.1.0/31, ubest/mbest: 1/0
    *via 10.1.5.1, Eth1/1, [110/80], 02:04:37, ospf-1, intra
10.1.2.0/31, ubest/mbest: 1/0
    *via 10.1.6.1, Eth1/2, [110/80], 02:04:35, ospf-1, intra
10.1.3.0/31, ubest/mbest: 1/0
    *via 10.1.5.1, Eth1/1, [110/80], 02:04:37, ospf-1, intra
10.1.4.0/31, ubest/mbest: 1/0
    *via 10.1.6.1, Eth1/2, [110/80], 02:04:35, ospf-1, intra
10.10.10.10/32, ubest/mbest: 1/0
    *via 10.1.5.1, Eth1/1, [110/41], 02:04:37, ospf-1, intra
20.20.20.20/32, ubest/mbest: 1/0
    *via 10.1.6.1, Eth1/2, [110/41], 02:04:35, ospf-1, intra
```
</details>

---

#### Leaf_1
<details>
   <summary></summary>
   
```java
Leaf_1# show ip route ospf-1 
IP Route Table for VRF "default"
'*' denotes best ucast next-hop
'**' denotes best mcast next-hop
'[x/y]' denotes [preference/metric]
'%<string>' in via output denotes VRF <string>

1.1.1.1/32, ubest/mbest: 1/0
    *via 10.1.1.0, Eth1/1, [110/41], 21:31:19, ospf-1, intra
2.2.2.2/32, ubest/mbest: 1/0
    *via 10.1.3.0, Eth1/2, [110/41], 1d02h, ospf-1, intra
3.3.3.3/32, ubest/mbest: 1/0
    *via 10.1.5.0, Eth1/3, [110/41], 02:04:55, ospf-1, intra
10.1.2.0/31, ubest/mbest: 1/0
    *via 10.1.1.0, Eth1/1, [110/80], 21:31:19, ospf-1, intra
10.1.4.0/31, ubest/mbest: 1/0
    *via 10.1.3.0, Eth1/2, [110/80], 1d02h, ospf-1, intra
10.1.6.0/31, ubest/mbest: 1/0
    *via 10.1.5.0, Eth1/3, [110/80], 02:04:55, ospf-1, intra
20.20.20.20/32, ubest/mbest: 3/0
    *via 10.1.1.0, Eth1/1, [110/81], 21:31:19, ospf-1, intra
    *via 10.1.3.0, Eth1/2, [110/81], 1d02h, ospf-1, intra
    *via 10.1.5.0, Eth1/3, [110/81], 02:04:52, ospf-1, intra
```
</details>

---

#### Leaf_2
<details>
   <summary></summary>
   
```java
Leaf_2# show ip route ospf-1 
IP Route Table for VRF "default"
'*' denotes best ucast next-hop
'**' denotes best mcast next-hop
'[x/y]' denotes [preference/metric]
'%<string>' in via output denotes VRF <string>

1.1.1.1/32, ubest/mbest: 1/0
    *via 10.1.2.0, Eth1/1, [110/41], 21:31:42, ospf-1, intra
2.2.2.2/32, ubest/mbest: 1/0
    *via 10.1.4.0, Eth1/2, [110/41], 1d02h, ospf-1, intra
3.3.3.3/32, ubest/mbest: 1/0
    *via 10.1.6.0, Eth1/3, [110/41], 02:05:13, ospf-1, intra
10.1.1.0/31, ubest/mbest: 1/0
    *via 10.1.2.0, Eth1/1, [110/80], 21:31:42, ospf-1, intra
10.1.3.0/31, ubest/mbest: 1/0
    *via 10.1.4.0, Eth1/2, [110/80], 1d02h, ospf-1, intra
10.1.5.0/31, ubest/mbest: 1/0
    *via 10.1.6.0, Eth1/3, [110/80], 02:05:13, ospf-1, intra
10.10.10.10/32, ubest/mbest: 3/0
    *via 10.1.2.0, Eth1/1, [110/81], 21:31:39, ospf-1, intra
    *via 10.1.4.0, Eth1/2, [110/81], 1d02h, ospf-1, intra
    *via 10.1.6.0, Eth1/3, [110/81], 02:05:13, ospf-1, intra
```
</details>

5대 장비의 라우팅 테이블 확인 결과, `Leaf_1`과 `Leaf_2`에서는 상대 `Leaf`의 Loopback0으로 향하는 3개 `Spine` 경유 경로가 모두 동일 비용으로 계산되어 **3/0 ECMP** 경로로 대칭 등록되어 있다. 반면 `Spine_1`~`Spine_3`에서는 양쪽 `Leaf`의 Loopback0이 직결 단일 경로로 등록되어, Leaf 간 통신 구간에 3개의 경로로 분산 구조가 형성된 것을 확인할 수 있다. 이후 iBGP 서비스 대역(172.20.x.0/24)은 상대 `Leaf`의 Loopback0을 next-hop으로 삼아 재귀 조회를 수행하므로, 여기에서 확보된 3/0 동일 비용 경로가 실제 3경로 ECMP 부하 분산의 기반이 된다.

<br>


### ECMP 부하분산 테스트 

#### 테스트 방식 
ECMP 부하분산 테스트는 클라이언트 역할인 `172.20.10.10`과 `172.20.10.20`가 웹 서버인 `172.20.20.10`과 `172.20.20.20`에 Curl을 요청하는 방식으로 테스트 한다.

#### 클라이언트 요청 명령어
```c
while true; do seq 1 5 | xargs -I {} -P 5 bash -c 'echo "[$(date +%H:%M:%S)] [{}] $(curl -sS -o /dev/null -H "Expect:" --max-time 10 -w "코드:%{http_code} | 시간:%{time_total}s" -X POST --data-binary @dummy100k.bin "http://172.20.20.10/" 2>&1)"'; sleep 1; done
```
매 턴마다 서로 다른 출발지 포트(Source Port)를 가진 **TCP 80** curl 프로세스 5개를 동시에 띄워서 웹 서버에 요청한다. 이 세션이 끝난 후 1초 대기했다가 다음 턴에 새로운 프로세스 5개를 생성하여 요청한다.

#### 실행 후 트래픽 처리
```
Leaf_1# show interface ethernet 1/1-3 counters brief 

-------------------------------------------------------------------------------
Interface         Input Rate (avg)    Output Rate (avg)   
                  ------------------  ------------------  
                  Rate     Total      Rate     Total        Rate averaging
                  MB/s     Frames     MB/s     Frames       interval (seconds)
-------------------------------------------------------------------------------
Eth1/1            0        11         0        37           30      
                  0        24         0        52           300     
Eth1/2            0        0          0        0            30      
                  0        0          0        0            300     
Eth1/3            0        12         0        0            30      
                  0        23         0        0            300  

Leaf_2# show interface ethernet 1/1-3 counters brief 

-------------------------------------------------------------------------------
Interface         Input Rate (avg)    Output Rate (avg)   
                  ------------------  ------------------  
                  Rate     Total      Rate     Total        Rate averaging
                  MB/s     Frames     MB/s     Frames       interval (seconds)
-------------------------------------------------------------------------------
Eth1/1            0        67         0        23           30      
                  0        4          0        26           300     
Eth1/2            0        0          0        0            30      
                  0        0          0        0            300     
Eth1/3            0        0          0        34           30      
                  0        0          0        25           300    
```

`Leaf_1`에서 각 `Spine`과 연결된 인터페이스의 송신 패킷을 확인해 보면, 클라이언트 대역(172.20.10.0/24)에서 발생한 서로 다른 TCP 요청들이 모두 `eth1/1`으로 전송되고 있음을 확인할 수 있다. 이는 출발지 클라이언트와 목적지 서버가 서로 다르더라도 각 세션의 **TCP 5-tuple 해시값**이 3개 ECMP 경로 버킷으로 매핑되는 과정에서 동일한 출구 인터페이스로 선택되었기 때문이다. 











