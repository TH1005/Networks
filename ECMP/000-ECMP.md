# ECMP(Equal-Cost Multi-Path)
ECMP는 동일한 목적지로 가는 경로가 여럿이고, 이 경로의 비용이 모두 같을 때 경로를 모두 사용하여 트래픽을 분산해서 라우팅하는 기술이다.
기존에 Active Backup을 가지는 라우팅은 Active 경로가 죽었을때 Control Plane에서 Backup 경로를 활성화 시키지만, ECMP는 모든 경로가 이미 활성화 상태이기 때문에 별도의 처리없이 바로 활성화된 경로로 트래픽이 흐른다


