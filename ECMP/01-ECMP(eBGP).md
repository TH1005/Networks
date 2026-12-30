>  # 1. ECMP(eBGP)

## 개요

ECMP는 특정 목적지로 가는 경로가 다수일 때, **경로비용이 동일한 경로를 모두 라우팅 테이블에 등록하여 세션 단위로 부하분산 처리**를 하는 기술이다. 

이를 통해 네트워크 대역폭을 효율적으로 활용하며, 동시에 빠른 경로 이중화가 가능하다. 단일 경로 사용 시에는 장애 감지 후 백업 경로를 재계산하여 라우팅 테이블에 등록하는 과정이 필요하지만, **ECMP는 이미 여러 정상 경로가 포워딩 테이블에 활성화되어 있어 장애 경로만 제외하면 즉시 트래픽이 우회**되기 때문이다. 한편, 경로 비용이 다른 나머지 경로들은 실제 포워딩에 사용되지 않고 BGP 테이블에만 백업 경로로 대기하다가, 기존 최적 경로가 모두 유실될 경우 라우팅 테이블에 등록되어 트래픽을 처리한다.


### ECMP 경로비용 비교 속성

| 순서 | BGP 속성 | ECMP 성립 조건 | 비고 |
| :--- | :--- | :--- | :--- |
| 1 | **Weight** | 동일해야 함 | Cisco/NX-OS 로컬 속성 (기본값: `0`) |
| 2 | **Local Preference** | 동일해야 함 | AS 내부 우선순위 속성 (기본값: `100`) |
| 3 | **Locally Originated** | 동일해야 함 | 모두 외부에서 학습했거나, 모두 로컬에서 생성됨 |
| 4 | **AS_PATH** | 길이(Length)가 동일해야 함 | 기본 설정에서는 지나온 AS 번호까지 같아야 하며, 서로 다른 AS 번호를 허용하려면 `bestpath as-path multipath-relax` 설정 필요 |
| 5 | **Origin Type** | 동일해야 함 | IGP(`i`) / EGP(`e`) / Incomplete(`?`) |
| 6 | **MED** | 동일해야 함 | 일반적으로 동일한 인접 AS에서 수신한 경로끼리 비교 |
| 7 | **eBGP vs iBGP** | 동일해야 함 | eBGP 경로끼리, 또는 iBGP 경로끼리만 묶임 |
| 8 | **Next-Hop IGP Metric** | 동일해야 함 | Next-Hop까지 도달하는 IGP 비용(Metric)이 같아야 함 |

위 속성이 모두 동일하고 bgp에 `maximum-paths [개수]`가 설정되어 있으면, **Router ID**나 **Peer IP** 비교 단계로 넘어가기 전에 ECMP(Multipath)로 라우팅 테이블에 등록된다.


### BGP ECMP 동작 방식

#### 1. 경로 수신 및 BGP 테이블 저장
* 인접한 BGP 이웃으로부터 동일한 목적지 경로에 대한 정보를 수신받는다.
* 수신된 모든 경로는 next-hop 도달 가능 등 유효성 검사를 마친 후 BGP 테이블에 등록된다.

#### 2. Best Path 속성 비교
* 수신된 경로들을 BGP 경로비용 속성을 순차적으로 비교한다.
* 이 과정에서 더 높은 속성을 가지는 경로는 **Best Path** 로 선택되고 나머지 경로는 백업으로 남게된다.
* 경로 속성값이 모두 동일하다면 이 경로들은 ECMP 후보가 된다.

#### 3. maximum-paths 확인 및 Tie-Breaker 생략
* BGP 설정에서 maximumu-paths N 값을 확인한다.
* 설정값이 2 이상이면, 원래 최적 경로 1개만 뽑기 위해서 Tiebreaker(앞선 모든 속성이 같을 때 Router-id, peer-ip로 우선순위를 가리는 과정)를 생략하고, 동일 비용 모든 경로를 그룹으로 묶는다.

#### 4. RIB, FIB 등록
* ECMP 그룹으로 묶인 경로들이 RIB에 동시 등록된다.
* RIB에 등록되는 동시 패킷을 처리하는 FIB에도 여러 Next-Hop이 ECMP그룹으로 함께 내려간다.

#### 5. 해시기반 세션 단위 부하분산
* 실제 트래픽이 유입되면 라우터/스위치는 패킷 헤더(출발지/목적지 IP, 포트, 프로토콜 등)를 해시 알고리즘으로 계산해 특정 Next-Hop에 매핑한다. (TCP 5-tuple)
* 패킷의 순서가 섞이는 문제를 방지하기 위해서 동일한 세션은 동일한 경로로 보내는 세션 단위 처리를 한다.

#### 6. 장애 감지 및 경로 제외
* 특정 경로에 장애가 발생한다면, 해당 Next-Hop만 기존 RIB에서 경로 삭제 후 FIB도 갱신이 이루어진다.
* 장애로 인해 이웃과 통신이 끊겼더라도 중간 장비의 장애나 상대 장비의 문제 등으로 로컬 인터페이스가 up 상태로 유지되는 경우, BGP Hold Time(기본 180초) 만료까지 대기 했다가 경로를 철회(RIB/FIB 제거)하고 나머지 정상 경로로 트래픽을 포워딩한다.
* 케이블이나 포트의 문제로 링크가 다운되었을 때는 BGP 홀드 타임 대기 없이 바로 다른 경로로 이어서 포워딩을 시작한다.

<br>

## 테스트 

### 테스트 구성도 

<img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/f22b4e43-1419-4ca1-9b47-a3cd64d8c983" />

<details>
   <summary>랩 구성</summary>
  <img width="823" height="526" alt="image" src="https://github.com/user-attachments/assets/b2a2e697-f138-450b-ab79-f684109074f2" />
</details>


eBGP로 `Spine` 3대와 `Leaf` 2대 Full Mesh 구조로 구성하였다. `Leaf_1`에 위치한 클라이언트는 `Leaf_2`에 위치한 웹서버로 통신할 수 있는 경로를 3개로 구성했다. 

<br>

### 테스트 시나리오
> * ECMP 구성 후 `Client(172.20.10.0/24)`에서 WerServer(172.20.20.0/24)로 CURL요청 후 트래픽 분산 확인
> * 해싱으로 선택되어 트래픽이 흐르는 포트에 장애를 발생 시켜 다른 경로로 우회하는지 확인
> * BFD 적용 후 장애감지 테스트

<br>

### 장비 Config

#### Spine_1 (AS65000)
<details>
   <summary></summary>
   
```java
interface Ethernet1/1
  no switchport
  ip address 10.1.1.0/31
  no shutdown

interface Ethernet1/2
  no switchport
  ip address 10.1.2.0/31
  no shutdown

router bgp 65000
  router-id 1.1.1.1
  timers bgp 10 30
  address-family ipv4 unicast
    maximum-paths 3
  neighbor 10.1.1.1
    remote-as 65001
    address-family ipv4 unicast
  neighbor 10.1.2.1
    remote-as 65002
    address-family ipv4 unicast
!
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
  no shutdown

interface Ethernet1/2
  no switchport
  ip address 10.1.4.0/31
  no shutdown

router bgp 65000
  router-id 2.2.2.2
  timers bgp 10 30
  address-family ipv4 unicast
    maximum-paths 3
  neighbor 10.1.3.1
    remote-as 65001
    address-family ipv4 unicast
  neighbor 10.1.4.1
    remote-as 65002
    address-family ipv4 unicast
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
  no shutdown

interface Ethernet1/2
  no switchport
  ip address 10.1.6.0/31
  no shutdown

router bgp 65000
  router-id 3.3.3.3
  timers bgp 10 30
  address-family ipv4 unicast
    maximum-paths 3
  neighbor 10.1.5.1
    remote-as 65001
    address-family ipv4 unicast
  neighbor 10.1.6.1
    remote-as 65002
    address-family ipv4 unicast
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
  no shutdown

interface Ethernet1/2
  no switchport
  ip address 10.1.3.1/31
  no shutdown

interface Ethernet1/3
  no switchport
  ip address 10.1.5.1/31
  no shutdown

router bgp 65001
  router-id 10.10.10.10
  timers bgp 10 30
  address-family ipv4 unicast
    network 172.20.10.0/24
    maximum-paths 3
  neighbor 10.1.1.0
    remote-as 65000
    address-family ipv4 unicast
  neighbor 10.1.3.0
    remote-as 65000
    address-family ipv4 unicast
  neighbor 10.1.5.0
    remote-as 65000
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
  no shutdown

interface Ethernet1/2
  no switchport
  ip address 10.1.4.1/31
  no shutdown

interface Ethernet1/3
  no switchport
  ip address 10.1.6.1/31
  no shutdown
!
router bgp 65002
  router-id 20.20.20.20
  timers bgp 10 30
  address-family ipv4 unicast
    network 172.20.20.0/24
    maximum-paths 3
  neighbor 10.1.2.0
    remote-as 65000
    address-family ipv4 unicast
  neighbor 10.1.4.0
    remote-as 65000
    address-family ipv4 unicast
  neighbor 10.1.6.0
    remote-as 65000
    address-family ipv4 unicast
```
</details>

---

### Leaf 스위치 bgp 테이블 확인 1
```java
Leaf_1# show ip bgp 
BGP routing table information for VRF default, address family IPv4 Unicast
BGP table version is 23, Local Router ID is 10.10.10.10
Status: s-suppressed, x-deleted, S-stale, d-dampened, h-history, *-valid, >-best
Path type: i-internal, e-external, c-confed, l-local, a-aggregate, r-redist, I-i
njected
Origin codes: i - IGP, e - EGP, ? - incomplete, | - multipath, & - backup, 2 - b
est2

   Network            Next Hop            Metric     LocPrf     Weight Path
*>l172.20.10.0/24     0.0.0.0                           100      32768 i
*|e172.20.20.0/24     10.1.3.0                                       0 65000 650
02 i
*|e                   10.1.5.0                                       0 65000 650
02 i
*>e                   10.1.1.0                                       0 65000 650
02 i

----------------------------------------------------------------------------------------------------------
Leaf_2# show ip bgp
BGP routing table information for VRF default, address family IPv4 Unicast
BGP table version is 18, Local Router ID is 20.20.20.20
Status: s-suppressed, x-deleted, S-stale, d-dampened, h-history, *-valid, >-best
Path type: i-internal, e-external, c-confed, l-local, a-aggregate, r-redist, I-i
njected
Origin codes: i - IGP, e - EGP, ? - incomplete, | - multipath, & - backup, 2 - b
est2

   Network            Next Hop            Metric     LocPrf     Weight Path
*|e172.20.10.0/24     10.1.4.0                                       0 65000 650
01 i
*>e                   10.1.2.0                                       0 65000 650
01 i
*|e                   10.1.6.0                                       0 65000 650
01 i
*>l172.20.20.0/24     0.0.0.0                           100      32768 i
```

BGP 테이블 확인 결과 `Leaf_1`에서는 `172.20.20.0/24`프리픽스를 `10.1.1.0`, `10.1.3.0`, `10.1.5.0` 3개의 이웃에게 광고 받았고. `|`과 `*`로 표기되어 ECMP와 경로 활성화 상태임을 나타내고 있다. <br>
`Leaf_2`도 동일하게 `172.20.10.0/24`프리픽스를 `10.1.2.0`, `10.1.4.0`, `10.1.6.0` 3개의 이웃에게 광고 받았으며, ECMP와 경로 활성화가 되어있다.



### Leaf 스위치 bgp 테이블 확인 2
```java
Leaf_1(config-if)# show ip bgp 172.20.20.0/24
BGP routing table information for VRF default, address family IPv4 Unicast
BGP routing table entry for 172.20.20.0/24, version 23
Paths: (3 available, best #3)
Flags: (0x8008001a) (high32 00000000) on xmit-list, is in urib, is best urib rou
te, is in HW
Multipath: eBGP

  Path type: external, path is valid, not best reason: newer EBGP path, multipat
h, no labeled nexthop, in rib
  AS-Path: 65000 65002 , path sourced external to AS
    10.1.3.0 (metric 0) from 10.1.3.0 (2.2.2.2)
      Origin IGP, MED not set, localpref 100, weight 0

  Path type: external, path is valid, not best reason: Router Id, multipath, no 
labeled nexthop, in rib
  AS-Path: 65000 65002 , path sourced external to AS
    10.1.5.0 (metric 0) from 10.1.5.0 (3.3.3.3)
      Origin IGP, MED not set, localpref 100, weight 0

  Advertised path-id 1
  Path type: external, path is valid, is best path, no labeled nexthop, in rib
  AS-Path: 65000 65002 , path sourced external to AS
    10.1.1.0 (metric 0) from 10.1.1.0 (1.1.1.1)
      Origin IGP, MED not set, localpref 100, weight 0

  Path-id 1 not advertised to any peer

----------------------------------------------------------------------------------------------------------
Leaf_2# show ip bgp 172.20.10.0/24
BGP routing table information for VRF default, address family IPv4 Unicast
BGP routing table entry for 172.20.10.0/24, version 18
Paths: (3 available, best #2)
Flags: (0x08001a) (high32 00000000) on xmit-list, is in urib, is best urib route
, is in HW
Multipath: eBGP

  Path type: external, path is valid, not best reason: newer EBGP path, multipat
h, no labeled nexthop, in rib
  AS-Path: 65000 65001 , path sourced external to AS
    10.1.4.0 (metric 0) from 10.1.4.0 (2.2.2.2)
      Origin IGP, MED not set, localpref 100, weight 0

  Advertised path-id 1
  Path type: external, path is valid, is best path, no labeled nexthop, in rib
  AS-Path: 65000 65001 , path sourced external to AS
    10.1.2.0 (metric 0) from 10.1.2.0 (1.1.1.1)
      Origin IGP, MED not set, localpref 100, weight 0

  Path type: external, path is valid, not best reason: newer EBGP path, multipat
h, no labeled nexthop, in rib
  AS-Path: 65000 65001 , path sourced external to AS
    10.1.6.0 (metric 0) from 10.1.6.0 (3.3.3.3)
      Origin IGP, MED not set, localpref 100, weight 0

  Path-id 1 not advertised to any peer
```

각 `Leaf`스위치에서 서로의 로컬 대역에 대한 BGP 테이블을 확인해보면 `Leaf_2`에서는 `10.1.2.0`이 `Leaf_1`에서는 `10.1.1.0`이 **Best Path**가 되어있다. <br>
ECMP가 설정되어 있음에도 별도의 **Best Path**가 존재하는 이유는, BGP가 기본적으로 다른 이웃에게 경로를 재광고할 때 **Best Path**로 선정된 하나의 경로만 광고하기 때문이다.


### Leaf 라우팅 테이블 확인 
```java
Leaf_1# show ip route 172.20.20.0/24
IP Route Table for VRF "default"
'*' denotes best ucast next-hop
'**' denotes best mcast next-hop
'[x/y]' denotes [preference/metric]
'%<string>' in via output denotes VRF <string>

172.20.20.0/24, ubest/mbest: 3/0
    *via 10.1.1.0, [20/0], 05:55:32, bgp-65001, external, tag 65000
    *via 10.1.3.0, [20/0], 05:54:28, bgp-65001, external, tag 65000
    *via 10.1.5.0, [20/0], 05:55:32, bgp-65001, external, tag 65000
----------------------------------------------------------------------------------------------------------
Leaf_2# show ip route 172.20.10.0/24
IP Route Table for VRF "default"
'*' denotes best ucast next-hop
'**' denotes best mcast next-hop
'[x/y]' denotes [preference/metric]
'%<string>' in via output denotes VRF <string>

172.20.10.0/24, ubest/mbest: 3/0
    *via 10.1.2.0, [20/0], 2d06h, bgp-65002, external, tag 65000
    *via 10.1.4.0, [20/0], 05:54:06, bgp-65002, external, tag 65000
    *via 10.1.6.0, [20/0], 2d06h, bgp-65002, external, tag 65000
```

Leaf 스위치의 라우팅 테이블 확인해보면 각 Leaf 스위치의 로컬 대역에 대한 라우팅 경로가 3개로 등록되어있고 `*` 표시가 되어 활성화 된 경로임을 확인할 수 있다.


### ECMP 부하분산 테스트 

#### 테스트 방식 
ECMP 부하분산 테스트는 클라이언트 역할인 `172.20.10.10`과 `172.20.10.20`가 웹 서버인 `172.20.20.10`과 `172.20.20.20`에 Curl을 요청하는 방식으로 테스트 한다.

#### 클라이언트 요청 명령어
```c
while true; do seq 1 5 | xargs -I {} -P 5 bash -c 'echo "[$(date +%H:%M:%S)] [{}] $(curl -sS -o /dev/null -H "Expect:" --max-time 10 -w "코드:%{http_code} | 시간:%{time_total}s" -X POST --data-binary @dummy100k.bin "http://172.20.20.10/" 2>&1)"'; sleep 1; done
```
매 턴마다 서로 다른 출발지 포트(Source Port)를 가진 **TCP 80** curl 프로세스 5개를 동시에 띄워서 웹 서버에 요청한다. 이 세션이 끝난 후 1초 대기했다가 다음 턴에 새로운 프로세스 5개를 생성하여 요청한다.



#### 실행 후 트래픽 처리 
```java
Leaf_1# show interface ethernet 1/1-3 counters brief 

-------------------------------------------------------------------------------
Interface         Input Rate (avg)    Output Rate (avg)   
                  ------------------  ------------------  
                  Rate     Total      Rate     Total        Rate averaging
                  MB/s     Frames     MB/s     Frames       interval (seconds)
-------------------------------------------------------------------------------
Eth1/1            0        0          0        44           30      
                  0        0          0        49           300     
Eth1/2            0        87         0        0            30      
                  0        36         0        0            300     
Eth1/3            0        0          0        42           30      
                  0        0          0        48           300 
                  
------------------------------------------------------------------------------------------------

Leaf_2# show interface ethernet 1/1-3 counters brief 

-------------------------------------------------------------------------------
Interface         Input Rate (avg)    Output Rate (avg)   
                  ------------------  ------------------  
                  Rate     Total      Rate     Total        Rate averaging
                  MB/s     Frames     MB/s     Frames       interval (seconds)
-------------------------------------------------------------------------------
Eth1/1            0        54         0        0            30      
                  0        52         0        0            300     
Eth1/2            0        0          0        103          30      
                  0        0          0        2            300     
Eth1/3            0        54         0        0            30      
                  0        50         0        0            300  
```

현재 `Leaf_1`에서 각 Spine과 연결된 인터페이스의 패킷 누적량을 확인해보면, Output Rate에 `Eth1/1`과 `Eth1/3` 프레임 누적이 되어있다. 
클라이언트가 서버에게 보낸 요청이 ECMP를 통해 부하분산이 되어 `Leaf_2`의 `Eth1/1`과 `Eth1/3`로 분산 되어 전달된 것이다.

반면 서버의 응답은 `Eth1/2`를 통해서 들어오는 것을 확인할 수 있다. 이는 클라이언트와 서버에서 보낸 패킷을 각 `Leaf` 스위치에서 독립적으로 해싱처리하여 포워딩 했기 때문이다.

<br>


### 장애 시 failover 처리 
ECMP는 장애 감지 시 RIB와 FIB에서 경로를 삭제하여 바로 다른 ECMP 경로로 트래픽을 포워딩 시킬 수 있도록 처리한다. 

<br>

#### 링크는 UP이지만 통신이 불가능한상태

케이블이 정상적으로 연결되어 있고 인터페이스가 Up 상태이지만, 이웃 장비의 결함 또는 이웃 사이에 위치한 중간 장비와의 링크가 Down 되어 통신이 불가능한 상황을 가정해 보면. 이 경우 로컬 장비는 인터페이스가 Up 상태로 유지되어 있어 **BGP Keepalive**를 받지 못하더라도 해당 경로를 RIB와 FIB에서 즉시 삭제하지 않고, **Hold Time(기본 180초)** 이 만료될 때까지 대기한다. 

**Hold Time**이 만료될 때까지는 장애 경로가 여전히 정상 경로로 남아 있어, 해당 경로로 해싱된 트래픽이 그대로 전송되며 폐기되는 패킷 블랙홀 현상이 발생한다. 이후 **Hold Time**이 만료되어야 비로소 BGP 세션이 종료되고, 해당 경로를 **RIB**와 **FIB**에서 삭제한 뒤 남은 정상 ECMP 경로로 트래픽이 전환된다.

<br>

##### BGP 타이머 확인

```java
Leaf_1# show run section bgp 
show running-config | section bgp
feature bgp
router bgp 65001
  router-id 10.10.10.10
  timers bgp 10 30
```
현재 `Leaf_1`의 BGP는 **Keepalive**는 10초 **Hold Time**은 30초로 설정 되어있다. 

<br>

##### ECMP 트래픽 확인(Leaf_1)
```java
Leaf_1# show interface ethernet 1/1-3 counters brief                

-------------------------------------------------------------------------------
Interface         Input Rate (avg)    Output Rate (avg)   
                  ------------------  ------------------  
                  Rate     Total      Rate     Total        Rate averaging
                  MB/s     Frames     MB/s     Frames       interval (seconds)
-------------------------------------------------------------------------------
Eth1/1            0        0          0        31           30      
                  0        0          0        42           300     
Eth1/2            0        62         0        0            30      
                  0        76         0        0            300     
Eth1/3            0        0          0        31           30      
                  0        0          0        41           300    
```

2개의 클라이언트(172.20.10.0/24)에서 2개의 서버(172.20.20.0/24)에 각각 curl 요청 중이고 현재 클라이언트의 트래픽은 `eth1/1`, `eth1/3`로 부하분산 중이다.

<br>

##### 장애 발생 

##### `Spine_3`에서 `Leaf_1`이랑 연결된 `eth1/1` shutdown
```java
Spine_3(config)# interface ethernet 1/1
Spine_3(config-if)# shutdown 

-------------------------------------------------------------------------------------

Leaf_1(config-if)# show interface status

--------------------------------------------------------------------------------
Port          Name               Status    Vlan      Duplex  Speed   Type
--------------------------------------------------------------------------------
mgmt0         --                 notconnec routed    auto    auto    --         

--------------------------------------------------------------------------------
Port          Name               Status    Vlan      Duplex  Speed   Type
--------------------------------------------------------------------------------
Eth1/1        --                 connected routed    full    1000    10g        
Eth1/2        --                 connected routed    full    1000    10g        
Eth1/3        --                 connected routed    full    1000    10g 

```

EVE-NG 환경에서는 두 가상 장비가 리눅스 기반의 가상 브리지를 통해 연결된다. 따라서 한쪽 장비의 인터페이스를 shutdown 하더라도 물리 계층의 링크 다운(Carrier-Down) 신호가 가상 브리지를 넘어 반대편 VM의 가상 NIC(vNIC)까지 전달되지 않기 때문에, 반대편 장비는 여전히 connected(Up) 상태로 유지된다. 링크는 Up이지만 통신은 끊긴 장애 상태랑 동일한 환경이다.

<br>


##### 클라이언트에서 통신 확인 
```java
[14:50:01] [1] 코드:200 | 시간:6.572248s
[14:50:01] [3] 코드:200 | 시간:6.744343s
[14:50:09] [1] curl: (28) Operation timed out after 10002 milliseconds with 0 bytes received
코드:000 | 시간:10.002095s
[14:50:09] [3] curl: (28) Operation timed out after 10002 milliseconds with 0 bytes received
코드:000 | 시간:10.002450s
[14:50:09] [4] curl: (28) Operation timed out after 10005 milliseconds with 0 bytes received
코드:000 | 시간:10.005934s
[14:50:09] [2] curl: (28) Operation timed out after 10002 milliseconds with 0 bytes received
코드:000 | 시간:10.002738s
[14:50:09] [5] curl: (28) Operation timed out after 10003 milliseconds with 0 bytes received
코드:000 | 시간:10.003600s
[14:50:20] [1] curl: (28) Connection timed out after 10003 milliseconds
코드:000 | 시간:10.003274s
[14:50:20] [2] curl: (28) Connection timed out after 10003 milliseconds
코드:000 | 시간:10.003444s
[14:50:20] [5] curl: (28) Connection timed out after 10007 milliseconds
코드:000 | 시간:10.007630s
[14:50:20] [4] curl: (28) Connection timed out after 10003 milliseconds
코드:000 | 시간:10.003136s
[14:50:20] [3] curl: (28) Connection timed out after 10002 milliseconds
코드:000 | 시간:10.002811s
[14:50:31] [3] 코드:200 | 시간:8.722383s
[14:50:31] [1] 코드:200 | 시간:8.744606s
```

클라이언트 2에서 2번 서버로 curl 요청을 보내던 중 Eth1/3이 단절되었을 때, `Leaf_1`은 설정된 BGP **Hold Time** 동안 세션을 유지하며 Eth1/3을 정상 경로로 판단한다. 이로 인해 마지막 통신인 **14:50:01**부터 정상화가 된 **14:50:31**까지 30초간 해당 경로로 요청이 계속 전송되어 curl 타임아웃이 발생했으며, **Hold Time** 만료 후 경로가 철회된 부터 정상 통신으로 복구되었다.

<br>

##### Hold Time 이후 ECMP 트래픽 확인 
```java

Leaf_1# show interface ethernet 1/1-3 counters brief                

-------------------------------------------------------------------------------
Interface         Input Rate (avg)    Output Rate (avg)   
                  ------------------  ------------------  
                  Rate     Total      Rate     Total        Rate averaging
                  MB/s     Frames     MB/s     Frames       interval (seconds)
-------------------------------------------------------------------------------
Eth1/1            0        0          0        0            30      
                  0        0          0        27           300     
Eth1/2            0        60         0        68           30      
                  0        52         0        32           300     
Eth1/3            0        0          0        0            30      
                  0        0          0        23           300     

----------------------------------------------------------------------------------------

Leaf_1# show ip route 172.20.20.0/24
IP Route Table for VRF "default"
'*' denotes best ucast next-hop
'**' denotes best mcast next-hop
'[x/y]' denotes [preference/metric]
'%<string>' in via output denotes VRF <string>

172.20.20.0/24, ubest/mbest: 2/0
    *via 10.1.1.0, [20/0], 00:25:20, bgp-65001, external, tag 65000
    *via 10.1.3.0, [20/0], 00:25:20, bgp-65001, external, tag 65000
```

`Leaf_1` 스위치에서 확인 결과 **Hold Time** 이후로 `Spine_3`으로 가는 10.1.5.0 경로는 라우팅 테이블에서 삭제되고 트래픽 또한 경로가 삭제됨에 따라서 다시 해싱 계산이 되어 `eth1/2`로만 요청이 전송되고 있는 것을 확인할 수 있다.

<br>

##### Hold Time 대기로 인한 패킷손실 문제 해결방법

eBGP에서 **Hold Time**까지 대기한 뒤 경로를 철회하는 동안 발생하는 패킷 손실 문제를 해결하기 위해 **BFD(Bidirectional Forwarding Detection)** 기술을 사용한다. 이는 이웃 장비와 ms 단위로 아주 작은 Hello 패킷을 지속적으로 주고받으며 상대 장비의 생존 여부를 확인하는 프로토콜이다.

예를 들어 **interval**을 50ms로, **Detect Multiplier**를 3으로 설정하면 50ms씩 3번(총 150ms)까지는 응답이 없어도 상대 장비가 살아있다고 판단한다. 이후 이 시간이 모두 지나도록 응답이 없으면 장애로 판단하고, **Hold Time**을 대기하지 않은 채 즉시 세션을 끊고 경로를 철회한다.


**설정 방법**
```
# 인터페이스에 추가
interface Ethernet1/1
  no switchport
  bfd interval 500 min_rx 500 multiplier 3
  ip address 10.1.1.0/31
  no shutdown

# bgp 이웃에 설정 추가
router bgp 65000
  router-id 1.1.1.1
  timers bgp 10 30
  address-family ipv4 unicast
    maximum-paths 3
  neighbor 10.1.1.1
    bfd
```

<br>

#### 링크 자체 장애

eBGP에서는 위의 케이스와 달리, 이웃과 직접 연결된 인터페이스가 다운될 경우 **Fast External Fallover**가 동작한다. 이에 따라 **Hold Time**을 대기하지 않고 즉시 세션 종료를 판단하여 RIB와 FIB에서 해당 경로를 바로 철회하며, 트래픽은 남은 정상 경로들로 분산된다.

##### ECMP 트래픽 확인(Leaf_1)

```java
Leaf_1# show interface ethernet 1/1-3 counters brief 

-------------------------------------------------------------------------------
Interface         Input Rate (avg)    Output Rate (avg)   
                  ------------------  ------------------  
                  Rate     Total      Rate     Total        Rate averaging
                  MB/s     Frames     MB/s     Frames       interval (seconds)
-------------------------------------------------------------------------------
Eth1/1            0        122        0        0            30      
                  0        6          0        0            300     
Eth1/2            0        0          0        65           30      
                  0        0          0        4            300     
Eth1/3            0        0          0        65           30      
                  0        0          0        4            300     
```

2개의 클라이언트(172.20.10.0/24)에서 2개의 서버(172.20.20.0/24)로 curl 요청시 `eth1/1`, `eth1/2`로 트래픽이 부하분산되어 처리됨을 확인 할 수 있다. 이때 `Leaf_1`과 `Spine_3`의 물리 링크를 아예 삭제 시켜서 **Hold Time** 30초 보다 빠르게 경로 변경이 되는지 확인 할 것이다.

<br>

##### eth1/3 링크 다운 후 curl 요청 확인 

<details>
   <summary></summary>
   
```java
   
# 클라이언트 1
[10:43:55] [1] 코드:200 | 시간:4.678756s
[10:43:55] [3] 코드:200 | 시간:5.057057s
[10:43:55] [4] 코드:200 | 시간:6.307596s
[10:43:55] [5] 코드:200 | 시간:6.584314s
[10:43:55] [2] 코드:200 | 시간:8.238964s
[10:44:05] [4] 코드:200 | 시간:6.387723s
[10:44:05] [5] 코드:200 | 시간:6.616626s
[10:44:05] [3] 코드:200 | 시간:6.827718s
[10:44:05] [1] 코드:200 | 시간:9.590014s
[10:44:05] [2] 코드:200 | 시간:9.790176s
[10:44:16] [2] 코드:200 | 시간:7.308782s
[10:44:16] [1] 코드:200 | 시간:7.590922s
[10:44:16] [3] 코드:200 | 시간:8.291973s
[10:44:16] [5] 코드:200 | 시간:8.364512s
[10:44:16] [4] 코드:200 | 시간:8.383879s
[10:44:25] [3] 코드:200 | 시간:6.448223s
[10:44:25] [1] 코드:200 | 시간:6.535031s
[10:44:25] [2] 코드:200 | 시간:7.150430s
[10:44:25] [5] 코드:200 | 시간:7.480542s
[10:44:25] [4] 코드:200 | 시간:8.031026s
[10:44:34] [1] 코드:200 | 시간:6.683910s
[10:44:34] [4] 코드:200 | 시간:6.775947s
[10:44:34] [5] 코드:200 | 시간:6.925170s
[10:44:34] [3] 코드:200 | 시간:7.074776s
[10:44:34] [2] 코드:200 | 시간:7.327731s
[10:44:43] [2] 코드:200 | 시간:5.560814s
[10:44:43] [1] 코드:200 | 시간:7.000004s
[10:44:43] [4] 코드:200 | 시간:7.242355s
[10:44:43] [3] 코드:200 | 시간:7.284902s
[10:44:43] [5] 코드:200 | 시간:7.722815s
[10:44:52] [1] 코드:200 | 시간:6.057959s
[10:44:52] [5] 코드:200 | 시간:6.117090s
[10:44:52] [2] 코드:200 | 시간:6.713051s
[10:44:52] [3] 코드:200 | 시간:7.545972s
[10:44:52] [4] 코드:200 | 시간:8.425977s
[10:45:01] [3] 코드:200 | 시간:5.932595s
[10:45:01] [4] 코드:200 | 시간:6.671145s
[10:45:01] [2] 코드:200 | 시간:7.050226s
[10:45:01] [5] 코드:200 | 시간:7.355476s
[10:45:01] [1] 코드:200 | 시간:8.516318s
[10:45:11] [5] 코드:200 | 시간:4.502351s
[10:45:11] [3] 코드:200 | 시간:4.708903s
[10:45:11] [1] 코드:200 | 시간:5.590889s
[10:45:11] [4] 코드:200 | 시간:5.648344s
[10:45:11] [2] 코드:200 | 시간:5.924314s
[10:45:18] [4] 코드:200 | 시간:5.194385s
[10:45:18] [1] 코드:200 | 시간:5.950808s
[10:45:18] [2] 코드:200 | 시간:6.381470s
[10:45:18] [5] 코드:200 | 시간:6.420215s
[10:45:18] [3] 코드:200 | 시간:6.559203s


----------------------------------------------------------------

# 클라이언트 2
[10:43:53] [4] 코드:200 | 시간:3.720167s
[10:43:53] [5] 코드:200 | 시간:4.919148s
[10:43:53] [2] 코드:200 | 시간:5.265984s
[10:43:53] [1] 코드:200 | 시간:5.417354s
[10:43:53] [3] 코드:200 | 시간:6.210373s
[10:44:00] [1] 코드:200 | 시간:5.817685s
[10:44:00] [3] 코드:200 | 시간:5.855010s
[10:44:00] [2] 코드:200 | 시간:6.050365s
[10:44:00] [5] 코드:200 | 시간:6.170324s
[10:44:00] [4] 코드:200 | 시간:6.930659s
[10:44:08] [2] 코드:200 | 시간:4.981873s
[10:44:08] [5] 코드:200 | 시간:5.526974s
[10:44:08] [3] 코드:200 | 시간:5.635907s
[10:44:08] [1] 코드:200 | 시간:5.855665s
[10:44:08] [4] 코드:200 | 시간:6.251352s
[10:44:15] [1] 코드:200 | 시간:5.511149s
[10:44:15] [5] 코드:200 | 시간:6.784530s
[10:44:15] [2] 코드:200 | 시간:7.492066s
[10:44:15] [3] 코드:200 | 시간:7.937038s
[10:44:15] [4] 코드:200 | 시간:8.298684s
[10:44:25] [4] 코드:200 | 시간:6.562619s
[10:44:25] [5] 코드:200 | 시간:6.631668s
[10:44:25] [3] 코드:200 | 시간:7.188060s
[10:44:25] [2] 코드:200 | 시간:7.270145s
[10:44:25] [1] 코드:200 | 시간:7.784867s
[10:44:34] [2] 코드:200 | 시간:5.555947s
[10:44:34] [3] 코드:200 | 시간:6.141508s
[10:44:34] [4] 코드:200 | 시간:6.246444s
[10:44:34] [5] 코드:200 | 시간:6.898988s
[10:44:34] [1] 코드:200 | 시간:7.247618s
[10:44:42] [5] 코드:200 | 시간:5.489128s
[10:44:42] [3] 코드:200 | 시간:5.619911s
[10:44:42] [1] 코드:200 | 시간:6.087880s
[10:44:42] [4] 코드:200 | 시간:6.224622s
[10:44:42] [2] 코드:200 | 시간:7.504959s
[10:44:51] [1] 코드:200 | 시간:5.616171s
[10:44:51] [2] 코드:200 | 시간:6.076432s
[10:44:51] [4] 코드:200 | 시간:6.556110s
[10:44:51] [5] 코드:200 | 시간:7.136551s
[10:44:51] [3] 코드:200 | 시간:7.654353s
[10:45:00] [5] 코드:200 | 시간:4.842540s
[10:45:00] [4] 코드:200 | 시간:5.645722s
[10:45:00] [3] 코드:200 | 시간:5.853739s
[10:45:00] [1] 코드:200 | 시간:6.085062s
[10:45:00] [2] 코드:200 | 시간:6.577992s
[10:45:07] [1] 코드:200 | 시간:4.050903s
[10:45:07] [2] 코드:200 | 시간:4.158751s
[10:45:08] [3] 코드:200 | 시간:5.044137s
[10:45:08] [4] 코드:200 | 시간:5.185392s
[10:45:08] [5] 코드:200 | 시간:7.010620s
[10:45:16] [2] 코드:200 | 시간:6.456909s
[10:45:16] [4] 코드:200 | 시간:6.491042s
[10:45:16] [3] 코드:200 | 시간:6.995456s
[10:45:16] [1] 코드:200 | 시간:7.224075s
[10:45:16] [5] 코드:200 | 시간:8.367410s

```

</details>

eth1/3 링크 다운 후에도 요청이 끊김없이 지속되고 있는것을 확인할 수 있다.

<br>

##### eth1/3 링크 다운 후 트래픽 및 라우팅 테이블 확인
```java
Leaf_1(config-if)# show interface ethernet 1/1-3 counters brief 

-------------------------------------------------------------------------------
Interface         Input Rate (avg)    Output Rate (avg)   
                  ------------------  ------------------  
                  Rate     Total      Rate     Total        Rate averaging
                  MB/s     Frames     MB/s     Frames       interval (seconds)
-------------------------------------------------------------------------------
Eth1/1            0        118        0        61           30      
                  0        4          0        6            300     
Eth1/2            0        0          0        35           30      
                  0        3          0        45           300     
Eth1/3            0        0          0        32           30      
                  0        0          0        38           300     

--------------------------------------------------------------------------------

Leaf_1# show ip route 172.20.20.0/24
IP Route Table for VRF "default"
'*' denotes best ucast next-hop
'**' denotes best mcast next-hop
'[x/y]' denotes [preference/metric]
'%<string>' in via output denotes VRF <string>

172.20.20.0/24, ubest/mbest: 2/0
    *via 10.1.1.0, [20/0], 00:27:09, bgp-65001, external, tag 65000
    *via 10.1.3.0, [20/0], 00:27:09, bgp-65001, external, tag 65000
```

트래픽 확인 결과 기존에 eth1/3으로 흐르던 트래픽이 eth1/1로 흐르고 있는것을 확인 할 수 있다. 이렇게 인터페이스가 다운 될 경우에는 바로 BGP Hold Time 대기 없이 RIB에서 바로 경로를 삭제하고 나머지 경로로 트래픽을 분산한다.








