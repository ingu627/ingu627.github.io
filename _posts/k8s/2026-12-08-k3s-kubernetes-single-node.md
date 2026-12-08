---
layout: single
title: "K3s로 시작하는 Kubernetes: 경량 클러스터 구성부터 서비스 배포까지"
excerpt: "K3s의 Server·Agent 구조와 기본 구성요소를 살펴보고, 단일 Ubuntu VM에 Deployment·Service·Ingress를 만들어 요청이 전달되는 과정을 따라간다."
categories: [k8s]
tags: [kubernetes, k8s, k3s, containerd, traefik, servicelb, ingress, 홈랩, 정리]
toc: true
toc_sticky: true
sidebar_main: true
date: 2026-12-08
---

## 이 글을 30초에 파악하기

> **한 줄로** — K3s는 Kubernetes에 필요한 구성요소를 작게 묶은 배포판이다. 별도 VM 한 대에 설치해 애플리케이션을 띄우고, 기본으로 포함된 Traefik과 ServiceLB를 통해 요청을 받아 본다.

**읽고 나면 알게 되는 것**

- K3s를 선택할 만한 상황과 kind·kubeadm이 해결하는 문제가 어떻게 다른지
- Server와 Agent, SQLite·containerd·Flannel·Traefik이 각각 어디에 쓰이는지
- 단일 노드에 Deployment·Service·Ingress를 만들고 실패 지점을 확인하는 순서
- 설치와 제거가 호스트·데이터에 미치는 영향, 운영으로 옮기기 전 검토할 항목

**용어 먼저 보기**

| 용어 | 한 줄 설명 | 이 글에서의 역할 |
|---|---|---|
| K3s Server | Kubernetes API와 제어 구성요소를 실행하는 노드 | 실습에서는 이 한 대가 워크로드도 실행한다 |
| K3s Agent | Server에 등록해 워크로드를 실행하는 노드 | 별도 Agent를 추가할 때의 역할을 설명한다 |
| containerd | 컨테이너를 실행·관리하는 런타임 | K3s의 기본 런타임이다 |
| Flannel | 파드 네트워크를 구성하는 기본 CNI | 파드 간 네트워크를 담당한다 |
| ServiceLB | `LoadBalancer` Service를 노드 포트에 연결하는 K3s 구성요소 | Traefik을 노드의 80·443 포트로 노출한다 |
| Traefik | HTTP 요청을 Kubernetes 서비스로 라우팅하는 Ingress 컨트롤러 | 예제의 호스트 이름과 경로를 처리한다 |

**이런 분께** — Pod와 Service의 이름은 들어봤지만 직접 Kubernetes 환경을 구성해 보고 싶은 개발자, 또는 홈랩·엣지 환경에서 K3s의 기본값과 운영 경계를 알고 싶은 분. 개념을 먼저 보려면 1~2절을, 실습을 따라가려면 3~5절을 읽으면 된다.

이 글은 **2026-12-08 기준 K3s 공식 자료를 바탕으로 작성한 학습용 정리**다. 예제는 `v1.37.3+k3s1`의 기본 구성과 단일 IPv4 Ubuntu VM을 전제로 한다. 작성 시 실제 VM에 K3s를 설치하거나 요청을 실행하지 않았으므로, 아래 출력은 확인할 결과이지 실측 기록은 아니다. 버전이나 설정이 다르면 설치 전 해당 릴리스의 문서를 다시 확인하자.

Pod·Deployment의 자세한 동작은 [쿠버네티스 워크로드](/k8s/kubernetes-workloads/), Service·Ingress·CNI의 차이는 [쿠버네티스 네트워킹](/k8s/kubernetes-networking/)을 참고한다. 이 글은 개념을 반복하기보다 **K3s가 기본으로 무엇을 준비하고 그 위에서 한 요청이 어떻게 연결되는지**에 초점을 맞춘다.

---

## 1. K3s는 언제 선택할까?

K3s는 별도의 Kubernetes API를 만든 도구가 아니라 Kubernetes 배포판이다. Kubernetes 리소스를 그대로 사용하면서, 제어 구성요소와 컨테이너 런타임·네트워크 등 클러스터에 필요한 여러 부분을 함께 제공한다. 설치와 기본 구성이 간결해 단일 서버 실습, 홈랩, 엣지 환경에서 검토할 만하다. 다만 **작게 시작할 수 있다는 말이 백업·보안·고가용성이 자동으로 해결된다는 뜻은 아니다.**[^1]

| 선택지 | 무엇을 제공하나 | 잘 맞는 출발점 |
|---|---|---|
| **K3s** | Kubernetes 배포판. 기본 런타임과 네트워크, DNS, Ingress 등의 구성요소를 함께 제공 | Linux VM이나 엣지 장비에서 지속적으로 돌아갈 작은 클러스터 |
| **kind** | 컨테이너를 노드로 사용하는 로컬 Kubernetes 클러스터 생성 도구 | 개발 PC나 CI에서 만들고 버리는 테스트 클러스터 |
| **kubeadm** | Kubernetes 클러스터 부트스트랩을 돕는 도구 | 노드·런타임·네트워크 등의 구성을 직접 선택하고 관리하려는 경우 |

셋은 같은 종류의 제품을 나란히 비교한 것이 아니다. 특히 kubeadm 자체가 완성된 배포판의 모든 구성요소를 대신하는 것은 아니다. kind는 Docker 등의 컨테이너 런타임을 이용해 로컬 클러스터를 만들지만, **K3s의 기본 런타임은 containerd이므로 이 실습에 Docker를 먼저 설치할 필요는 없다.**[^2]

kind·kubeadm·minikube 등의 전체 비교는 [쿠버네티스 아키텍처 글의 클러스터 구성 옵션](/k8s/kubernetes-architecture/#7-클러스터-구성-옵션)에서 살펴볼 수 있다.

## 2. Server 한 대 안에는 무엇이 있을까?

아래 공식 그림의 왼쪽은 K3s Server, 오른쪽은 별도 Agent를 보여준다. Server에는 API Server·스케줄러·컨트롤러와 저장소 계층이 있고, 두 노드 모두 기본적으로 kubelet·containerd·네트워크 구성요소를 실행한다. Agent가 반드시 있어야 하는 것은 아니다. **이 글의 실습은 왼쪽 Server 한 대에서 제어 구성요소와 애플리케이션 파드를 함께 실행한다.**[^3]

![K3s Server의 API Server·스케줄러·Kine과 Server 및 Agent의 kubelet·containerd·Flannel 구성을 비교한 공식 구조도](/assets/images/k8s/official-k3s-server-agent-architecture.webp)

[그림 크게 보기](/assets/images/k8s/official-k3s-server-agent-architecture.webp)

*출처: K3s Project Authors, [K3s Architecture](https://docs.k3s.io/architecture) · [고정된 원본 SVG — K3s 공식 랜딩 저장소](https://github.com/k3s-io/k3s-io.github.io/blob/2cde13fea82c6015209c4e9868bd158aa60f5468/static/img/how-it-works-k3s-revised.svg) · [Apache-2.0 라이선스 전문](/assets/licenses/apache-2.0.txt) · 원본 SVG를 1,400px 폭의 WebP로 변환하고 투명 부분을 흰색으로 처리*

### 2.1 Server와 Agent

- **Server**는 Kubernetes API 요청을 받고 클러스터의 원하는 상태를 조정한다. 특별히 Agent 기능을 끄지 않은 기본 구성에서는 자신도 파드를 실행할 수 있다.
- **Agent**는 Server에 등록해 파드를 실행하지만, 제어 구성요소나 클러스터 데이터스토어를 직접 실행하지 않는다. 노드를 추가하면 워크로드를 여러 머신에 배치할 수 있다.
- 기본 단일 Server 구성은 **내장 SQLite**를 데이터스토어로 사용한다. 그림의 Kine은 SQL 데이터스토어를 Kubernetes 저장소 인터페이스에 연결하는 계층이다. Server 한 대가 멈추면 제어 영역도 함께 멈추므로 이것을 고가용성이라고 부를 수는 없다. 운영에서 제어 영역의 가용성이 중요하다면 별도의 [고가용성 설계](https://docs.k3s.io/datastore/ha-embedded)와 복구 계획이 필요하다.[^3]

### 2.2 기본 구성요소의 역할

| 구성요소 | 기본 역할 | 알아둘 경계 |
|---|---|---|
| **containerd** | 컨테이너 이미지와 실행을 관리 | Docker 데몬과 동일한 것은 아니다 |
| **Flannel** | 파드 네트워크를 구성 | 네트워크 정책은 별도 정책 컨트롤러의 역할도 살펴야 한다 |
| **CoreDNS** | 클러스터 내 서비스 이름을 해석 | 외부 DNS나 모든 네트워크 장애를 해결하지는 않는다 |
| **Traefik** | Ingress 규칙을 읽고 HTTP 요청을 라우팅 | Ingress 리소스만 만든다고 다른 컨트롤러까지 자동으로 생기는 것은 아니다 |
| **ServiceLB** | `LoadBalancer` Service의 포트를 노드에서 받도록 구성 | 기본 Traefik은 노드의 80·443 포트를 사용한다 |
| **local-path-provisioner** | 요청한 PVC에 노드 로컬 스토리지를 동적으로 제공 | 데이터가 다른 노드에 자동 복제되거나 백업되지는 않는다 |
| **metrics-server** | Kubernetes 자원 메트릭을 제공 | 장기 보관용 모니터링 시스템을 대신하지 않는다 |

기본 설정에서는 Traefik의 Service가 `LoadBalancer`이고 ServiceLB가 이를 노드에 연결한다. 따라서 다른 웹 서버가 이미 80·443 포트를 쓰거나 방화벽이 차단하면 실습 결과가 달라질 수 있다. 클라우드의 관리형 로드 밸런서가 자동으로 생성된다는 뜻도 아니다.[^4]

**Gateway API와 Ingress도 구분하자.** 이 글의 K3s v1.37 계열은 기본적으로 Gateway API의 안정 채널 CRD를 설치하지만, 기본 Traefik의 Gateway provider는 별도로 활성화해야 한다. CRD가 존재하는 것만으로 Gateway가 트래픽을 처리한다는 뜻은 아니다. 아래 실습은 Gateway API가 아니라 **Kubernetes Ingress**를 사용한다.[^4]

## 3. 실습 전에 준비할 것

> **주의** — 기존 K3s나 다른 Kubernetes 클러스터가 없는, 삭제해도 되는 전용 Ubuntu VM에서만 실행한다. 설치 스크립트는 관리자 권한으로 시스템 서비스와 네트워크 구성을 변경한다. 운영 서버, 개인 PC의 기존 클러스터, 다른 사람이 쓰는 VM에는 그대로 적용하지 않는다.

| 항목 | 이 글의 전제 |
|---|---|
| OS | systemd가 동작하는 Ubuntu 24.04 이상, 단일 IPv4 Linux VM |
| 자원 | 실습 권장값으로 2 vCPU·4 GiB RAM·20 GB 디스크. K3s 자체의 공식 Server 최소값은 2코어·2 GB이며 워크로드 자원은 별도다 |
| 권한 | VM에 로그인할 수 있고 `sudo`를 사용할 수 있음 |
| 네트워크 | GitHub와 필요한 컨테이너 이미지 레지스트리에 나가는 HTTPS·DNS 접근 가능 |
| 포트 | VM의 TCP 80·443·6443이 다른 서비스와 충돌하지 않음 |
| 노출 | 실습 VM의 네트워크를 신뢰된 범위로 제한하고, API 6443과 웹 포트를 인터넷 전체에 열지 않음 |

VM에서 사용 중인 포트를 먼저 확인한다. 아무것도 출력되지 않으면 아래 포트를 점유한 리스너가 보이지 않는 것이다. 출력이 있으면 어떤 서비스인지 확인하고 전용 VM을 다시 준비한다.

```bash
sudo ss -lntp | grep -E ':(80|443|6443)[[:space:]]' || true
```

`ufw`나 클라우드 방화벽이 켜져 있다면 무작정 끄지 말고, 실습 범위에서 필요한 통신만 허용한다. 노드를 추가할 때는 API Server와 CNI 백엔드에 필요한 노드 간 포트가 더 생긴다. 특히 기본 Flannel VXLAN의 UDP 8472는 인터넷에 노출하지 않는다. Pod·Service CIDR이 기존 네트워크와 겹치지 않는지도 사전에 확인한다.[^5]

## 4. 단일 Server 설치와 기본 상태 확인

### 4.1 버전을 고정해 설치

아래는 공식 저장소의 **해당 릴리스 커밋에 고정된 설치 스크립트**를 내려받고, 설치할 K3s 버전도 명시하는 방법이다. 먼저 셸 문법과 스크립트 내용을 확인한 뒤 실행한다. `sh -n`은 문법 검사일 뿐 안전성을 보증하지 않는다. 인터넷에서 내려받은 스크립트를 `sudo`로 실행하는 것이므로 출처와 변경 내용을 확인할 수 없는 환경에서는 실행하지 않는다.[^6]

```bash
curl -fsSL 'https://raw.githubusercontent.com/k3s-io/k3s/77c474604bef328a4fd421fd5161c9ab3acedf32/install.sh' -o install-k3s.sh
sh -n ./install-k3s.sh
less install-k3s.sh
sudo env INSTALL_K3S_VERSION='v1.37.3+k3s1' sh ./install-k3s.sh
```

설치 스크립트는 K3s를 systemd 서비스로 설정한다. 다음 명령은 실행 중인 버전과 노드, 기본 구성요소를 확인한다.

```bash
sudo k3s --version
sudo systemctl status k3s --no-pager
sudo k3s kubectl get nodes -o wide
sudo k3s kubectl get pods -n kube-system -o wide
sudo k3s kubectl get svc -n kube-system traefik
sudo k3s kubectl get ingressclass
```

노드가 `Ready`이고 Traefik·CoreDNS 등 필요한 파드가 준비될 때까지 기다린다. 설치 직후에는 이미지 다운로드나 Helm 설치 Job 때문에 잠시 준비 중일 수 있다. `helm-install-*` Job이 `Completed`인 것은 정상적인 완료 상태다. 예제는 기본 IngressClass인 **`traefik`**을 사용하므로 마지막 명령에서 확인한다. 클래스가 다르거나 Traefik을 비활성화한 환경이라면 아래 명령을 그대로 적용하지 않는다.

`sudo k3s kubectl`은 K3s가 만든 관리자 kubeconfig를 사용한다. 편하다는 이유로 `/etc/rancher/k3s/k3s.yaml`을 모든 사용자가 읽을 수 있게 바꾸지 말자. 그 파일의 자격 증명은 클러스터에 대한 관리자 권한을 부여한다.[^6]

### 4.2 설정 파일과 패키지 구성요소

지속할 K3s 설정은 `/etc/rancher/k3s/config.yaml`과 관련 설정 파일로 관리하는 편이 설치 스크립트 인자에만 의존하는 것보다 확인하기 쉽다. 설치 스크립트에 전달한 인자나 환경변수는 재실행 시 다시 지정하지 않으면 기존 값이 사라질 수 있지만, 별도의 설정 파일은 설치 스크립트가 관리하지 않는다.[^7]

K3s가 관리하는 `/var/lib/rancher/k3s/server/manifests/traefik.yaml`을 직접 수정하면 재시작 때 기본값으로 덮어써질 수 있다. Traefik 설정은 별도의 `HelmChartConfig`로 관리하고, 이미 같은 설정이 있다면 중복 생성하지 않는다. 특히 이 글의 릴리스처럼 Traefik chart v40 이후에서는 Service 유형 설정 키가 `service.type`이 아니라 **`service.spec.type`**이다. 예전 키를 그대로 쓰면 설정이 무시되고 `LoadBalancer`로 남을 수 있으므로 업그레이드 전에 릴리스별 차이를 확인하자.[^4]

## 5. Deployment → Service → Ingress 실습

이제 `k3s-demo` 네임스페이스에 NGINX 한 개를 배포한다. 전용 VM에서 처음 실행한다는 전제이므로 같은 이름의 네임스페이스가 이미 있다면 내용을 먼저 확인하고 사용하지 않는다.

### 5.1 웹 파드와 내부 Service 만들기

```bash
sudo k3s kubectl create namespace k3s-demo
sudo k3s kubectl -n k3s-demo create deployment web --image=nginx:1.31.2-alpine
sudo k3s kubectl -n k3s-demo expose deployment web --port=80 --target-port=80
sudo k3s kubectl -n k3s-demo rollout status deployment/web --timeout=180s
sudo k3s kubectl -n k3s-demo get pods,svc,endpointslices
```

Deployment는 원하는 파드 수를 유지하고, `web` Service는 그 파드를 찾기 위한 안정적인 서비스 이름과 포트를 제공한다. `rollout status`가 완료되고 `web` 파드가 준비된 뒤 EndpointSlice에 대상이 나타나는지 확인한다. `ImagePullBackOff`가 보이면 먼저 이미지 레지스트리 접근과 태그를 확인한다.

예제의 이미지 태그는 실습 재현을 위한 선택이다. 태그도 변경될 수 있으므로 운영 환경에서는 이미지의 신뢰 출처와 취약점을 검토하고 필요한 경우 digest로 고정한다. 자세한 워크로드와 프로브 설정은 [쿠버네티스 워크로드 글](/k8s/kubernetes-workloads/)을 참고한다.

### 5.2 Ingress를 만들고 요청 보내기

`demo.k3s.test`라는 실습용 호스트 이름을 `web:80`에 연결한다. `.test`는 이 예제의 이름일 뿐 실제 DNS 등록이 아니다. 명령의 `--class=traefik`은 앞에서 확인한 기본 IngressClass를 가리킨다.[^8]

```bash
sudo k3s kubectl -n k3s-demo create ingress web \
  --class=traefik \
  --rule='demo.k3s.test/*=web:80'
sudo k3s kubectl -n k3s-demo get ingress web
sudo k3s kubectl -n k3s-demo describe ingress web
```

이제 **VM 안에서**, 단일 IPv4 노드의 내부 IP를 가져와 `curl`로 요청한다. `--resolve`는 이 요청에만 호스트 이름과 IP를 연결하므로 DNS나 `/etc/hosts`를 수정하지 않는다. `--noproxy '*'`는 환경에 설정된 프록시를 우회해 VM에 직접 접속한다.

```bash
NODE_IP="$(sudo k3s kubectl get nodes -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')"
printf 'Node IP: %s\n' "$NODE_IP"
curl --noproxy '*' -fsS --resolve "demo.k3s.test:80:${NODE_IP}" http://demo.k3s.test/
```

준비가 끝났다면 NGINX 환영 페이지의 HTML에 `Welcome to nginx!`가 보인다. IP가 비어 있거나 여러 주소가 반환되는 환경에서는 이 단일 IPv4 예제를 그대로 사용하지 말고 `kubectl get nodes -o wide`로 접근할 주소를 확인한다. 이는 HTTP 실습이므로 TLS·인증이 없고, 외부 서비스 운영 예제로 사용해서는 안 된다.

### 5.3 요청이 지나가는 논리적 경로

```text
curl (Host: demo.k3s.test)
  → VM의 80 포트 / ServiceLB
  → Traefik Ingress 컨트롤러
  → Ingress가 참조하는 web Service와 준비된 엔드포인트
  → NGINX Pod
```

이것은 리소스의 **논리적 연결**이다. Traefik은 Ingress의 백엔드 Service와 EndpointSlice를 보고 파드를 선택할 수 있으므로, 모든 설정에서 패킷이 반드시 Service의 ClusterIP를 경유한다고 생각하면 안 된다. 반대로 `web` Service가 준비되어 있어도 Traefik·IngressClass·호스트 규칙·노드 포트 중 하나가 맞지 않으면 외부 요청은 실패한다.[^4][^9]

## 6. 안 될 때는 어디부터 볼까?

| 증상 | 먼저 확인할 것 |
|---|---|
| 노드가 `NotReady` | `systemctl status k3s`, K3s 서비스 로그, 노드의 디스크·네트워크 |
| 파드가 `Pending` | 노드 자원, 스케줄링 조건, `describe pod`의 Events |
| `ImagePullBackOff` | 이미지 태그, 레지스트리 접근·인증, DNS·프록시 |
| `web` Service의 엔드포인트가 없음 | 파드 준비 상태, Service 셀렉터, EndpointSlice |
| 연결이 안 되거나 HTTP 404 | 노드 IP·80 포트·방화벽, Traefik 준비 상태, IngressClass·Host·경로 |
| HTTP 503 | 준비된 백엔드가 있는지, Service 포트와 EndpointSlice가 맞는지 확인 |

상태와 Events를 함께 살펴보면 어느 계층에서 멈췄는지 구분하기 쉽다. 아래 명령은 관찰용이며, 오류 메시지에 따라 관련 리소스를 더 좁혀 본다.

```bash
sudo journalctl -u k3s -n 100 --no-pager
sudo k3s kubectl -n kube-system get pods,svc
sudo k3s kubectl -n k3s-demo get pods,svc,ingress,endpointslices
sudo k3s kubectl -n k3s-demo describe deployment web
sudo k3s kubectl -n k3s-demo describe ingress web
sudo k3s kubectl -n k3s-demo get events --sort-by=.lastTimestamp
```

404나 503만으로 원인을 단정할 수는 없다. 예를 들어 404는 호스트 불일치 외에도 잘못된 경로의 결과일 수 있다. 먼저 요청한 `Host`와 Ingress 규칙을 맞춰 보고, 그 다음 백엔드 파드와 엔드포인트를 확인하자.

## 7. 실습 정리와 운영 전 체크리스트

### 7.1 실습 리소스만 삭제

다음 명령은 **`k3s-demo` 네임스페이스 안의 모든 리소스**를 삭제한다. PVC 삭제는 PV의 반환 정책에 따라 외부 저장소의 실제 데이터도 삭제할 수 있다. 다른 워크로드나 보존할 PVC를 넣었다면 실행하지 않는다. 네임스페이스 삭제는 K3s 설치 자체를 제거하지 않는다.

```bash
sudo k3s kubectl delete namespace k3s-demo
```

### 7.2 VM의 K3s까지 제거할 때

> **데이터 삭제 주의** — 아래 명령은 해당 Server의 K3s를 제거하면서 실행 중인 파드를 중지하고 로컬 데이터스토어, 노드 구성, Local Storage의 영구 볼륨 데이터를 삭제한다. 외부 데이터스토어나 외부 PV 데이터는 자동으로 지워지지 않는다. **버려도 되는 실습 VM에서만**, 보존할 데이터가 없다는 것을 확인한 뒤 실행한다.[^10]

```bash
sudo /usr/local/bin/k3s-uninstall.sh
```

### 7.3 실제 서비스로 옮기기 전

- **가용성**: 단일 Server·SQLite는 장애 시 제어 영역의 단일 실패 지점이다. 고가용성이 필요하면 Server 수, 데이터스토어, 등록 주소와 복구 절차를 함께 설계한다.
- **백업과 복원**: 데이터스토어 백업뿐 아니라 Server 토큰, 설정, 애플리케이션의 영구 볼륨 데이터를 각각 보호하고 복원을 실제로 연습한다. 로컬 볼륨은 노드에 묶인다.[^11]
- **네트워크와 권한**: API Server·노드 간 포트·Ingress를 필요한 범위에만 노출한다. kubeconfig, 조인 토큰, 이미지 레지스트리 자격 증명과 RBAC도 관리 대상이다.
- **업그레이드**: 릴리스 노트와 Kubernetes 버전 호환성, 포함된 Traefik chart의 변경 사항을 확인하고 백업·롤백 계획을 마련한다. 설치 스크립트 재실행 시 기존 인자가 사라질 수 있다는 점도 놓치지 않는다.
- **LLM·GPU**: K3s 설치만으로 GPU 모델이 실행되지는 않는다. GPU 드라이버·컨테이너 런타임 설정·device plugin과 모델에 맞는 자원이 별도로 필요하다. 모델 서비스의 선택지는 [KServe 글](/k8s/kserve-llm-inference-kubernetes/)에서 이어서 다룬다.
- **폐쇄망**: 설치 바이너리뿐 아니라 K3s 구성요소와 워크로드 이미지도 미리 준비해야 한다. 레지스트리와 이미지 배포 방법은 [공식 Air-Gap Install](https://docs.k3s.io/installation/airgap)을 기준으로 설계한다.

## 마무리

K3s는 Kubernetes를 대신하는 다른 API가 아니라 **작게 시작하기 쉬운 Kubernetes 배포판**이다. 이 글에서는 Server 한 대가 클러스터를 제어하면서 파드도 실행하고, ServiceLB와 Traefik이 웹 요청을 Ingress 규칙에 연결하는 과정을 살펴봤다.

실습이 끝나면 각 리소스를 `get`·`describe`로 다시 확인해 보자. 운영 환경에서는 단일 노드의 편의성보다 장애 시 복구, 데이터 보존, 노출 범위와 버전 호환성이 먼저다.

## 참고 자료

[^1]: [K3s Documentation](https://docs.k3s.io/) · [K3s Quick-Start Guide](https://docs.k3s.io/quick-start)
[^2]: [kind 공식 소개](https://kind.sigs.k8s.io/) · [Kubernetes kubeadm 문서](https://kubernetes.io/docs/reference/setup-tools/kubeadm/)
[^3]: [K3s Architecture: Servers and Agents](https://docs.k3s.io/architecture) · [K3s Datastore](https://docs.k3s.io/datastore)
[^4]: [K3s Networking Services: Traefik, Gateway API, ServiceLB](https://docs.k3s.io/networking/networking-services) · [v1.37.3+k3s1 릴리스](https://github.com/k3s-io/k3s/releases/tag/v1.37.3%2Bk3s1)
[^5]: [K3s Requirements: Hardware and Networking](https://docs.k3s.io/installation/requirements)
[^6]: [K3s Quick-Start Guide](https://docs.k3s.io/quick-start) · [K3s Cluster Access](https://docs.k3s.io/cluster-access) · [v1.37.3+k3s1 릴리스](https://github.com/k3s-io/k3s/releases/tag/v1.37.3%2Bk3s1)
[^7]: [K3s Configuration Options](https://docs.k3s.io/installation/configuration) · [Managing Packaged Components](https://docs.k3s.io/installation/packaged-components)
[^8]: [kubectl create ingress 레퍼런스](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_create/kubectl_create_ingress/) · [Traefik chart의 IngressClass 기본값](https://github.com/k3s-io/k3s-charts/blob/main/charts/traefik/42.4.101%2Bup42.4.1/values.yaml)
[^9]: [Traefik Kubernetes Ingress Provider](https://doc.traefik.io/traefik/reference/install-configuration/providers/kubernetes/kubernetes-ingress/)
[^10]: [Uninstalling K3s](https://docs.k3s.io/installation/uninstall)
[^11]: [K3s Backup and Restore](https://docs.k3s.io/datastore/backup-restore) · [K3s Volumes and Storage](https://docs.k3s.io/add-ons/storage)
