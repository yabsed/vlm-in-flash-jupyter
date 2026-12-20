# SSD 처리량 포화를 고려한 타일 기반 선택적 가중치 로딩

(Tile-Based Selective Weight Loading under SSD Throughput Saturation)

<style>
.markdown-preview table th:first-child,
.markdown-preview table td:first-child,
.markdown-preview table .katex {
  white-space: nowrap;
}
.markdown-preview table th,
.markdown-preview table td {
  vertical-align: middle;
}
.report-figure {
  width: 80%;
  max-width: 560px;
  margin: 1.1em auto;
  break-inside: avoid;
  page-break-inside: avoid;
}
.report-figure--wide {
  width: 90%;
  max-width: 680px;
}
.report-figure img {
  display: block;
  width: 100%;
  height: auto;
  margin: 0 auto;
}
.report-figure figcaption {
  margin-top: 0.4em;
  font-size: 0.85em;
  line-height: 1.45;
  text-align: left;
}
@media print {
  .report-figure {
    width: 70%;
    max-width: 125mm;
    margin: 0.6em auto;
  }
  .report-figure--wide {
    width: 68%;
    max-width: 140mm;
  }
  .markdown-preview table {
    break-inside: avoid;
    page-break-inside: avoid;
  }
}
</style>

## 국문초록

휴대용 기기에서 대형 언어 모델이나 시각-언어 모델(VLM)을 실행할 때에는 DRAM에 올리지 못한 가중치를 플래시에 두고, 입력마다 중요한 행만 선택하여 읽는 방법이 쓰인다. SSD의 처리량은 요청 크기가 커질수록 증가하다가 포화되므로, 같은 수의 행을 읽더라도 선택한 행이 얼마나 연속되어 있는지에 따라 읽기 시간이 달라진다. Yang 등의 Neuron Chunking은 이 점을 반영하여 greedy 선택 방법(본 논문의 Chunk Greedy)과 추정 읽기 시간 대비 중요도의 비율을 최대화하는 행 선택 문제를 제안하였다.

본 논문은 이 문제가 행 수의 상한만 제약하기 때문에 단일 연속 구간이 항상 최적해가 됨을 보이고, 정확히 $R$개의 행을 선택하는 문제로 바꾼다. 이어서 포화 전환점을 기준으로 연속 구간의 읽기 시간을 두 직선으로 근사한 two-line 지연 모델을 도입한다. 이를 바탕으로 동적계획법과 Dinkelbach 방법으로 최적 mask를 구하는 Global DP와, 일정 길이의 타일을 단위로 행을 선택하는 Tiles를 제시한다. 또한 선택한 모든 구간의 길이가 전환점 이상이면 추정 읽기 시간이 최소가 되므로, 중요도 상위 $R$개 행(Top-$R$) 대비 중요도 보존율이 곧 최적 목적함수 값에 대한 비율 하한이 됨을 보인다.

노트북과 Jetson Orin Nano의 두 SSD에서 two-line 모델은 측정된 구간 읽기 시간을 작은 오차(평가 MAPE 3.4%, 5.3%)로 근사하였다. 이 지연 모델 아래에서 타일 길이를 전환점 이상으로 둔 Tiles는 Chunk Greedy와 함께 Global DP 최적 곡선과 거의 겹쳤으며, 타일 길이를 줄일수록 곡선이 이동하여 Top-$R$에 수렴하였다. 실제 SSD 측정에서도 두 방법의 읽기 시간은 비슷하였으나 행렬당 선택 시간이 0.2–2.6 ms에서 0.01–0.08 ms로 줄어 전체 시간이 단축되었다. 이어서 이를 LLaVA-OneVision-Qwen2-0.5B의 모든 선형 projection에 적용한 결과, 두 방법의 영상 질문 정확도와 읽기 시간은 비슷하였으나 프레임당 선택 시간이 71–107 ms에서 2–7 ms로 줄어, Tiles는 세 예산 모두에서 전체 행을 읽을 때보다 짧은 로딩 시간을 유지하였다.

**주요어: 선택적 가중치 로딩, SSD 처리량 포화, activation sparsification, 동적계획법, 분수 계획법, on-device 추론**

## 제 1 장 서론

### 제 1 절 연구 배경

휴대용 기기에서 대형 언어 모델(LLM)이나 시각-언어 모델(VLM)을 실행할 때에는 DRAM 용량이 모델 전체를 담기에 부족한 경우가 많다. 이에 가중치를 플래시에 저장해 두고, 입력마다 중요할 것으로 예상되는 행만 선택하여 DRAM으로 읽어 오는 방법이 연구되어 왔다 [1]. 영상을 프레임 단위로 처리하는 VLM에서는 행을 선택하고 읽는 일이 프레임마다 모든 가중치 행렬에서 반복된다.

플래시에서 행을 읽는 시간은 읽는 양뿐 아니라 선택한 행들의 배치에도 좌우된다. SSD의 처리량은 요청 크기가 커질수록 증가하다가 일정 크기에서 포화되므로 [2], 같은 수의 행을 읽더라도 행들이 연속되어 있을수록 읽기 시간이 짧다. Yang 등 [3]의 Neuron Chunking은 연속 구간의 길이별 읽기 시간을 측정하고, 추정 읽기 시간 대비 중요도가 높은 후보 구간부터 고르는 greedy 방법(이하 **Chunk Greedy**)을 제안하였다.

본 논문은 Neuron Chunking의 다음 두 가지 한계에서 출발한다.

- **문제의 최적해**: Neuron Chunking이 제안한 최적화 문제는 행 수의 상한만 제약한다. 이 경우 단일 연속 구간이 항상 최적해가 되어, 행 예산을 채우는 여러 구간의 선택을 평가하는 기준이 되지 못한다.
- **선택 시간**: Chunk Greedy는 여러 길이와 위치의 후보 구간에 점수를 매기고 정렬한다. $896\times896$ 가중치 행렬에서 행 절반을 고르는 데 노트북은 1.04 ms, Jetson Orin Nano는 0.92 ms가 걸렸고, 그 행들을 SSD에서 읽는 데에는 각각 0.38 ms, 0.52 ms가 걸렸다(4.3절).

### 제 2 절 연구 내용

본 논문의 내용은 다음과 같다.

1. Neuron Chunking 문제의 최적해가 단일 연속 구간임을 보이고(3.1절), 정확히 $R$개의 행을 선택하는 문제로 다시 정의한다(3.2절).
2. 포화 전환점을 기준으로 연속 구간의 읽기 시간을 두 직선으로 근사한 two-line 지연 모델을 도입하고, 구간 벡터의 합을 이용해 고정된 행 예산에서 추정 읽기 시간이 최소가 되는 조건을 보인다(3.3절).
3. Dinkelbach 방법으로 비율 최대화 문제를 고정된 $q$에 대한 선형 목적함수 문제로 바꾸고(3.4절), 각 단계를 동적계획법으로 풀어 최적 mask를 구하는 Global DP를 제시한다(3.5절).
4. 일정 길이의 타일을 단위로 행을 선택하는 Tiles를 제안한다. 계산 시간은 평균 $O(N)$이다(3.6절).
5. 선택한 모든 구간의 길이가 전환점 이상이면 추정 읽기 시간이 최소가 되므로, 중요도 상위 $R$개 행(Top-$R$) 대비 중요도 보존율이 최적 목적함수 값에 대한 비율 하한이 됨을 보인다(3.7절).

실험은 노트북과 Jetson Orin Nano의 두 장치에서 수행하였으며, 결과는 다음과 같다.

- **지연 모델**: 두 장치의 SSD 구간 읽기 시간에 적합한 two-line 모델(전환점 208 KiB, 636 KiB)이 평가 자료를 각각 MAPE 3.4%, 5.3%로 근사하였다.
- **최적해와의 비교**: 적합된 지연 모델 아래에서 타일 길이를 전환점 이상으로 둔 Tiles는 Chunk Greedy와 함께 Global DP 최적 곡선과 거의 겹쳤고, 타일 길이를 줄일수록 Top-$R$에 수렴하였다.
- **단일 행렬의 시간**: 실제 SSD 읽기 시간은 두 방법이 비슷하였으나, 행렬당 선택 시간이 0.2–2.6 ms에서 0.01–0.08 ms로 줄어 전체 시간이 단축되었다.
- **VLM 적용**: LLaVA-OneVision-Qwen2-0.5B의 168개 projection에서 두 방법의 영상 질문 정확도와 프레임당 읽기 시간은 비슷하였다. 그러나 프레임당 선택 시간이 71–107 ms로 누적된 Chunk Greedy는 예산이 클 때 모든 행을 읽을 때보다 로딩 시간이 길어진 반면, Tiles는 선택 시간이 2–7 ms에 그쳐 모든 조건에서 더 짧은 로딩 시간을 보였다.

### 제 3 절 논문의 구성

2장에서는 SSD의 처리량 포화 특성을 살펴본 뒤 행 선택 mask의 중요도와 추정 읽기 시간을 정의하고, Neuron Chunking의 목적함수와 선택 방법을 정리한다. 3장에서는 문제를 다시 정의하고 two-line 모델, Global DP, Tiles와 시간당 중요도의 하한을 제시한다. 4장에서는 두 장치의 SSD에 지연 모델을 적합하고, 지연 모델과 실제 SSD에서 행 선택 방법들을 비교한 뒤 VLM 전체에 적용하여 정확도와 프레임당 로딩 시간을 평가한다. 5장에서 결론을 맺는다. 실험을 재현하는 자료는 부록에 정리하였다.

## 제 2 장 배경

이 장에서는 먼저 SSD의 처리량이 요청 크기에 따라 포화되는 특성을 살펴보고(2.1절), 이를 바탕으로 플래시에 저장된 가중치 행렬에서 읽을 행을 선택하는 문제를 정의한다. 2.2절과 2.3절에서는 읽을 행을 나타내는 이진 mask와 연속 구간 분할을 도입하고, 2.4절과 2.5절에서는 각각 중요도와 추정 읽기 시간을 정의한다. 이어서 2.6절에서는 중요도와 추정 읽기 시간을 결합한 행 선택의 목적함수를, 2.7절에서는 Neuron Chunking의 greedy 선택 방법인 Chunk Greedy를 정리한다.

### 제 1 절 SSD의 처리량 포화

Jeong 등 [2]의 연구 결과에 따르면, 플래시 메모리는 HDD와 달리 물리적 위치와 무관하게 데이터를 빠르게 접근할 수 있기 때문에, 랜덤 접근에서 균일하고 빠른 속도를 제공하는 장점이 있다. 그러나 단일 플래시 메모리의 지속 읽기·쓰기 속도는 HDD에 비해 느린데, 이를 보완하기 위해 대부분의 SSD는 다중 채널(multichannel) 및 다중 웨이(multiway) 구조를 채택한다(그림 2.1 왼쪽).

<figure class="report-figure report-figure--wide">
  <div style="display:flex; gap:16px; align-items:center; justify-content:center;">
    <div style="flex:1.064;"><img src="figures/background/ssd_architecture.png" alt="SSD의 m-channel, n-way 구조"></div>
    <div style="flex:0.766;"><img src="figures/background/ssd_throughput.png" alt="요청 크기에 따른 SSD와 HDD의 순차 및 랜덤 처리량"></div>
  </div>
  <figcaption><em>그림 2.1: SSD의 병렬 구조와 요청 크기별 처리량. 왼쪽은 <i>m</i>-channel, <i>n</i>-way 구조이고, 오른쪽은 요청 크기에 따른 SSD와 HDD의 순차(seq)·랜덤(rand) 처리량((a) 쓰기, (b) 읽기)이다. 출처: Jeong 등 [2]의 Fig. 4, Fig. 6.</em></figcaption>
</figure>

해당 연구진은 IOMeter를 이용해 HDD와 SSD가 처리하는 요청 크기(request size)에 따라 처리량(throughput, 단위 시간당 처리 용량)이 어떻게 변화하는지를 측정하였다(그림 2.1 오른쪽). SSD의 읽기와 순차 쓰기 작업 모두에서, 요청 크기가 증가할수록 처리량이 증가하다가 특정 크기를 넘어가면 증가를 멈추는 현상이 발견되었다. 이는 요청 크기가 커짐에 따라 SSD가 다중 채널을 병렬적으로 사용하여 채널 활용도를 최대화한 상태에 도달하기 때문이다.

또한 연구진은 SSD의 쓰기와 읽기 작업에서 이러한 처리량 포화(throughput saturation) 현상이 어떻게 달라지는지를 분석하였다. 쓰기 작업(a)에서는 순차 접근이 랜덤 접근보다 높은 처리량을 보였다. 반면 읽기 작업(b)에서는 순차 접근과 랜덤 접근이 비슷한 요청 크기에서 포화되었고, 포화 상태의 처리량 수준도 유사하였다.

### 제 2 절 선택적 행 로딩

휴대용 기기에서 LLM이나 VLM을 실행할 때 DRAM이 부족하면 가중치를 플래시에 저장해 두고, 입력마다 필요한 행만 읽어 오는 activation sparsification을 사용한다 [1]. 입력 채널이 $N$개, 출력 채널이 $D$개인 선형 projection에서 입력 채널 $i$에 곱해지는 가중치 벡터 $w_i\in\mathbb R^D$가 가중치 행렬의 $i$번째 행으로 플래시에 저장되어 있다고 하자. 읽을 행을 선택 mask $M=(M_0,\ldots,M_{N-1})\in\{0,1\}^N$으로 나타내어 $M_i=1$인 행만 읽으면, 입력 $x=(x_0,\ldots,x_{N-1})\in\mathbb R^N$에 대한 출력을 부분합

$$
\hat y=\sum_{i=0}^{N-1}M_ix_iw_i
$$

로 근사할 수 있다. 이는 선택하지 않은 입력 채널을 $0$으로 두고 계산한 값과 같다.

### 제 3 절 연속 구간

플래시에는 가중치 행 $w_0,\ldots,w_{N-1}$이 행 번호 순서대로 연속 저장되어 있으므로, 인접한 행들을 함께 선택하면 플래시 위의 한 연속 구간(chunk)을 이룬다. 이하 시작 행이 $j$이고 길이가 $\ell$인 연속 구간을

$$
C_{j,\ell}=\{j,j+1,\ldots,j+\ell-1\}
\qquad(0\le j\le N-\ell)
$$

로 표기하고, 길이가 $0$인 빈 구간은 $C_{j,0}=\varnothing$으로 둔다. 임의의 mask $M$에서 선택된 행들은 겹치지 않는 최대 연속 구간들로 유일하게 나뉘며, 그 집합을 $\mathcal C(M)$이라 하자 [3]. 예를 들어 $M=(1,1,0,0,1,1,1,1)$이면 $\mathcal C(M)=\{C_{0,2},C_{4,4}\}$이다. 또한 연속 구간 $C$는 그 구간의 행만 $1$이고 나머지는 $0$인 단일 구간 mask와 동일시한다.

### 제 4 절 중요도

행 $i$를 제외할 때 생기는 출력 오차는 $x_iw_i$이므로, 입력 activation의 크기가 큰 채널일수록 출력에 미치는 영향이 크다. 토큰 수가 $H$인 입력에서 토큰 $t$의 채널 $i$ activation을 $a_{t,i}$라 할 때, 행 $i$의 중요도 $v_i$와 mask $M$이 보존하는 중요도 $I(M)$은 다음과 같이 정의한다 [3].

$$
v_i=\frac1H\sum_{t=1}^{H}|a_{t,i}|,
\qquad
I(M)=\sum_{i=0}^{N-1}v_iM_i.
$$

연속 구간 $C$의 중요도는 $I(C)=\sum_{i\in C}v_i$이므로, mask $M$의 중요도는 최대 연속 구간들에 대한 합으로도 쓸 수 있다.

$$
I(M)=\sum_{C\in\mathcal C(M)}I(C).
$$

$I(M)$은 선택한 개별 행 중요도의 합이므로, 같은 행들을 선택하는 한 그 행들이 플래시에서 연속되어 있든 흩어져 있든 같은 값을 갖는다.

### 제 5 절 추정 읽기 시간

<figure class="report-figure report-figure--wide">
  <img src="figures/background/mask_decomposition.png" alt="추정 읽기 시간의 두 성질">
  <figcaption><em>그림 2.2: 추정 읽기 시간의 두 성질. (a) mask $M=(1,1,0,0,1,1,1,1)$은 길이 $2$와 $4$인 두 연속 구간으로 나뉘며, 전체 추정 읽기 시간은 각 구간 읽기 시간의 합 $T[2]+T[4]$이다. (b) 구간 길이 $\ell$이 커질수록 처리량(읽는 용량/읽는 시간)이 증가하다가 포화 지점 이후 일정한 수준으로 수렴한다.</em></figcaption>
</figure>

2.1절에서 본 것처럼 SSD 읽기는 순차 접근과 랜덤 접근이 비슷하게 포화되므로, 여러 연속 구간에 걸쳐 저장된 행들을 읽을 때에는 구간들의 위치보다 각 연속 구간의 크기가 읽기 시간을 좌우한다. 이에 Yang 등 [3]은 각 최대 연속 구간 $C\in\mathcal C(M)$을 하나의 읽기 요청으로 보고, 길이 $\ell$인 구간 하나를 읽는 시간 $T[\ell]$ ($T[0]=0$)을 더하여 전체 추정 읽기 시간 $L(M)$을 정의하였다(그림 2.2(a)).

$$
L(M)
=\sum_{C\in\mathcal C(M)}T[|C|].
$$

여기서 $T[\ell]$은 각 구간 길이 $\ell$에 대해 같은 크기의 chunk를 충분히 많이 읽어 처리량이 안정된 조건에서 측정한다. 단일 구간 $C$의 추정 읽기 시간을 $L(C)=T[|C|]$로 쓰면 $L(M)$은 다음과 같이 구간별 합으로 나타난다.

$$
L(M)=\sum_{C\in\mathcal C(M)}L(C).
$$

2.1절의 처리량 포화에 의해 구간 길이 $\ell$이 커질수록 처리량이 증가하다가 일정 수준으로 수렴하므로(그림 2.2(b)), 행당 평균 읽기 시간 $T[\ell]/\ell$은 감소하다가 포화 크기 이후 일정해진다. 따라서 중요도 $I(M)$과 달리 추정 읽기 시간 $L(M)$은 같은 수의 행을 선택하더라도 짧은 구간 여러 개로 나누어 읽는 것보다 긴 구간으로 모아 읽을 때 작아진다.

### 제 6 절 행 선택의 목적함수

이제 각 mask $M\in\{0,1\}^N$에 대해 중요도 $I(M)$과 추정 읽기 시간 $L(M)$이 정해졌으므로, 주어진 행 예산 $R$에서 어떤 기준을 최대화할지 정해야 한다. 중요도가 가장 큰 $R$개 행을 고르는 **Top-$R$**은 $\|M\|_1=R$에서 $I(M)$만 최대화한다. 그러나 중요한 행들이 플래시상에 불연속적으로 흩어져 있으면 짧은 구간을 여러 번 읽게 되어 $L(M)$이 커지며, 특히 채널 중요도가 고르게 분포하는 VLM에서는 산발적 읽기에 따른 지연이 크다.

Yang 등 [3]의 Neuron Chunking은 중요도와 읽기 시간을 함께 반영하기 위해, 행 예산 $R$ 아래에서 추정 읽기 시간 대비 중요도의 비율을 최대화하는 다음 문제를 제안하였다.

$$
\max_{\substack{M\in\{0,1\}^N\\1\le\|M\|_1\le R}}
\frac{I(M)}{L(M)}.
$$

### 제 7 절 Chunk Greedy

앞 절의 목적함수 $I(M)/L(M)$이 큰 mask를 구하기 위해, Neuron Chunking [3]은 연속 후보 구간의 집합 $\mathcal G$를 만들고 각 후보 $C\in\mathcal G$의 비율 $I(C)/L(C)$를 계산하여 이 값이 큰 순서대로 이미 선택한 행과 겹치지 않고 잔여 예산을 넘지 않는 구간을 고른다. 원 논문은 이 비율을 구간의 utility, 선택 절차를 utility-guided chunk selection이라 부르며, 본 논문에서는 이하 **Chunk Greedy**라 부른다.

행 단위로 환산한 최소·최대 후보 길이를 $\ell_{\min},\ell_{\max}$, 길이 증가 간격을 $\Delta\ell$, 시작 위치의 이동 간격 상한을 $J$라 하면, 후보 집합 $\mathcal G$를 이루는 구간 $C_{j,\ell}$의 $(j,\ell)$ 쌍은 다음과 같다.

$$
\begin{aligned}
\ell&=\ell_{\min}+k\Delta\ell\le\min(\ell_{\max},N),\\
j&=m\min(\ell,J)\le N-\ell,
\end{aligned}
\qquad k,m=0,1,2,\ldots
$$

이 규칙은 $\ell>J$일 때 같은 길이의 후보 간 중첩을 허용한다(그림 2.3). $\ell_{\max}$는 장치의 처리량 포화 지점을 기준으로 정하고, $\ell_{\min}$, $\Delta\ell$, $J$는 탐색의 세밀함과 계산량을 조절하는 매개변수로 사용한다.

<figure class="report-figure report-figure--wide">
  <img src="figures/background/chunk_greedy_candidates.png" alt="Chunk Greedy의 후보 집합 생성">
  <figcaption><em>그림 2.3: Chunk Greedy의 후보 집합 $\mathcal G$ 생성. 길이 $\ell=\ell_{\min}+k\Delta\ell$의 구간을 시작 위치 간격 $J$로 이동하며 중첩 후보들을 구성한다.</em></figcaption>
</figure>

## 제 3 장 문제 정의와 제안 방법

이 장에서는 먼저 Neuron Chunking 문제의 최적해가 단일 연속 구간이 됨을 보이고, 문제를 정확히 $R$개 행을 선택하는 형태로 바꾼다. 이어서 SSD의 처리량 포화를 반영한 two-line 지연 모델을 도입한 뒤, Dinkelbach 방법과 동적계획법으로 최적 mask를 구하는 Global DP, 계산이 가벼운 선택 방법인 Tiles, 그리고 선택한 mask의 시간당 중요도가 최적값의 몇 퍼센트 이상인지 보장하는 하한을 차례로 제시한다.

### 제 1 절 Neuron Chunking 문제의 최적해

2.6절의 Neuron Chunking 문제를 다시 생각해 보자.

$$
\max_{\substack{M\in\{0,1\}^N\\1\le\|M\|_1\le R}}
\frac{I(M)}{L(M)}.
$$

$1\le R\le N$이고, 모든 길이 $1\le\ell\le R$에 대해 $T[\ell]>0$이라 하자.

행 예산 $1\le\|M\|_1\le R$ 아래에서 임의의 최적 mask $M^\star$를 생각하자. $\mathcal C(M^\star)$의 각 구간 $C$에 대해 $L(C)=T[|C|]>0$이므로

$$
\begin{aligned}
\frac{I(M^\star)}{L(M^\star)}
&=
\frac{\sum_{C\in\mathcal C(M^\star)}I(C)}{\sum_{C\in\mathcal C(M^\star)}L(C)}\\
&=
\sum_{C\in\mathcal C(M^\star)}
\underbrace{
\frac{L(C)}{L(M^\star)}
}_{w_C}
\frac{I(C)}{L(C)}
\le
\max_{C\in\mathcal C(M^\star)}\frac{I(C)}{L(C)}.
\end{aligned}
$$

$w_C>0$이고 $\sum_Cw_C=1$이므로, 전체 비율은 각 구간의 비율을 추정 읽기 시간 $L(C)$로 가중한 평균이다. 따라서 가장 큰 구간 비율을 넘을 수 없다.

비율 $I(C)/L(C)$가 가장 큰 구간을 $C^\star\in\mathcal C(M^\star)$라 하자. 단일 구간 mask $C^\star$는

$$
1\le|C^\star|\le\|M^\star\|_1\le R
$$

이므로 행 예산을 만족한다. 앞선 부등식으로부터 $C^\star$의 비율은 $M^\star$의 비율 이상이고, $M^\star$가 최적해이므로 그보다 클 수도 없다. 따라서 $C^\star$도 최적해다.

따라서 단일 연속 구간으로 이루어진 최적해가 존재하며, 원래 문제는 길이가 $R$ 이하인 모든 연속 구간 중 $I(C)/L(C)$를 최대화하는 구간을 찾는 문제가 된다.

$$
\max_{\substack{M\in\{0,1\}^N\\1\le\|M\|_1\le R}}
\frac{I(M)}{L(M)}
=
\max_{\substack{1\le\ell\le R\\0\le j\le N-\ell}}
\frac{I(C_{j,\ell})}{L(C_{j,\ell})}.
$$

오른쪽의 비교 대상은 후보 집합 $\mathcal G$에 한정되지 않는 모든 연속 구간이다.

### 제 2 절 고정된 행 예산에서의 행 선택 문제

앞 절에서 단일 구간이 최적해가 된 이유는 비율이 가장 높은 구간에 다른 구간을 덧붙이면 전체 비율 $I(M)/L(M)$이 낮아지는데, 제약 조건 $1\le\|M\|_1\le R$은 예산 $R$을 다 쓰지 않고 멈추는 것을 허용하기 때문이다. 그러나 예산보다 적은 행만 읽으면 중요도 $I(M)$이 줄어 출력 오차가 커지므로, 실제 선택에서는 주어진 예산을 채우도록 여러 구간을 고르게 된다. 따라서 행 예산을 모두 사용하는 선택을 같은 기준에서 다루기 위해, 본 논문에서는 정확히 $R$개의 행을 선택하는 다음 문제를 정의한다.

$$
\boxed{
\max_{\substack{M\in\{0,1\}^N\\\|M\|_1=R}}
\frac{I(M)}{L(M)}.
}
$$

### 제 3 절 Two-line 지연 모델

<figure class="report-figure report-figure--wide">
  <img src="figures/method/two_line_vectors.png" alt="처리량 포화와 two-line 모델의 구간 벡터 해석">
  <figcaption><em>그림 3.1: 처리량 포화와 two-line 모델의 구간 벡터 해석. (a) 구간 길이가 $\ell_0$ 이상이면 처리량이 포화된다. (b) 이에 대응하는 two-line 모델에서 $|C|<\ell_0$인 구간 벡터는 기울기가 $\alpha$보다 크고, $|C|\ge\ell_0$인 구간 벡터는 원점을 지나는 최소 기울기 $\alpha$ 직선 위에 놓인다. (c) 선택한 행의 합이 예산 $R$이 되도록 구간 벡터들을 더할 때, 길이가 $\ell_0$ 이상인 구간들의 합은 구간 수와 관계없이 최소 추정 읽기 시간 $(R,\alpha R)$에 도달한다.</em></figcaption>
</figure>

SSD의 읽기 처리량은 요청 크기가 커질수록 증가하다가 일정 크기 $\ell_0>0$ 이상에서 포화된다(그림 3.1(a)). 포화 구간의 행당 읽기 시간을 $\alpha>0$, 짧은 요청에서 붙는 절편 계수를 $0\le\lambda\le\alpha$라 두면, 길이 $\ell$행인 연속 구간의 읽기 시간 $T[\ell]$을 다음의 두 직선(two-line) 모델 $T(\ell)$로 근사할 수 있다.

$$
\boxed{
T(\ell)=
\begin{cases}
(\alpha-\lambda)\ell+\lambda\ell_0,
&0<\ell<\ell_0,\\
\alpha\ell,
&\ell\ge\ell_0.
\end{cases}
}
$$

두 직선은 전환점 $\ell=\ell_0$에서 연속이며, 읽을 행이 없을 때에는 $T(0)=0$이라 둔다. 모델의 계수 $\alpha,\lambda$와 전환점 $\ell_0$는 SSD 구간 읽기 시간 측정값에 적합하여 결정한다.

이하 단일 구간 $C$의 추정 읽기 시간을 $L(C)=T(|C|)$로 두고, 각 구간을 (행 수, 추정 읽기 시간) 평면의 벡터 $\bigl(|C|,L(C)\bigr)$로 나타내자(그림 3.1(b)). 벡터의 기울기는 행당 읽기 시간 $L(C)/|C|$이므로 구간이 길어질수록 기울기가 줄어들다가 $|C|\ge\ell_0$에서 원점을 지나는 최소 기울기 직선 $y=\alpha x$ 위에 놓인다.

정확히 $R$개 행을 선택한 mask $M$의 전체 행 수와 추정 읽기 시간은 구간 벡터들의 합

$$
\sum_{C\in\mathcal C(M)}\bigl(|C|,\,L(C)\bigr)=\bigl(R,\,L(M)\bigr)
$$

이다(그림 3.1(c)). 길이 $|C|\le R$인 모든 구간 벡터의 기울기는 길이 $R$인 단일 구간의 기울기 $T(R)/R$ 이상이므로 항상 $L(M)\ge T(R)\ge\alpha R$이 성립한다. 특히 $R\ge\ell_0$일 때에는 선택한 모든 구간의 길이가 $\ell_0$ 이상이기만 하면 구간 수와 관계없이 벡터 합이 직선 $y=\alpha x$를 따라 최소 추정 읽기 시간 $L(M)=\alpha R$에 도달한다.

### 제 4 절 Dinkelbach 방법을 이용한 최적 비율 탐색

<figure class="report-figure">
  <img src="figures/method/dinkelbach_lines.png" alt="평면에서의 Dinkelbach 탐색">
  <figcaption><em>그림 3.2: $(q,\,I(M)-qL(M))$ 평면에서의 Dinkelbach 탐색. 예산 조건을 만족하는 각 mask $M$은 가로축 절편이 $I(M)/L(M)$인 감소 직선에 대응하므로, 최적 비율 $q^\star$는 가장 오른쪽 가로축 교점이다. 각 단계에서는 현재 $q_k$에서 가장 위에 놓인 직선 $M_k$를 찾고 그 직선의 가로축 교점 $q_{k+1}=I(M_k)/L(M_k)$로 이동한다.</em></figcaption>
</figure>

앞 절의 two-line 지연 모델 아래에서 3.2절의 최적 비율을

$$
q^\star=
\max_{\substack{M\in\{0,1\}^N\\\|M\|_1=R}}
\frac{I(M)}{L(M)}
$$

이라 하자($1\le R\le N$, $v_i\ge0$). 분자와 분모가 모두 구간 합인 비율은 부분문제끼리 바로 더할 수 없으므로 동적계획법을 직접 적용하기 어렵다.

이를 해결하기 위해 예산 조건 $\|M\|_1=R$을 만족하는 각 mask $M$을 가로축이 $q$이고 세로축이 $I(M)-qL(M)$인 평면 위의 직선으로 나타내자(그림 3.2). 조건을 만족하는 모든 mask는 $L(M)\ge T(R)>0$이므로 각 직선은 음의 기울기 $-L(M)$을 가지며, 세로값이 $0$이 되는 가로축 교점이 바로 그 mask의 목적함수 값 $q=I(M)/L(M)$이다. 따라서 비율 $I(M)/L(M)$을 최대화하는 문제는 직선들의 가로축 교점 중 가장 오른쪽에 있는 점 $q^\star$를 찾는 문제와 같다.

Dinkelbach 방법 [4]은 고정된 $q$에서 가장 위에 놓인 직선의 높이를 구하는 선형 목적함수 문제

$$
F_R(q)=
\max_{\substack{M\in\{0,1\}^N\\\|M\|_1=R}}
\{I(M)-qL(M)\}
$$

를 반복하여 $q^\star$를 찾는다. 초기 mask $M_0$의 비율 $q_0=I(M_0)/L(M_0)$에서 시작하여, 각 단계 $k$에서는 $q=q_k$에서 $I(M)-q_kL(M)$을 최대화하는 mask $M_k$를 찾는다. 최댓값 $F_R(q_k)=0$이면 어떤 직선도 가로축 위에 있지 않으므로 현재 $q_k=q^\star$이며 $M_k$가 최적해이다. $F_R(q_k)>0$이면 직선 $M_k$를 따라 내려가 가로축과 만나는 교점

$$
\boxed{
q_{k+1}=\frac{I(M_k)}{L(M_k)}
}
$$

으로 갱신한다. 양의 높이에서 음의 기울기로 내려가므로 교점은 항상 오른쪽으로 이동하며($q_k<q_{k+1}\le q^\star$), 조건을 만족하는 mask의 수가 유한하므로 실수 연산의 반올림 오차가 없다면 유한 번의 반복 안에 $q^\star$에 도달한다. 구현에서는 길이 $R$의 단일 연속 구간 중 중요도가 가장 큰 mask에서 시작하고, float64 반올림 오차를 고려해 상대 허용 오차 $10^{-6}$에서 종료한다.

### 제 5 절 고정된 $q$에서의 동적계획법

앞 절의 Dinkelbach 반복을 실행하려면 고정된 $q$에서 목적함수 $I(M)-qL(M)$을 최대화하는 mask를 구해야 한다. 2.4절과 2.5절에서 본 대로 $I(M)$과 $L(M)$은 모두 최대 연속 구간에 대한 합이므로, 이 목적함수도 구간별로 독립적으로 나뉜다.

$$
I(M)-qL(M)=\sum_{C\in\mathcal C(M)}\bigl(I(C)-qL(C)\bigr).
$$

따라서 동적계획법(DP) [5]으로 고정된 $q$의 최적 mask를 구할 수 있다. 본 논문에서는 앞 절의 Dinkelbach 탐색과 이 절의 DP를 결합한 최적 탐색 방법을 **Global DP**라 부른다.

#### 3.5.1 상태 정의와 점화식

<figure class="report-figure report-figure--wide">
  <img src="figures/method/dp_decomposition.png" alt="고정된 q에서의 DP 상태 분할">
  <figcaption><em>그림 3.3: 고정된 $q$에서의 DP 상태 분할. 앞의 $z+r$개 행을 마지막 제외 행($0$)에서 자르면 왼쪽 부분문제(제외 $z-1$개, 선택 $t$개)와 오른쪽 마지막 연속 구간 $C_{z+t,r-t}$(길이 $r-t$)가 분리되어 두 부분의 $I-qL$을 독립적으로 더할 수 있다.</em></figcaption>
</figure>

구간 읽기 시간 $L(C)=T(|C|)$는 연속된 $1$ 구간 전체의 길이에 따라 정해지므로, 마지막으로 제외한 행($0$)을 경계로 자르면 오른쪽이 하나의 온전한 구간이 되어 왼쪽과 독립적으로 분리된다. 이때 마지막 $0$을 기준으로 구간을 분리할 때마다 제외한 행의 개수가 정확히 $1$씩 줄어들므로, 제외한 행($0$)의 개수 $z$와 선택한 행($1$)의 개수 $r$을 상태로 잡는다.

구체적으로 $D_{z,r}$를 앞의 $z+r$개 행에서 $z$개를 제외하고 $r$개를 선택했을 때의 $I-qL$ 최댓값이라 하자($0\le z\le N-R$, $0\le r\le R$). $z\ge1$일 때 앞의 $z+r$개 행을 마지막 $0$을 기준으로 나누면, 그 왼쪽에는 제외한 행 $z-1$개와 선택한 행 $t$개($0\le t\le r$)가 남고 오른쪽에는 선택한 행 $r-t$개가 하나의 마지막 연속 구간을 이룬다(그림 3.3). 왼쪽 부분과 경계 $0$을 합친 행 수가 $z+t$이므로 이 마지막 구간은 시작 행이 $z+t$이고 길이가 $r-t$인 $C_{z+t,r-t}$이다.

경계 $0$이 왼쪽의 구간들과 마지막 구간 $C_{z+t,r-t}$를 분리하므로, 전체 목적함수는 왼쪽의 최적값 $D_{z-1,t}$와 마지막 구간의 $I-qL$을 더한 값이다. 가능한 모든 $t$를 비교하면 다음 점화식을 얻는다.

$$
\boxed{
D_{z,r}
=\max_{0\le t\le r}
\Bigl\{
D_{z-1,t}
+\bigl(I(C_{z+t,r-t})-qL(C_{z+t,r-t})\bigr)
\Bigr\}.
}
$$

$t=r$이면 마지막 구간이 빈 구간 $C_{z+r,0}=\varnothing$이 되어 $I(\varnothing)=L(\varnothing)=0$이므로 $D_{z-1,r}$만 남는다. 제외한 행이 전혀 없을 때($z=0$)에는 앞의 $r$개 행이 단일 구간 $C_{0,r}$을 이루므로 초기값과 최종값은

$$
D_{0,r}=I(C_{0,r})-qL(C_{0,r}),
\qquad
F_R(q)=D_{N-R,R}
$$

이다. 최적 mask는 $(z,r)=(N-R,R)$에서 각 단계의 최적 $t$를 따라 $(z-1,t)$로 역추적하며 $C_{z+t,r-t}$를 선택하여 복원한다.

#### 3.5.2 Two-line 구조를 이용한 계산

고정된 $z$에서 각 $r$마다 모든 $0\le t\le r$을 직접 비교하면 $L(C_{z+t,r-t})=T(r-t)$가 $r$과 $t$에 함께 의존하므로 $O(R^2)$ 시간이 든다. 그러나 two-line 모델에서는 짧은 구간($0<r-t<\ell_0$)과 긴 구간($r-t\ge\ell_0$) 각각에서 $T(r-t)$가 일차식이므로, 식을 $r$에만 의존하는 항과 $t$에만 의존하는 항으로 분리하여 $t$에 대한 최댓값을 재사용할 수 있다.

중요도 누적합 $P_j=\sum_{i=0}^{j-1}v_i$ ($P_0=0$)를 쓰면 $I(C_{z+t,r-t})=P_{z+r}-P_{z+t}$이다. 여기에 3.3절의 $T(r-t)$를 대입해 $r$에 관한 항과 $t$에 관한 항으로 묶으면 다음과 같다.

$$
\begin{aligned}
\text{짧은 구간 }(0<r-t<\ell_0):\quad
&D_{z-1,t}+(P_{z+r}-P_{z+t})-q\bigl((\alpha-\lambda)(r-t)+\lambda\ell_0\bigr)\\
&=\bigl(P_{z+r}-q(\alpha-\lambda)r-q\lambda\ell_0\bigr)
+\underbrace{\bigl(D_{z-1,t}-P_{z+t}+q(\alpha-\lambda)t\bigr)}_{A_{z,t}},\\
\text{긴 구간 }(r-t\ge\ell_0):\quad
&D_{z-1,t}+(P_{z+r}-P_{z+t})-q\alpha(r-t)\\
&=\bigl(P_{z+r}-q\alpha r\bigr)
+\underbrace{\bigl(D_{z-1,t}-P_{z+t}+q\alpha t\bigr)}_{B_{z,t}}.
\end{aligned}
$$

따라서 마지막 구간이 비어 있는 경우($t=r$), 짧은 경우($r-\ell_0<t<r$), 긴 경우($0\le t\le r-\ell_0$)로 나누면 점화식은

$$
D_{z,r}=
\max\left\{
\begin{aligned}
&D_{z-1,r},\\
&P_{z+r}-q(\alpha-\lambda)r-q\lambda\ell_0
+\max_{\substack{0\le t<r\\r-t<\ell_0}}A_{z,t},\\
&P_{z+r}-q\alpha r
+\max_{0\le t\le r-\ell_0}B_{z,t}
\end{aligned}
\right\}
$$

가 된다. $A_{z,t}$와 $B_{z,t}$는 $r$과 무관하므로 한 번씩만 계산해 둔다. $r$이 $1$씩 증가할 때 $A_{z,t}$를 조회하는 구간은 일정한 폭으로 오른쪽으로 한 칸씩 이동하고, $B_{z,t}$를 조회하는 구간은 오른쪽 끝만 한 칸씩 늘어난다. 따라서 이동 구간 최댓값과 누적 최댓값을 유지하면 고정된 $z$에서 모든 $r=0,\ldots,R$을 $O(R+1)$ 시간에 계산할 수 있다.

전체 DP 표의 크기는 $(N-R+1)(R+1)$이고 역추적도 각 $z$마다 최대 $R+1$개의 $t$만 확인하므로, 고정된 $q$ 한 번에 필요한 시간과 메모리는 모두

$$
O\bigl((N-R+1)(R+1)\bigr)
$$

이다. 따라서 3.4절의 Dinkelbach 탐색에서 DP를 $K$회 호출할 때 Global DP의 전체 시간 복잡도는 $O(K(N-R+1)(R+1))$이다.

### 제 6 절 타일 기반 행 선택

<figure class="report-figure report-figure--wide">
  <img src="figures/method/tiles_layout.png" alt="Tiles의 두 비중첩 타일 배치">
  <figcaption><em>그림 3.4: Tiles의 두 비중첩 타일 배치 $\mathcal T_1,\mathcal T_2$. 시작 위치를 타일 길이의 절반($d=\lfloor B/2\rfloor$)만큼 어긋나게 둔 두 배치에서 각각 중요도 $I(C)$가 큰 상위 $K$개 타일을 선택하므로, $\mathcal T_1$에서 타일 경계에 걸려 나뉘는 중요 행들을 $\mathcal T_2$에서는 한 타일 안에 묶을 수 있다.</em></figcaption>
</figure>

Global DP는 행렬이 커지면 계산 시간이 길고, Chunk Greedy는 여러 길이의 중첩 후보를 많이 만들어 정렬한다. **Tiles**는 행을 일정 길이 $B$의 겹치지 않는 타일로 나누어 후보 수를 줄이고, 타일 길이 $B$ 하나로 중요도와 추정 읽기 시간 사이의 균형을 조절한다.

#### 3.6.1 타일 배치와 선택 절차

타일 길이를 양의 정수 $B$라 하자. 시작 행을 $0$과 $d=\lfloor B/2\rfloor$로 두면 두 배치의 타일은

$$
\boxed{
\begin{aligned}
\mathcal T_1&=\{C_{0,B},C_{B,B},C_{2B,B},\ldots\},\\
\mathcal T_2&=\{C_{d,B},C_{d+B,B},C_{d+2B,B},\ldots\}
\end{aligned}
}
$$

이다. 끝 행이 $N-1$을 넘는 타일은 제외하고, 각 배치에서 mask를 독립적으로 구성한다(그림 3.4). 타일 길이의 절반만큼 어긋난 $\mathcal T_2$는 중요한 행들이 $\mathcal T_1$의 타일 경계에 걸려 나뉘는 경우를 보완한다.

행 예산을

$$
R=KB+r,
\qquad
K=\left\lfloor\frac RB\right\rfloor,
\qquad
0\le r<B
$$

로 나누고, 각 배치에서 중요도 $I(C)$가 큰 상위 $K$개 타일을 선택한다. $r>0$이면 선택한 타일과 겹치지 않는 길이 $r$의 연속 구간 중 중요도가 가장 큰 구간을 하나 추가한다(특히 $R<B$이면 $K=0$, $r=R$이므로 중요도가 가장 큰 길이 $R$의 단일 연속 구간이 선택된다). $\mathcal T_1$에서는 항상 정확히 $R$개 행을 고를 수 있으나, 시작 위치가 $d$만큼 밀린 $\mathcal T_2$에서는 $R$이 $N$에 가까울 때 타일 수가 $K$보다 적거나 남은 빈 행이 앞뒤로 나뉘어 길이 $r$의 빈 구간이 없을 수 있다. 이 경우 $\mathcal T_2$는 제외하고, 유효한 배치에서 얻은 mask 중 $I(M)/L(M)$이 큰 것을 $M_{\mathrm{Tiles}}$로 택한다. 중요도 누적합과 상위 $K$개 부분 선택을 이용하므로 시간 복잡도는 평균 $O(N)$, 메모리 복잡도는 $O(N)$이다.

#### 3.6.2 $B=1$에서의 중요도 최대화

$B=1$이면 $d=0$이어서 두 배치가 모두 개별 행 $\{C_{0,1},\ldots,C_{N-1,1}\}$이 되고, $K=R$, $r=0$이므로 중요도가 가장 큰 $R$개 행을 그대로 고르게 된다. 따라서 $B=1$인 Tiles는 Top-$R$과 일치하며, $\|M\|_1=R$인 모든 mask 가운데 중요도 $I(M)$을 전역 최대화한다. 반면 선택한 행들이 여러 위치에 흩어져 있으면 짧은 구간이 많아져 추정 읽기 시간 $L(M)$이 커진다.

#### 3.6.3 $B\ge\ell_0$에서의 추정 읽기 시간 최소화

$B\ge\ell_0$이고 $R\ge B$이면 선택한 $K$개 완전 타일의 길이가 모두 전환점 $\ell_0$ 이상이다. 그림 3.1(c)에서 이 타일들의 구간 벡터는 모두 최소 기울기 직선 $y=\alpha x$를 따라 더해지므로, 추가 지연은 완전 타일과 합쳐지지 않은 잔여 구간에서만 발생할 수 있다. 따라서

$$
\alpha R
\le L(M_{\mathrm{Tiles}})
\le\alpha(R-r)+T(r)
$$

이다. 특히 $r=0$이거나 잔여 구간이 완전 타일과 인접해 합쳐지면 모든 구간의 길이가 $\ell_0$ 이상이 되어 전역 최소 추정 읽기 시간 $L(M_{\mathrm{Tiles}})=\alpha R$을 달성한다. 이처럼 타일 길이 $B$를 $1$에서 $\ell_0$ 이상으로 늘리면 중요도 최대화에서 추정 읽기 시간 최소화로 선택 기준이 연속적으로 이동한다.

### 제 7 절 시간당 중요도의 하한 보장

행 예산 $\|M\|_1=R$인 임의의 mask $M$에 대해 목적함수 값인 읽기 시간당 중요도를 $q(M)=I(M)/L(M)$이라 쓰고, 중요도가 가장 큰 $R$개 행을 고른 Top-$R$ mask의 중요도를 $I_T$라 하자. 예산을 만족하는 모든 mask는 $I(M)\le I_T$(3.6.2절)와 $L(M)\ge\alpha R$(3.3절)을 만족하므로 시간당 중요도의 최적값은 $q^\star\le I_T/(\alpha R)$이다. 따라서 $I_T>0$일 때 최적값 대비 시간당 중요도의 하한은 다음과 같다.

$$
\boxed{
\frac{q(M)}{q^\star}
\ge\frac{q(M)}{I_T/(\alpha R)}
=\frac{I(M)}{I_T}\,\frac{\alpha R}{L(M)}.
}
$$

우변의 첫째 항은 Top-$R$ 대비 중요도 보존율이고 둘째 항은 최소 추정 읽기 시간 $\alpha R$과 $L(M)$의 비이다. 두 항은 모두 $0$과 $1$ 사이에 있으며, Global DP 없이 선택한 mask의 시간당 중요도가 최적값에 얼마나 가까운지 확인할 수 있다.

특히 선택한 모든 구간의 길이가 전환점 $\ell_0$ 이상이면 $L(M)=\alpha R$이 되어 둘째 항이 $1$이므로, 하한이 중요도 보존율 하나로 단순해진다.

$$
\boxed{
\frac{q(M)}{q^\star}
\ge\frac{I(M)}{I_T}.
}
$$

이 조건에서는 추정 읽기 시간이 이미 최솟값에 도달해 있으므로, Top-$R$ 중요도의 95%를 보존하면 시간당 중요도도 최적값 $q^\star$의 95% 이상이 보장된다. 여기서 하한의 달성과 비율 보장은 two-line 지연 모델의 추정 읽기 시간을 기준으로 한다.

$B\ge\ell_0$, $R\ge B$인 Tiles에서 $r=0$이거나 잔여 구간이 선택된 완전 타일과 인접하면 모든 구간의 길이가 $\ell_0$ 이상이므로 위 하한 $I(M_{\mathrm{Tiles}})/I_T$가 그대로 성립한다. 반면 $0<r<\ell_0$이고 잔여 구간이 완전 타일과 떨어져 있으면 길이 $r$인 짧은 구간 때문에 $L(M_{\mathrm{Tiles}})=\alpha R+\lambda(\ell_0-r)$이 되어($\lambda>0$이면 $L(M_{\mathrm{Tiles}})>\alpha R$), 첫 식의 일반 하한이 적용된다.

## 제 4 장 실험

제3장의 분석을 바탕으로 타일 길이에 따른 보존 중요도와 읽기 시간의 관계를 두 SSD에서 평가하였다. 먼저 장치별로 two-line 지연 모델을 적합하여 Tiles의 시간당 중요도를 Global DP의 최적값 및 3.7절의 하한과 비교하였다. 이어서 행 선택을 포함한 전체 시간과 VLM의 프레임당 로딩 시간을 측정하였다.

### 제 1 절 SSD의 처리량 포화와 구간 읽기 시간

두 장치에서 1–768 KiB 범위의 432개 요청 크기에 대해 구간 읽기 시간을 각각 7회 측정하였다. 각 크기에서 앞 4회의 중앙값으로 3.3절의 two-line 모델을 적합하고, 뒤 3회의 중앙값으로 예측 오차를 평가하였다.

<figure class="report-figure report-figure--wide">
  <img src="figures/01/01_throughput.png" alt="노트북 요청 크기별 처리량">
  <p align="center"><small>(a) 노트북</small></p>
  <img src="figures/01/01_throughput_jetson.png" alt="Jetson Orin Nano 요청 크기별 처리량">
  <p align="center"><small>(b) Jetson Orin Nano</small></p>
  <figcaption><em>그림 4.1. 요청 크기별 처리량. 수직선은 적합 자료에서 처리량이 가장 높은 크기와 평활한 처리량이 최고치의 99%에 처음 도달한 크기를 나타낸다.</em></figcaption>
</figure>

두 SSD 모두 요청 크기가 커질수록 처리량의 증가가 둔해졌다(그림 4.1). 노트북에서는 직선 하나로 근사할 때보다 two-line 모델의 예측 오차가 작았다. Jetson에서는 전환점이 측정 상한에 가깝고 두 모델의 오차가 비슷하여 포화 이후의 비례 구간을 뚜렷하게 구별하기 어려웠다(부록 A.2절).

표 4.1. 읽기 시간의 평균 절대 백분율 오차(MAPE)와 $896\times896$ 행렬의 기준 타일 길이

| 장치 | 직선 하나 | Two-line | 전환점 $x_0$ (KiB) | $\ell_0$ (행) | $B$ (행) |
| --- | ---: | ---: | ---: | ---: | ---: |
| 노트북 | 10.5% | 3.4% | 208 | 118.86 | 119 |
| Jetson Orin Nano | 5.3% | 5.3% | 636 | 363.43 | 364 |

$896\times896$ 행렬에서 가중치 하나가 2바이트이면 한 행은 $w=2\times896/1024=1.75$ KiB이다. 표 4.1의 전환점 $x_0$를 행 수로 환산한 $\ell_0=x_0/w$부터 모델의 행당 읽기 시간이 최소가 된다. 이를 올림한 기준 길이 $B=\lceil\ell_0\rceil$는 노트북 119행, Jetson 364행이다.

### 제 2 절 타일 길이에 따른 보존 중요도와 추정 읽기 시간

장치별 기준 길이를 중심으로 타일 길이를 바꾸어 가며 보존 중요도와 추정 읽기 시간을 비교하였다. 각 예산에서 시간당 중요도의 최적값은 Global DP로 구하였다.

Qwen2.5-0.5B-Instruct에 세 텍스트를 입력하여 얻은 중요도 벡터(trace) 중 $896\times896$ 행렬에 해당하는 144개를 사용하였다. 요청 비율 $f$는 10%부터 90%까지 10%p 간격으로 두었고, 각 비율에서 $R=\lfloor fN\rfloor$행을 요청하였다.

그림 4.2, 4.3의 가로축은 추정 읽기 시간 $L(M)$, 세로축은 보존 중요도 $I(M)/\sum_i v_i$이다. 각 패널의 곡선은 행 예산에 따른 두 지표의 변화를 나타낸다. 한 점이 다른 점보다 왼쪽 위에 있으면 더 짧은 시간에 더 많은 중요도를 보존한다.

<figure class="report-figure report-figure--wide">
  <img src="figures/02/01_importance_latency_896x896.png" alt="노트북의 보존 중요도와 추정 읽기 시간">
  <figcaption><em>그림 4.2. 노트북의 보존 중요도와 추정 읽기 시간. 색은 요청 비율, 옅은 점은 개별 trace, 실선은 예산마다 144개 trace에서 두 축의 중앙값을 따로 구해 이은 곡선이다. 점선은 Global DP, Paper greedy는 Chunk Greedy, $s$는 행 단위 전환점 $\ell_0$이다. 가로축은 패널별 범위가 다른 로그 척도이다.</em></figcaption>
</figure>

그림 4.2에서 기준 길이 119행에 해당하는 Tiles (1s)의 곡선은 Global DP의 점선을 가깝게 따랐다. 타일 길이를 줄일수록 곡선은 대체로 오른쪽 위로 이동하였다.

예를 들어 노트북의 50% 예산에서 타일 길이를 119행에서 30행으로 줄이자 보존 중요도는 56.32%에서 60.61%로 높아졌고, 추정 읽기 시간은 0.147 ms에서 0.196 ms로 늘어났다. 타일 길이가 1행인 경우에는 3.6절에서 보인 대로 Top-$R$과 일치하였다.

<figure class="report-figure report-figure--wide">
  <img src="figures/02/01_importance_latency_896x896_jetson.png" alt="Jetson의 보존 중요도와 추정 읽기 시간">
  <figcaption><em>그림 4.3. Jetson의 보존 중요도와 추정 읽기 시간. 기준 길이는 $B=364$행이다.</em></figcaption>
</figure>

Jetson에서도 타일 길이를 줄일수록 보존 중요도와 추정 읽기 시간이 함께 증가하는 경향이 나타났다(그림 4.3). Jetson의 기준 길이는 364행으로, 40% 이하의 예산에서는 요청 행 수가 타일 하나보다 작아 Tiles가 단일 연속 구간을 선택하였다. 이때 각 예산에서 $q(M)/q^\star$의 중앙값은 100%였다(부록 표 A.7).

50% 예산에서는 두 장치 모두 완전 타일을 선택한 뒤 잔여 구간이 생겼다. 이때 네 방법은 모두 정확히 448행을 선택하였다. 표 4.2는 각 trace에서 구한 시간당 중요도 $q(M)$를 같은 행 수에서의 최적값 $q^\star$와 비교한 결과이다.

다른 예산에서 Chunk Greedy가 요청한 행 수를 채우지 못한 경우의 비교 기준은 부록 A.3절에 제시하였다.

표 4.2. $896\times896$ 행렬의 50% 예산에서 각 지표를 trace별로 계산한 뒤 구한 중앙값

| 장치 | 방법 | $I(M)/\sum_i v_i$ (%) | $L(M)$ (ms) | $q(M)/q^\star$ (%) |
| --- | --- | ---: | ---: | ---: |
| 노트북 | Global DP | 58.44 | 0.1441 | 100.00 |
|  | Chunk Greedy | 58.97 | 0.1483 | 96.82 |
|  | Tiles ($B=119$) | 56.32 | 0.1470 | 95.87 |
|  | Top-$R$ | 72.48 | 2.6400 | 7.22 |
| Jetson | Global DP | 54.74 | 0.2544 | 100.00 |
|  | Chunk Greedy | 57.48 | 0.2760 | 94.84 |
|  | Tiles ($B=364$) | 55.66 | 0.2760 | 94.54 |
|  | Top-$R$ | 72.40 | 6.0661 | 5.85 |

노트북에서 Top-$R$의 보존 중요도는 72.48%로 가장 높았으나 읽기 시간이 길어 시간당 중요도는 최적값의 7.22%에 그쳤다. 기준 길이의 Tiles는 보존 중요도가 56.32%였고 시간당 중요도는 최적값의 95.87%였다. 네 가지 행렬 크기와 두 장치에 걸쳐 50% 예산에서 이 비율은 94.5–100.0%였다(부록 표 A.5).

$896\times896$ 행렬에서 448행을 기준 길이로 나누면 노트북은 91행, Jetson은 84행이 남는다. 잔여 구간이 완전 타일과 떨어져 있는 경우까지 반영하여 3.7절의 일반 하한을 계산한 결과, 중앙값은 각각 77.6%, 71.8%였다. 같은 조건에서 Global DP로 구한 최적값 대비 Tiles의 시간당 중요도는 각각 95.87%, 94.54%로 이 하한을 웃돌았다(부록 표 A.6).

### 제 3 절 행 선택에 드는 시간과 실제 SSD 읽기 시간

표 4.2에서 기준 길이의 Tiles와 Chunk Greedy의 추정 읽기 시간은 두 장치에서 모두 비슷하였다. 두 방법의 행 선택 비용까지 비교하기 위해 중요도 벡터가 준비된 시점부터 SSD에서 읽은 데이터를 반환할 때까지의 전체 시간을 측정하였다.

앞 절의 144개 trace 중 32개를 뽑아 요청 비율을 30%부터 100%까지 10%p씩 늘렸다. 두 방법 모두 4.1절에서 측정한 요청 크기별 읽기 시간의 중앙값으로 지연 함수를 구성하여 행을 다시 선택하였다. 이에 따라 같은 예산에서도 앞 절과 다른 행이 선택될 수 있다.

KiB당 시간이 가장 짧은 요청 크기 $x_\ast$는 노트북 240 KiB, Jetson 648 KiB였다. 이에 맞춘 기준 길이 $B=\lceil x_\ast/w\rceil$는 각각 138행과 371행이다. Chunk Greedy는 후보 간격을 장치와 행렬 크기에 맞추고 GPU에서 정렬하였다(부록 A.4절).

<figure class="report-figure report-figure--wide">
  <img src="figures/03/01_wall_latency_896x896.png" alt="노트북의 보존 중요도와 전체 시간">
  <figcaption><em>그림 4.4. 노트북의 보존 중요도와 전체 시간. 실선은 예산별로 32개 trace에서 두 축의 중앙값을 구해 이었다. 점선은 Chunk Greedy(GPU 정렬)이고 $s=x_\ast/w$이다. 가로축은 로그 척도이며 패널별 범위가 다르다. 100%에서는 모든 행을 읽으므로 행 선택을 생략하였다.</em></figcaption>
</figure>

그림 4.4에서 가로축은 행 선택을 포함한 전체 시간이다. 노트북에서 기준 길이의 Tiles가 60%를 요청한 점(0.47 ms, 67.45%)은 Chunk Greedy가 50%를 요청한 점(1.49 ms, 61.36%)보다 왼쪽 위에 있다. Tiles는 537행을 읽고도 448행을 읽은 Chunk Greedy보다 빨랐고 더 많은 중요도를 보존하였다.

<figure class="report-figure report-figure--wide">
  <img src="figures/03/01_wall_latency_896x896_jetson.png" alt="Jetson의 보존 중요도와 전체 시간">
  <figcaption><em>그림 4.5. Jetson의 보존 중요도와 전체 시간. 점선은 Chunk Greedy(GPU 정렬)이다. Tiles (1s)의 기준 길이는 $B=371$행이다.</em></figcaption>
</figure>

두 방법 모두 448행을 선택한 경우에는 기준 길이의 Tiles가 보존한 중요도가 Chunk Greedy보다 노트북에서 3.62%p, Jetson에서 4.18%p 낮았다(표 4.3).

표 4.3. $896\times896$ 행렬의 50% 예산에서 보존 중요도와 실행 시간(중앙값). 전체 시간은 읽기 준비를 포함한다.

| 장치 | 방법 | 보존 중요도 (%) | 선택 (ms) | 읽기 (ms) | 전체 (ms) |
| --- | --- | ---: | ---: | ---: | ---: |
| 노트북 | Chunk Greedy | 61.36 | 1.04 | 0.38 | 1.49 |
|  | Tiles ($B=138$) | 57.74 | 0.01 | 0.41 | 0.45 |
|  | Tiles ($B=5$) | 67.95 | 0.02 | 0.69 | 0.73 |
|  | Top-$R$ | 74.02 | 0.03 | 1.99 | 2.05 |
| Jetson | Chunk Greedy | 60.19 | 0.92 | 0.52 | 1.58 |
|  | Tiles ($B=371$) | 56.01 | 0.04 | 0.62 | 0.76 |
|  | Tiles ($B=12$) | 64.47 | 0.04 | 0.68 | 0.84 |
|  | Top-$R$ | 74.01 | 0.08 | 3.55 | 3.75 |

두 장치에서 기준 길이의 Tiles는 Chunk Greedy보다 SSD 읽기에 0.03–0.10 ms가 더 걸렸다. 그러나 행 선택 시간이 약 1 ms에서 0.04 ms 이하로 줄어 전체 시간은 더 짧았다.

같은 448행을 선택하더라도 타일 길이를 줄이면 Tiles가 Chunk Greedy보다 짧은 시간에 더 많은 중요도를 보존하는 경우가 나타났다(그림 4.4, 4.5의 Tiles ($s/2^5$)). 노트북에서 타일 길이가 5행일 때 전체 시간은 0.73 ms, 보존 중요도는 67.95%였다. Jetson에서 타일 길이가 12행일 때는 각각 0.84 ms, 64.47%였다. 타일 길이를 1행까지 줄이면 짧은 구간이 늘어나 두 장치 모두 Chunk Greedy보다 전체 시간이 길어졌다(부록 표 A.10, 그림 A.3, A.4).

이 행렬에서는 행 선택에서 절약한 시간을 이용해 행 예산을 늘리거나 타일 길이를 줄여 보존 중요도를 높일 수 있었다. 네 가지 행렬 크기에 걸쳐 같은 trace와 예산에서 두 방법의 전체 시간 차이를 구한 결과, 기준 길이의 Tiles가 Chunk Greedy보다 중앙값 기준으로 0.17–1.86 ms 빨랐다(부록 표 A.9).

### 제 4 절 영상 질문 정확도와 프레임당 로딩 시간

단일 행렬에서 Tiles와 Chunk Greedy의 전체 시간 차이는 주로 행 선택에서 발생하였다. VLM에서는 한 프레임을 처리하는 동안 이 차이가 여러 행렬에 걸쳐 누적된다. 이에 따라 프레임당 SSD 읽기 시간과 선택을 포함한 로딩 시간을 구분하고, 각 예산에서 영상 질문의 정답률과 함께 비교하였다.

LLaVA-OneVision-Qwen2-0.5B의 언어 모델에서 프레임마다 168개 선형 projection의 행을 골랐다. Tiles에는 앞 절과 같이 각 행렬의 행 크기 $w$에 따른 기준 길이 $B=\lceil x_\ast/w\rceil$를 썼다. 각 block의 가중치 예산을 30%, 50%, 70%로 두어 TEAL [6]로 배분하였다. 행 선택은 영상 프레임에만 적용하고 텍스트는 전체 가중치로 처리하였다.

정답률은 TempCompass 영상 100개의 391문항에서, 시간은 별도로 영상 한 편의 30개 프레임에서 측정하였다. 프레임당 로딩 시간은 각 행렬의 선택 시간과 SSD 읽기 시간을 더한 값이다. 중요도 계산과 모델 연산은 제외하였다(부록 A.5절).

<figure class="report-figure report-figure--wide">
  <img src="figures/05/01_accuracy_latency.png" alt="노트북의 영상 질문 정답률과 프레임당 읽기 시간(왼쪽), 로딩 시간(오른쪽)">
  <figcaption><em>그림 4.6. 노트북의 영상 질문 정답률과 프레임당 읽기 시간(왼쪽), 로딩 시간(오른쪽). Paper greedy는 Chunk Greedy, 검은 마름모는 Dense, 회색 막대는 95% 신뢰구간의 평균 폭이다. 가로축은 로그 척도이다.</em></figcaption>
</figure>

노트북의 50% 예산에서 Chunk Greedy의 SSD 읽기 시간은 103.4 ms로 Tiles의 107.9 ms보다 짧았다(그림 4.6 왼쪽). 그러나 168개 행렬에서 누적된 선택 시간은 각각 77.5 ms와 1.8 ms였다. 그 결과 프레임당 로딩 시간은 Chunk Greedy가 180.7 ms로 Dense의 154.0 ms를 넘었고, Tiles는 109.8 ms에 그쳤다(그림 4.6 오른쪽).

<figure class="report-figure report-figure--wide">
  <img src="figures/05/01_accuracy_latency_jetson.png" alt="Jetson의 영상 질문 정답률과 프레임당 읽기 시간(왼쪽), 로딩 시간(오른쪽)">
  <figcaption><em>그림 4.7. Jetson의 영상 질문 정답률과 프레임당 읽기 시간(왼쪽), 로딩 시간(오른쪽). 기호와 축은 그림 4.6에서와 같다.</em></figcaption>
</figure>

Jetson의 50% 예산에서 Chunk Greedy와 Tiles의 읽기 시간은 각각 156.2 ms와 156.4 ms로 0.2 ms 차이였다. 선택 시간을 포함한 로딩 시간은 각각 258.7 ms와 163.2 ms로, 두 방법의 차이가 95.5 ms로 늘어났다(그림 4.7).

같은 50% 예산에서 노트북의 정답률은 Chunk Greedy 48.1%, Tiles 48.6%였다. 같은 문항끼리 짝지어 구한 차이는 $+0.5$%p이고 95% 신뢰구간은 $[-1.8,\,2.8]$%p이다. Jetson에서는 두 방법의 정답률이 각각 49.4%, 49.1%로 순서가 바뀌었다. 두 장치의 세 예산 모두에서 정답률 차이의 95% 신뢰구간은 0을 포함하였다. 이 결과만으로 어느 한 방법이 더 정확하다거나 두 방법의 정확도가 동등하다고 단정할 수는 없다(부록 표 A.12).

두 장치의 세 예산에서 프레임당 선택 시간은 Chunk Greedy가 71–107 ms, Tiles가 2–7 ms였다. Chunk Greedy의 로딩 시간은 노트북의 50%와 70% 예산, Jetson의 70% 예산에서 Dense보다 길었다(부록 표 A.13). 측정한 영상에서 Tiles의 프레임당 로딩 시간은 여섯 조건 모두 Chunk Greedy와 Dense보다 짧았다. 따라서 한 행렬에서 확인한 선택 시간 절감은 프레임 단위에서도 이어졌다. 이 비교는 프레임당 로딩 시간에 한정되며, 영상 전체의 추론 시간은 모델 연산을 포함하여 별도로 측정해야 한다.

## 제 5 장 결론

본 논문은 SSD의 처리량 포화를 고려하여 읽을 행을 선택하는 문제를 정확히 $R$개 행을 고르는 문제로 다시 정의하고, two-line 지연 모델 아래에서 최적해를 구하는 Global DP와 타일 기반 선택 방법인 Tiles를 제시하였다.

노트북과 Jetson Orin Nano의 두 SSD에서 two-line 모델은 요청 크기별 구간 읽기 시간을 작은 오차로 근사하였으며, 전환점이 측정 범위 안에 놓인 노트북에서는 단일 직선보다 예측 오차가 크게 줄었다. 이 지연 모델 아래에서 타일 길이를 전환점 이상으로 둔 Tiles는 Neuron Chunking의 Chunk Greedy와 함께 Global DP 최적 곡선과 거의 겹쳤고, 타일 길이를 전환점 아래로 줄일수록 보존 중요도는 높아지나 추정 읽기 시간이 크게 늘어 Top-$R$에 수렴하였다.

실제 SSD 측정에서도 타일 길이를 전환점 이상으로 둔 Tiles는 Chunk Greedy와 비슷한 읽기 시간을 유지하면서 선택 시간을 크게 줄여 전체 시간을 단축하였다. 두 장치에서 LLaVA-OneVision-Qwen2-0.5B의 모든 선형 projection에 적용했을 때에도 같은 경향이 확인되었다. 두 방법의 프레임당 읽기 시간은 비슷하였고 문항별 정확도 차이의 95% 신뢰구간은 모든 예산에서 0을 포함하였으나, 프레임마다 누적되는 선택 시간 때문에 Chunk Greedy는 예산이 커질 때 모든 행을 읽을 때보다 로딩 시간이 길어진 반면 Tiles는 모든 조건에서 더 짧은 로딩 시간을 유지하였다.

본 논문의 한계와 향후 과제는 다음과 같다.

- **추론과 읽기의 통합 및 대규모 모델**: 4.4절에서는 정확도와 프레임당 로딩 시간을 따로 측정하였고, 0.5B 모델 하나와 단일 데이터셋만을 대상으로 평가하였다. 읽기와 연산을 결합한 추론 시간 측정과 더 큰 모델에서의 확인이 필요하다.
- **잔여 구간**: Tiles는 타일 길이로 나누어떨어지지 않는 잔여 예산을 연속 구간 하나로 채운다. 이 구간이 완전 타일과 떨어져 있고 전환점보다 짧으면 3.7절의 최소 길이 조건을 벗어나 추정 읽기 시간이 늘어난다.
- **지연 모델**: Two-line 모델은 포화 이후의 처리량을 일정하다고 둔다. 두 장치의 실측 처리량에는 모두 요청 크기에 따른 국소적인 변동이 남아 있었고, 이 제약을 두지 않은 hinge 모델의 평가 오차가 더 작았다.

## 참고문헌

[1] K. Alizadeh, S. I. Mirzadeh, D. Belenko, S. Khatamifard, M. Cho, C. C. Del Mundo, M. Rastegari, and M. Farajtabar, “LLM in a flash: Efficient large language model inference with limited memory,” in *Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)*, 2024, pp. 12562–12584.

[2] Y.-W. Jeong, Y. Park, K.-d. Seo, J. J. Yoo, and K. H. Park, “An SSD-based storage system for an interactive media server using video frame grouping,” *ETRI Journal*, vol. 35, no. 1, pp. 69–79, 2013.

[3] K. Yang, S. Kim, M. Kim, N. Zhang, C. Zhang, and Y. Lee, “VLM in a flash: I/O-efficient sparsification of vision-language model via neuron chunking,” in *39th Conference on Neural Information Processing Systems (NeurIPS 2025)*, 2025, arXiv:2511.18692.

[4] W. Dinkelbach, “On nonlinear fractional programming,” *Management Science*, vol. 13, no. 7, pp. 492–498, 1967.

[5] R. Bellman, *Dynamic Programming*. Princeton University Press, 1957.

[6] J. Liu, P. Ponnusamy, T. Cai, H. Guo, Y. Kim, and B. Athiwaratkun, “Training-free activation sparsity in large language models,” in *The Thirteenth International Conference on Learning Representations (ICLR 2025)*, 2025, arXiv:2408.14690.

## 부록 실험 설정과 추가 결과

### A.1 실험 장치와 재현 자료

Jetson의 보드와 SSD는 Neuron Chunking [3]의 기본 평가 구성과 같다. 두 장치 모두 최대 6개 스레드와 `O_DIRECT`로 SSD에서 CPU 메모리로 읽었다.

표 A.1. 실험 환경

| 항목 | 노트북 | Jetson Orin Nano |
| --- | --- | --- |
| 기기 | Lenovo IdeaPad Pro 5 16AHP9 | Jetson Orin Nano Dev Kit |
| CPU | Ryzen 7 8845HS (8C/16T) | Cortex-A78AE (6C, 1.728 GHz) |
| 메모리 | 13.4 GiB | 7.4 GiB (CPU·GPU 공유) |
| GPU | RTX 3050 Laptop (6 GB) | 내장 Orin GPU |
| SSD | WD_BLACK SN850X 1 TB (PCIe 4.0) | SK hynix Gold P31 500 GB (PCIe 3.0) |
| 파일 시스템 | btrfs, 스케줄러 `none` | ext4, 스케줄러 `none` |
| 운영체제 | Fedora Linux 44 (kernel 7.2.10) | Ubuntu 22.04.5 (R36.4.4, `MAXN_SUPER`) |
| PyTorch | `2.11.0+cu130` | `2.11.0` |

코드와 측정 자료는 [`github.com/yabsed/vlm-in-flash-jupyter`](https://github.com/yabsed/vlm-in-flash-jupyter/tree/c464269bc9be7d71e84c790cfc379316d3aa8384)의 `c464269`를 기준으로 삼았다. `results/`는 노트북, `jetson/`은 Jetson의 결과이다. Chunk Greedy와 행 재배열 및 읽기에는 [`snuhcs/vlm-flash`](https://github.com/snuhcs/vlm-flash/tree/9023679ebfd1900fa2912c4098f51bfb9efa7bb8)의 `9023679`를 사용하였다.

표 A.2. 절별 측정과 집계에 사용한 Jupyter 노트북의 번호 및 주요 입력·출력 파일

| 본문 | 부록 | 측정·분석 순서 | 저장 자료 |
| --- | --- | --- | --- |
| 4.1 | A.2 | `01/01_01`, `01_02` | `chunk_latency_measurements.csv` |
|  |  |  | `latency_model.json` |
| 4.2 | A.3 | `02/02_01`–`02_05` | `activation_traces.json` |
|  |  |  | `oracle_reference.csv`, `selector_results.csv` |
| 4.3 | A.4 | `03/03_01`–`03_04` | `paper_tuning.csv`, `environment.json` |
|  |  |  | `cases.csv`, `timings.csv` |
| 4.4 | A.5 | `05/05_01`–`05_03` | `orders.npz`, `budgets.csv` |
|  |  |  | `answers.csv`, `frame_times.csv` |

저장된 자료는 `results/`의 `02_06`과 `03_05`, `jetson/`의 `05_04`로 요약하며, 상대 장치에서도 같은 계산을 적용하였다. `05_03`에서는 행 재배열과 TEAL 배분 없이 모든 projection에서 같은 비율을 읽은 예비 실험(`04/answers.csv`)과도 정답률을 대조한다.

Jetson에서 500 ms 이상 지연된 읽기는 제외하고 다시 측정하였다. 제외 횟수는 구간 읽기 실험 229회, 단일 행렬 실험 92회, 영상 실험 20회이다.

### A.2 구간당 읽기 시간과 모델 적합 (4.1절)

**구간당 시간.** 128 MiB 파일에서 1–320 KiB는 1 KiB 간격, 324–768 KiB는 4 KiB 간격으로 측정하였다. 크기 순서를 섞고 구간 사이에 32 KiB를 비운 채, 파일 크기를 넘지 않는 범위에서 구간 수를 $1,2,4,8,16,28,32,48,64,96,128,192,256,384,512$개로 늘리며 조건별 3회 예열 후 10회 측정의 중앙값으로 처리량을 구하였다.

처리량의 3점 이동평균에서 기울기의 절댓값이 MiB당 최고 처리량의 5% 미만이 된 첫 지점부터 처리량을 평균하였다. 해당 지점이 없으면 마지막 20%를, 관측점이 3개 미만이면 마지막 값을 썼다. 패딩을 뺀 요청 크기 $x$ KiB의 처리량이 $\beta$ MiB/s일 때 구간당 시간은 $10^6x/(1024\beta)$ µs이다. 이는 여러 구간을 함께 읽어 구한 평균 비용이다.

**모델 적합.** 각 크기에서 앞의 4회와 뒤의 3회 중앙값을 각각 적합과 평가에 썼다. $x>0$에서 two-line 모델은 $a x+b\max(x,x_0)$, $a,b\ge0$으로 쓸 수 있다. 측정 크기마다 $x_0$를 고정하고 비음수 최소제곱법으로 $a,b$를 구한 뒤 적합 자료의 RMSE가 가장 작은 $x_0$를 택하였다. 크기마다 같은 가중치를 두므로 320 KiB 이하가 432개 중 320개를 차지한다. 적합된 two-line 모델의 $(a,b)$는 노트북에서 $(0.125069,\,0.058754)$ µs/KiB(절편 $bx_0\approx12.22$ µs), Jetson에서 $(0.280310,\,0.044194)$ µs/KiB(절편 $bx_0\approx28.11$ µs)이다.

표 A.3. 모델별 전환점과 읽기 시간 예측 오차(RMSE는 µs, MAPE는 %)

| 장치 | 모델 | 전환점 (KiB) | 적합 RMSE | 평가 RMSE | 평가 MAPE |
| --- | --- | ---: | ---: | ---: | ---: |
| 노트북 | Two-line | 208 | 2.076 | 2.043 | 3.415 |
|  | Hinge | 233 | 1.814 | 1.731 | 2.707 |
|  | Affine | –- | 3.887 | 3.909 | 10.467 |
| Jetson | Two-line | 636 | 5.735 | 5.967 | 5.281 |
|  | Hinge | 40 | 5.624 | 5.844 | 4.537 |
|  | Affine | –- | 5.800 | 6.020 | 5.261 |

Hinge는 $a+bx+c\max(x-x_0,0)$, affine은 $a+bx$로 적합하였다. Hinge의 평가 오차가 더 작았지만, 4.2절에서는 포화 후 읽기 시간이 길이에 비례한다는 3.3절의 가정을 만족하는 two-line 모델로 선택 방법들을 비교하였다.

<figure class="report-figure report-figure--wide">
  <img src="figures/01/02_model_fit.png" alt="노트북 평가 자료와 모델 예측">
  <p align="center"><small>(a) 노트북</small></p>
  <img src="figures/01/02_model_fit_jetson.png" alt="Jetson Orin Nano 평가 자료와 모델 예측">
  <p align="center"><small>(b) Jetson Orin Nano</small></p>
  <figcaption><em>그림 A.1. 평가 자료와 모델 예측. Two-line (free)가 본문의 모델이다. Two-line (efficiency)는 적합 자료에서 처리량이 최고인 크기로 전환점을 고정한 비교 모델이다.</em></figcaption>
</figure>

<figure class="report-figure report-figure--wide">
  <img src="figures/01/03_residuals.png" alt="노트북 구간당 읽기 시간의 예측 잔차">
  <p align="center"><small>(a) 노트북</small></p>
  <img src="figures/01/03_residuals_jetson.png" alt="Jetson Orin Nano 구간당 읽기 시간의 예측 잔차">
  <p align="center"><small>(b) Jetson Orin Nano</small></p>
  <figcaption><em>그림 A.2. 구간당 읽기 시간의 예측 잔차. 음수인 구간에서 읽기 시간을 과소 예측한다.</em></figcaption>
</figure>

#### 전환점과 후보 길이를 정한 기준

표 A.4. 같은 측정 자료에서 구한 네 가지 요청 크기(KiB)

| 용도 | 결정 기준 | 노트북 | Jetson |
| --- | --- | ---: | ---: |
| 4.2절 Tiles의 $x_0$ | 적합 자료의 two-line RMSE 최소 | 208 | 636 |
| 4.2절 Chunk Greedy의 $s_{99}$ | 평활한 처리량의 최댓값에 99% 도달 | 233 | 560 |
| `01_02`의 비교용 전환점 | 적합 자료에서 최고 처리량 | 240 | 608 |
| 4.3·4.4절 Tiles의 $x_\ast$ | 전체 7회 중앙값에서 KiB당 시간 최소 | 240 | 648 |

$s_{99}$는 적합 자료의 처리량에 3점 이동 중앙값을 적용한 뒤 그 최댓값의 99%에 처음 도달한 크기이다. 4.2절의 Chunk Greedy는 최소 후보 크기와 증가 간격을 8 KiB, 시작 위치 이동 간격 상한도 8 KiB로 두었다. $4864\times896$에서는 앞의 두 값을 12 KiB, 이동 간격 상한을 16 KiB로 두었다. 각각을 $w$로 나누고 소수점 아래를 버리되 최소 1행을 쓴다. 후보 길이는 $\ell\le N$이면서 $\ell<\lfloor(s_{99}+1)/w\rfloor$인 범위로 제한하였다.

두 장치에서 모두 적합 자료의 최고 처리량 위치와 two-line 모델의 전환점은 달랐다. 전자는 한 요청 크기에서 처리량이 가장 높은 지점이고, 후자는 전체 요청 크기에서 예측 오차가 가장 작도록 두 직선을 이은 지점이다. 그림 4.1의 수직선과 표 4.1의 전환점이 다른 이유이다.

### A.3 지연 모델에서의 예산과 최적값 비교 (4.2절)

**입력과 예산.** [Qwen2.5-0.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct/tree/7ae557604adf67be50417f59c2c2f167def9a775)(`7ae5576`, bfloat16)에 `02_01`의 세 텍스트를 각각 입력하였다. 24개 층에서 각 7개 projection의 입력으로부터 2.4절의 $v_i$를 계산해 장치당 $3\times24\times7=504$개 trace를 얻었다. 요청 비율 $f=0.1,0.2,\ldots,0.9$에 대해 $R=\lfloor fN\rfloor$로 두었다.

**행 단위 환산.** 한 행의 크기가 $w=2D/1024$ KiB일 때 $x=w\ell$을 대입하면 3.3절의 행당 계수는 $\alpha=(a+b)w$, $\lambda=bw$가 된다(A.2절의 µs/KiB 계수를 $1000$으로 나누어 ms 단위로 환산하며, 실제 계산에는 `latency_model.json`의 배정밀도 값을 썼다). 768 KiB를 넘는 구간에도 모델의 두 번째 직선을 연장하여 적용하였다.

타일 길이는 $\ell_0$에 $1,1.25,1.5,1.75,2$ 또는 $1/2,1/4,\ldots$를 곱한 값을 올림해 1행까지 시험하였다. 중복되는 정수 길이는 한 번만 사용하였다. 표 A.5의 Tiles는 각 행렬에서 $B=\lceil\ell_0\rceil$인 경우이다.

표 A.5. 50% 예산에서 같은 요청 행 수의 Global DP를 100으로 둔 시간당 중요도(%). 괄호는 장치별 trace 수이다. $^{*}$표시한 값은 실제 선택 행 수가 요청보다 2행 적다.

| $N\times D$ | trace 수 | 노트북 Chunk Greedy | 노트북 Tiles | 노트북 Top-$R$ | Jetson Chunk Greedy | Jetson Tiles | Jetson Top-$R$ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| $896\times128$ | (144) | 99.72 | 100.00 | 1.30 | 99.71 | 100.00 | 1.28 |
| $896\times896$ | (144) | 96.82 | 95.87 | 7.22 | 94.84 | 94.54 | 5.85 |
| $896\times4864$ | (144) | 97.51 | 95.78 | 26.60 | 94.91 | 97.11 | 21.24 |
| $4864\times896$ | (72) | $98.68^*$ | 96.46 | 6.10 | $97.08^*$ | 97.98 | 4.84 |

**요청한 행 수와 실제 선택한 행 수.** Chunk Greedy는 남은 예산에 맞는 후보가 없으면 멈춘다. `selector_results.csv`의 각 반열린 구간 $[u,v)$에 대해 $v-u$를 합하여 실제 행 수를 구하였다. 장치마다 4,536건 중 2,520건에서 요청보다 적게 골랐다. 예를 들어 $4864\times896$ 행렬에서 50%를 요청하면 $R=2432$이나 2430행이 선택되었다.

이 예에서 $q(M)/q^\star$의 분모는 여전히 2432행을 선택하는 문제의 최적값이다. 따라서 이 비율은 같은 요청에서 두 방법을 비교하는 값이며, 행 수가 다르면 100%를 넘을 수도 있다. 실제로 아홉 예산에 걸쳐 그런 경우가 노트북에서 18건, Jetson에서 30건 있었다. 모두 $R$보다 적게 선택한 경우였다. Global DP, Tiles, Top-$R$은 항상 정확히 $R$행을 골랐다.

**표와 그림의 집계.** 장치별로 `trace_id`와 `fraction`이 같은 행끼리 연결하였다. 각 trace에서 $q(M)$을 Global DP의 $q^\star$로 나누고, 행렬 크기와 예산이 같은 trace들의 중앙값을 구하였다. 따라서 표 4.2의 마지막 열은 앞 두 열의 중앙값만으로 계산할 수 없다.

**잔여 구간과 시간당 중요도의 하한.** $896\times896$ 행렬에서 $R=448$일 때 $448=3\times119+91=364+84$이다. 잔여 구간이 완전 타일과 떨어져 있던 trace는 노트북에서 144개 중 127개, Jetson에서 144개 중 129개였다. 이때는 $B\ge\ell_0$여도 모든 구간이 전환점에 도달하지는 않는다. 따라서 각 trace에서 $\bigl(I(M)/I_T\bigr)\bigl(\alpha R/L(M)\bigr)$를 계산한 뒤 중앙값을 구하였다.

표 A.6. 각 항, 일반 하한 및 최적값 대비 시간당 중요도의 중앙값(%). 곱은 trace별로 먼저 계산하였다.

| 장치 | 잔여 행 $r$ | $I(M)/I_T$ | $\alpha R/L(M)$ | 일반 하한 | $q(M)/q^\star$ |
| --- | ---: | ---: | ---: | ---: | ---: |
| 노트북 | 91 | 79.2 | 98.1 | 77.6 | 95.9 |
| Jetson | 84 | 77.8 | 92.2 | 71.8 | 94.5 |

표 A.7. $896\times896$ 행렬에서 기준 길이의 Tiles가 얻은 시간당 중요도와 하한. 각 열은 요청 비율에 따른 최적값 대비 비율의 중앙값(%)이다.

| 요청 비율 | 노트북 하한 | 노트북 $q(M)/q^\star$ | Jetson 하한 | Jetson $q(M)/q^\star$ |
| ---: | ---: | ---: | ---: | ---: |
| 10% | 40.9 | 100.0 | 31.9 | 100.0 |
| 20% | 54.7 | 96.1 | 49.6 | 100.0 |
| 30% | 61.9 | 91.1 | 61.3 | 100.0 |
| 40% | 66.9 | 88.6 | 69.8 | 100.0 |
| 50% | 77.6 | 95.9 | 71.8 | 94.5 |
| 60% | 81.9 | 94.2 | 78.4 | 97.8 |
| 70% | 86.5 | 95.2 | 84.6 | 98.1 |
| 80% | 87.3 | 92.5 | 89.0 | 97.9 |
| 90% | 94.9 | 97.2 | 90.6 | 94.2 |

$R<\ell_0$이면 한 구간만 골라도 $L(M)=T(R)>\alpha R$이므로 일반 하한의 시간 항은 1보다 작다. 예를 들어 Jetson에서 10%를 요청하면 $R=89$행이다. 이때 일반 하한의 중앙값은 31.9%이지만, Global DP와 비교한 시간당 중요도의 중앙값은 최적값의 100%였다.

### A.4 단일 행렬에서의 선택과 SSD 측정 (4.3절)

**입력과 지연 함수.** 각 행렬 크기에서 저장 순서의 처음과 끝을 포함해 등간격으로 32개 trace를 뽑았다. $f=0.3,0.4,\ldots,1.0$에서 $R=\lfloor fN\rfloor$행을 요청하였다. $R=N$이면 모든 방법이 미리 만든 전체 행 mask를 썼다. 다른 예산에서는 매번 mask를 다시 만들었다.

선택에 쓰는 지연 함수는 요청 크기별 읽기 시간의 7회 중앙값으로 정하였다. 크기가 두 측정점 사이이면 선형 보간하고, 1 KiB 미만이면 1 KiB의 시간을, 768 KiB를 넘으면 768 KiB의 시간을 크기에 비례하여 환산한 값을 쓴다. 실제 읽기는 최대 768 KiB 단위로 나눈다. 이 절에서는 각 행의 길이가 $2D$바이트인 난수 파일을, 4.4절에서는 가중치 파일을 읽었다.

**Chunk Greedy의 후보 설정.** 최소 크기와 이동 간격 상한을 각각 4–64 KiB에서 4 KiB씩 바꾸고, 증가 간격은 최소 크기와 같게 두었다. 행 단위 환산은 앞 절과 같고 후보 상한으로 768 KiB를 사용하였다. 같은 행 수 조합은 한 번만 시험하였다. 난수 중요도에서 $N-\lfloor 0.1N\rfloor$행을 요청하고, GPU 정렬로 1회 예열 후 30회 측정하였다. 중앙값이 1.6 ms 이내인 조합 중 두 값의 합이 가장 작고, 동률이면 최소 크기가 작은 것을 택하였다.

표 A.8. 행렬별 (최소 크기, 이동 간격 상한)의 설정값(KiB)과 Tiles의 기준 길이(행)

| $N\times D$ | 노트북 Chunk Greedy | 노트북 Tiles | Jetson Chunk Greedy | Jetson Tiles |
| --- | ---: | ---: | ---: | ---: |
| $896\times128$ | $(4,4)$ | 960 | $(4,4)$ | 2592 |
| $896\times896$ | $(4,4)$ | 138 | $(8,8)$ | 371 |
| $896\times4864$ | $(4,4)$ | 26 | $(4,20)$ | 69 |
| $4864\times896$ | $(8,8)$ | 138 | $(12,20)$ | 371 |

타일 길이는 표 A.4의 $x_\ast/w$에 A.3절과 같은 배수를 곱해 올림하였다. 후보 길이 목록과 구간별 시간은 측정 전에 준비하였다. 후보별 점수 계산, 정렬, mask 구성은 측정에 포함하였다.

**시간 측정.** 조건별로 방법의 순서를 무작위로 섞어 3회 예열하고 30회 측정하였다. 선택 시간에는 GPU 정렬을 위한 점수와 인덱스 전송이 포함된다. Tiles와 Top-$R$은 C++로 구현해 CPU에서 실행하였다. 전체 시간은 CPU에 중요도 벡터가 준비된 시점부터 읽은 데이터를 CPU에 반환할 때까지이다. 읽기 요청과 버퍼를 준비하는 시간도 들어가므로 선택 시간과 읽기 시간의 합과 다를 수 있다. 4.4절의 프레임당 로딩 시간은 각 행렬의 선택과 SSD 읽기 시간만 합산하므로 이 준비 시간을 포함하지 않는다.

$896\times896$ 행렬의 50% 예산에서 Chunk Greedy의 후보 수는 노트북 74,241개, Jetson 18,530개였다. 같은 점수를 CPU에서 정렬해도 선택한 행은 같았고, 선택 시간은 각각 4.25 ms, 1.92 ms로 GPU 정렬의 1.04 ms, 0.92 ms보다 길었다.

#### 행렬 크기에 따른 실행 시간의 차이

`case_id`별로 측정한 30회의 중앙값을 `cases.csv`와 결합하였다. 같은 trace와 요청 비율끼리 짝지어 Tiles의 값에서 Chunk Greedy(GPU 정렬)의 값을 뺐다. 표 A.9는 행렬 크기마다 $32\times8=256$개 차이의 중앙값이다.

표 A.9. Tiles와 Chunk Greedy의 차이. 시간 열의 음수는 Tiles가 더 짧았음을 뜻한다.

| 장치 | $N\times D$ | 보존 중요도 (%p) | 선택 (ms) | 읽기 (ms) | 전체 (ms) |
| --- | --- | ---: | ---: | ---: | ---: |
| 노트북 | $896\times128$ | $+0.52$ | $-0.17$ | $+0.00$ | $-0.17$ |
|  | $896\times896$ | $-1.82$ | $-1.07$ | $+0.02$ | $-1.05$ |
|  | $896\times4864$ | $-1.11$ | $-1.11$ | $+0.06$ | $-1.03$ |
|  | $4864\times896$ | $-0.83$ | $-1.93$ | $+0.11$ | $-1.86$ |
| Jetson | $896\times128$ | $+0.00$ | $-0.65$ | $+0.00$ | $-0.67$ |
|  | $896\times896$ | $-1.91$ | $-0.91$ | $+0.05$ | $-0.90$ |
|  | $896\times4864$ | $-1.34$ | $-1.41$ | $-0.08$ | $-1.56$ |
|  | $4864\times896$ | $-0.66$ | $-1.33$ | $-0.03$ | $-1.38$ |

두 장치와 네 가지 행렬 크기에서 읽기 시간 차이의 중앙값은 절댓값으로 최대 약 0.11 ms였다. Tiles의 선택 시간은 0.17–1.93 ms, 전체 시간은 0.17–1.86 ms 짧았다. 선택을 수행하는 조건($f<1$)별 중앙값의 범위로 보면, 행렬당 선택 시간은 Chunk Greedy가 0.17–2.62 ms, 기준 길이의 Tiles가 0.01–0.08 ms였다.

#### 타일 길이에 따른 선택 시간과 읽기 시간

표 A.10. $896\times896$ 행렬의 50% 예산에서 타일 길이별 중앙값(보존 중요도는 %, 시간은 ms). 기준 길이($1s$)는 노트북 138행, Jetson 371행이며 1행은 Top-$R$에 해당한다.

| 배율 | 노트북 $B$ | 노트북 보존 | 노트북 선택 | 노트북 읽기 | 노트북 전체 | Jetson $B$ | Jetson 보존 | Jetson 선택 | Jetson 읽기 | Jetson 전체 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| $2s$ | 275 | 57.22 | 0.01 | 0.43 | 0.46 | 741 | 55.48 | 0.03 | 0.53 | 0.66 |
| $1.75s$ | 240 | 57.33 | 0.01 | 0.41 | 0.45 | 648 | 55.48 | 0.03 | 0.53 | 0.67 |
| $1.5s$ | 206 | 58.48 | 0.01 | 0.46 | 0.49 | 556 | 55.48 | 0.03 | 0.53 | 0.66 |
| $1.25s$ | 172 | 59.57 | 0.01 | 0.42 | 0.46 | 463 | 55.48 | 0.03 | 0.53 | 0.66 |
| $1s$ | 138 | 57.74 | 0.01 | 0.41 | 0.45 | 371 | 56.01 | 0.04 | 0.62 | 0.76 |
| $s/2$ | 69 | 60.68 | 0.01 | 0.39 | 0.43 | 186 | 58.96 | 0.04 | 0.55 | 0.69 |
| $s/2^2$ | 35 | 61.59 | 0.01 | 0.39 | 0.43 | 93 | 59.68 | 0.04 | 0.57 | 0.72 |
| $s/2^3$ | 18 | 63.02 | 0.01 | 0.43 | 0.47 | 47 | 61.17 | 0.04 | 0.57 | 0.72 |
| $s/2^4$ | 9 | 65.21 | 0.01 | 0.51 | 0.56 | 24 | 62.21 | 0.04 | 0.58 | 0.74 |
| $s/2^5$ | 5 | 67.95 | 0.02 | 0.69 | 0.73 | 12 | 64.47 | 0.04 | 0.68 | 0.84 |
| $s/2^6$ | 3 | 69.44 | 0.02 | 0.94 | 0.99 | 6 | 67.41 | 0.05 | 0.97 | 1.14 |
| $s/2^7$ | 2 | 70.72 | 0.02 | 1.24 | 1.29 | 3 | 69.66 | 0.06 | 1.57 | 1.74 |
| $s/2^8$ | — | — | — | — | — | 2 | 70.74 | 0.06 | 2.03 | 2.21 |
| Top-$R$ | 1 | 74.02 | 0.03 | 1.99 | 2.05 | 1 | 74.01 | 0.08 | 3.55 | 3.75 |

그림 A.3, A.4에서는 4.3절에서 전체 시간으로 비교한 결과를 선택 시간과 읽기 시간으로 나누어 보여 준다. 표 A.10에서 기준 길이를 절반 수준으로 줄였을 때에는 오히려 두 장치에서 모두 읽기 시간이 짧아졌다. 하지만 1행까지 줄이면 읽기 시간은 노트북에서 1.99 ms, Jetson에서 3.55 ms로 늘었다. 따라서 기준 길이는 짧은 구간을 줄이기 위한 선택이며, 실측 시간을 최소화하는 길이로 해석할 수는 없다.

<figure class="report-figure report-figure--wide">
  <img src="figures/03/01_selection_latency_896x896.png" alt="노트북 $896\times896$ 행렬의 보존 중요도와 선택 시간">
  <p align="center"><small>(a) 노트북</small></p>
  <img src="figures/03/01_selection_latency_896x896_jetson.png" alt="Jetson Orin Nano $896\times896$ 행렬의 보존 중요도와 선택 시간">
  <p align="center"><small>(b) Jetson Orin Nano</small></p>
  <figcaption><em>그림 A.3. $896\times896$ 행렬의 보존 중요도와 선택 시간. 점선은 Chunk Greedy(GPU 정렬)이다. 가로축은 로그 척도이며 패널에 따라 범위가 다르다. 요청 비율이 100%인 점에서는 선택을 생략하므로 측정 시간이 매우 짧다.</em></figcaption>
</figure>

<figure class="report-figure report-figure--wide">
  <img src="figures/03/01_io_latency_896x896.png" alt="노트북 $896\times896$ 행렬의 보존 중요도와 SSD 읽기 시간">
  <p align="center"><small>(a) 노트북</small></p>
  <img src="figures/03/01_io_latency_896x896_jetson.png" alt="Jetson Orin Nano $896\times896$ 행렬의 보존 중요도와 SSD 읽기 시간">
  <p align="center"><small>(b) Jetson Orin Nano</small></p>
  <figcaption><em>그림 A.4. $896\times896$ 행렬의 보존 중요도와 SSD 읽기 시간. 점선은 Chunk Greedy(GPU 정렬)이다. 기준 길이에서는 두 곡선이 가깝지만 타일이 1행에 가까워지면 읽기 시간이 길어진다. 가로축은 패널별 범위가 다른 로그 척도이다.</em></figcaption>
</figure>

### A.5 영상 질문 평가와 프레임당 로딩 시간 (4.4절)

**영상과 문항.** [TempCompass](https://huggingface.co/datasets/lmms-lab/TempCompass/tree/c8a67d88a3bc6fd4b2f9ae2f9e112668fbe05722)(`c8a67d8`)의 410개 영상 중 평가용 100개를 먼저 뽑고 나머지에서 보정용 25개를 뽑았다(pandas `sample`, 두 번 모두 `random_state=0`). 영상마다 등간격으로 32개 프레임을 추출하였다. 한 프레임은 196개 토큰이다.

**행 재배열.** [LLaVA-OneVision-Qwen2-0.5B](https://huggingface.co/llava-hf/llava-onevision-qwen2-0.5b-ov-hf/tree/74dd0bf867a4cda7950c17663794267c60cf4b40)(`74dd0bf`, float16)의 언어 모델은 24개 block으로 이루어진다. 각 block의 7개 projection에서 보정 영상 800개 프레임 중 각 행이 중요도 상위 절반에 든 횟수를 세었다. Chunk Greedy와 Tiles는 횟수가 많은 행부터 저장한 순서를, Top-$R$과 Dense는 원래 순서를 사용하였다.

**예산 배분.** 보정 영상의 가운데 프레임 25개로 TEAL [6]을 수행하였다. Projection $p$의 크기를 $N_p\times D_p$, 배분 비율을 $f_p$라 하면, 한 단계에서 한 projection의 $f_p$를 $0.05N_qD_q/(N_pD_p)$만큼 줄였다. 첨자 $q$는 `q_proj`를 뜻한다. 후보마다 중요도가 큰 행을 남겼을 때 Dense의 block 출력과 생기는 $L_2$ 오차를 구하고, 오차가 가장 작은 후보를 택하였다. 각 block의 입력은 Dense에서 얻었다.

모든 block에서 가중치 수로 가중한 비율 $\sum_p f_pN_pD_p/\sum_pN_pD_p$가 요청 비율 이하가 되면 $R_p=\max(1,\lfloor f_pN_p\rfloor)$를 기록하였다. 두 장치에 같은 `budgets.csv`와 `orders.npz`를 사용하였다.

표 A.11. Projection별 평균 행 예산(%). 마지막 줄은 열 수를 반영한 가중치 예산이다.

| Projection | $N_p\times D_p$ | 30% | 50% | 70% |
| --- | --- | ---: | ---: | ---: |
| `q_proj` | $896\times896$ | 22.6 | 26.8 | 36.4 |
| `k_proj` | $896\times128$ | 47.4 | 59.1 | 66.4 |
| `v_proj` | $896\times128$ | 76.6 | 81.0 | 86.9 |
| `o_proj` | $896\times896$ | 34.5 | 41.6 | 51.4 |
| `gate_proj` | $896\times4864$ | 25.7 | 47.4 | 68.7 |
| `up_proj` | $896\times4864$ | 40.1 | 66.0 | 86.6 |
| `down_proj` | $4864\times896$ | 22.0 | 41.0 | 63.3 |
| 전체 가중치 대비 배정량 |  | 29.7 | 49.9 | 69.8 |

Chunk Greedy와 Tiles에는 A.4절의 장치별 실측 지연 함수를 주었고, Chunk Greedy는 표 A.8의 후보 간격과 GPU 정렬을 사용하였다. 두 장치 모두 `k_proj`, `v_proj`에서는 $B>N$이므로 Tiles는 길이 $R_p$의 단일 구간을 고른다.

#### 문항별 채점과 프레임별 시간 집계

정확도는 가중치를 메모리에 두고, 선택되지 않은 입력 채널을 0으로 만들어 측정하였다. 각 문항의 첫 답변 토큰에서 보기 문자에 해당하는 logit 중 가장 큰 것을 골라 정답과 비교하였다. `answers.csv`의 `correct`를 정답 100, 오답 0으로 바꾸어 평균하면 정답률이다.

정답률의 95% 신뢰구간은 391문항을 복원 추출하여 BCa bootstrap으로 계산하였다(10,000회, 난수 시드 0). 표 A.12에서는 같은 `question_id`끼리 두 방법의 점수 차이를 먼저 구한 뒤 그 차이를 재표집하였다. 재표집 단위는 문항이므로 같은 영상의 여러 문항 사이에 있을 수 있는 상관은 반영하지 않았다.

표 A.12. 문항별로 짝지은 정확도 차이(Tiles $-$ Chunk Greedy, %p)와 95% 신뢰구간

| 장치 | 30% | 50% | 70% |
| --- | ---: | ---: | ---: |
| 노트북 | $-1.5\;[-4.1,\,0.8]$ | $+0.5\;[-1.8,\,2.8]$ | $+1.0\;[-0.5,\,2.8]$ |
| Jetson | $0.0\;[-2.3,\,2.3]$ | $-0.3\;[-2.8,\,2.3]$ | $+0.5\;[-1.0,\,2.3]$ |

표 A.13. 영상 질문 정확도(%, 대괄호는 95% 신뢰구간)와 프레임당 시간(ms). Dense의 선택 시간은 전체 행을 가리키는 mask를 만드는 시간이다.

| 방법 | $f$ | 노트북 정확도 (%) | 노트북 선택 | 노트북 읽기 | 노트북 로딩 | Jetson 정확도 (%) | Jetson 선택 | Jetson 읽기 | Jetson 로딩 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Dense | 1.0 | 52.2 [47.3, 57.0] | 0.9 | 153.0 | 154.0 | 51.9 [47.1, 56.8] | 4.3 | 262.0 | 266.3 |
| Top-$R$ | 0.3 | 47.6 [42.7, 52.6] | 13.5 | 508.3 | 522.0 | 47.1 [42.2, 51.9] | 40.4 | 861.5 | 902.0 |
|  | 0.5 | 49.1 [44.2, 54.0] | 13.6 | 623.3 | 636.9 | 49.4 [44.5, 54.2] | 40.6 | 1041.1 | 1081.6 |
|  | 0.7 | 51.4 [46.5, 56.3] | 13.6 | 591.0 | 604.6 | 51.4 [46.5, 56.3] | 40.8 | 1004.6 | 1045.5 |
| Chunk Greedy | 0.3 | 46.3 [41.4, 51.2] | 70.8 | 74.5 | 145.4 | 46.0 [41.2, 50.9] | 98.6 | 109.7 | 208.5 |
|  | 0.5 | 48.1 [43.2, 53.2] | 77.5 | 103.4 | 180.7 | 49.4 [44.5, 54.2] | 102.2 | 156.2 | 258.7 |
|  | 0.7 | 50.6 [45.8, 55.5] | 86.6 | 144.4 | 230.2 | 50.6 [45.8, 55.5] | 106.5 | 200.1 | 307.8 |
| Tiles | 0.3 | 44.8 [39.9, 49.6] | 1.8 | 80.2 | 82.1 | 46.0 [41.2, 50.9] | 6.9 | 109.9 | 116.8 |
|  | 0.5 | 48.6 [43.7, 53.5] | 1.8 | 107.9 | 109.8 | 49.1 [44.2, 54.0] | 6.9 | 156.4 | 163.2 |
|  | 0.7 | 51.7 [46.8, 56.5] | 1.8 | 126.5 | 128.3 | 51.2 [46.3, 56.0] | 6.8 | 196.6 | 203.4 |

프레임당 시간은 평가용으로 추출한 영상 ID 목록의 첫 영상에서만 측정하였다. 처음 두 프레임은 예열에 사용하였다. 각 프레임을 처리하며 168개 projection마다 선택한 행과 선택 시간을 기록하고, 이후 해당 행을 SSD의 파일에서 CPU 메모리로 읽었다. Top-$R$은 CPU의 PyTorch 정렬로 실행하였다.

프레임 $t$에서 각 projection의 선택 시간과 읽기 시간을 각각 더한 값을 $S_t$와 $U_t$라 하면, 표 A.13의 세 시간은 각각 $S_t$, $U_t$, $S_t+U_t$의 30개 프레임에 대한 중앙값이다. 선택과 읽기의 중앙값을 더한 값은 로딩 시간의 중앙값과 다를 수 있다.

## Abstract

**Tile-Based Selective Weight Loading under SSD Throughput Saturation**

<p align="right">
Handong Seol<br>
Department of Computer Science and Engineering<br>
The Undergraduate School<br>
Seoul National University
</p>

When a large language or vision-language model (VLM) runs on a portable device, weights that do not fit in DRAM stay on flash, and only the rows important for the current input are read. Because SSD throughput rises with request size and then saturates, read time for a fixed row budget depends on how contiguous the selected rows are. Neuron Chunking by Yang et al. models this behavior, selects rows greedily (Chunk Greedy), and formulates row selection as maximizing retained importance per unit of estimated read time.

This thesis shows that, because that formulation only bounds the row count from above, a single contiguous chunk is always optimal, and restates the problem as selecting exactly $R$ rows. It then introduces a two-line latency model that approximates chunk read time with two line segments meeting at the saturation breakpoint. On this model, Global DP finds the optimal mask via dynamic programming and Dinkelbach's method, and Tiles selects fixed-length tiles in expected $O(N)$ time. Furthermore, when every selected chunk reaches the breakpoint, estimated read time is minimized, so the fraction of Top-$R$ importance ($R$ most important rows) retained directly guarantees the same fraction of the optimal objective value.

On both a laptop SSD and a Jetson Orin Nano SSD, the two-line model closely approximated measured chunk read times (test MAPE 3.4% and 5.3%). Under this model, Tiles with tile width at or above the breakpoint lay near the Global DP optimal curve alongside Chunk Greedy, and converged smoothly toward Top-$R$ as the tile width decreased. In direct SSD measurements, read times were similar while per-matrix selection time dropped from 0.2–2.6 ms to 0.01–0.08 ms, shortening total time across all matrix shapes. Across all linear projections of LLaVA-OneVision-Qwen2-0.5B, Tiles matched Chunk Greedy in video QA accuracy and read time while cutting per-frame selection time from 71–107 ms to 2–7 ms, keeping total loading time below full-weight loading at every budget.

**Keywords: selective weight loading, SSD throughput saturation, activation sparsification, dynamic programming, fractional programming, on-device inference**
