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
  .report-measurement-setup p {
    line-height: 1.45;
    margin-bottom: 0.6em;
  }
  .markdown-preview table {
    break-inside: avoid;
    page-break-inside: avoid;
  }
}
</style>

## 국문초록

휴대용 기기에서 대형 언어 모델이나 시각-언어 모델(VLM)을 실행할 때에는 DRAM에 올리지 못한 가중치를 플래시에 두고, 입력마다 중요한 행만 선택하여 읽는 방법이 쓰인다. SSD의 처리량은 요청 크기가 커질수록 증가하다가 포화되므로, 같은 수의 행을 읽더라도 선택한 행이 얼마나 연속되어 있는지에 따라 읽기 시간이 달라진다. Yang 등의 Neuron Chunking은 이 점을 반영하여 greedy 선택 방법(본 논문의 Chunk Greedy)과 추정 읽기 시간당 중요도를 최대화하는 행 선택 문제를 제안하였다.

본 논문은 이 문제가 행 수의 상한만 제약하기 때문에 단일 연속 구간이 항상 최적해가 됨을 보이고, 정확히 $R$개의 행을 선택하는 문제로 바꾼다. 이어서 포화 전환점을 기준으로 연속 구간의 읽기 시간을 두 직선으로 근사한 two-line 지연 모델을 도입한다. 이를 바탕으로 동적계획법과 Dinkelbach 방법으로 최적 mask를 구하는 Global DP와, 일정 길이의 타일을 단위로 행을 선택하는 Tiles를 제시한다. 또한 선택한 모든 구간의 길이가 전환점 이상이면 추정 읽기 시간이 최소가 되므로, 중요도 상위 $R$개 행(Top-$R$) 대비 보존한 중요도 비율만큼 최적 목적함수 값도 보장됨을 보인다.

노트북과 Jetson Orin Nano의 두 SSD에서 two-line 모델은 측정된 구간 읽기 시간을 작은 오차(test MAPE 3.4%, 5.3%)로 근사하였다. 이 지연 모델 아래에서 타일 길이를 전환점 이상으로 둔 Tiles는 Chunk Greedy와 함께 Global DP 최적 곡선 근처에 놓였으며, 타일 길이를 줄이면 Top-$R$로 연속적으로 수렴하였다. 실제 SSD 측정에서도 두 방법의 읽기 시간은 비슷하였으나 행렬당 선택 시간이 0.2–2.6 ms에서 0.01–0.08 ms로 줄어 전체 시간이 단축되었다. 이어서 LLaVA-OneVision-Qwen2-0.5B의 모든 선형 projection에 적용한 결과, 두 방법의 영상 질문 정확도와 읽기 시간은 비슷하였고 프레임당 선택 시간이 71–107 ms에서 2–7 ms로 줄어 Tiles는 모든 예산에서 전체 행을 읽는 것보다 짧은 로딩 시간을 유지하였다.

**주요어: 선택적 가중치 로딩, SSD 처리량 포화, activation sparsification, 동적계획법, 분수 계획법, on-device 추론**

## 제 1 장 서론

### 제 1 절 연구 배경

휴대용 기기에서 대형 언어 모델(LLM)이나 시각-언어 모델(VLM)을 실행할 때에는 DRAM 용량이 모델 전체를 담기에 부족한 경우가 많다. 이에 가중치를 플래시에 저장해 두고, 입력마다 중요할 것으로 예상되는 행만 선택하여 DRAM으로 읽어 오는 방법이 연구되어 왔다 [1]. 영상을 프레임 단위로 처리하는 VLM에서는 행을 선택하고 읽는 일이 프레임마다 모든 가중치 행렬에서 반복된다.

플래시에서 행을 읽는 시간은 읽는 양뿐 아니라 선택한 행들의 배치에도 좌우된다. SSD의 처리량은 요청 크기가 커질수록 증가하다가 일정 크기에서 포화되므로 [2], 같은 수의 행을 읽더라도 행들이 연속되어 있을수록 읽기 시간이 짧다. Yang 등 [3]의 Neuron Chunking은 연속 구간의 길이별 읽기 시간을 측정하고, 추정 읽기 시간당 중요도가 높은 후보 구간부터 고르는 greedy 방법(이하 **Chunk Greedy**)을 제안하였다.

본 논문은 Neuron Chunking의 다음 두 가지 점에서 출발한다.

- **문제의 최적해**: Neuron Chunking이 제안한 최적화 문제는 행 수의 상한만 제약한다. 이 경우 단일 연속 구간이 항상 최적해가 되어, 행 예산을 채우는 여러 구간의 선택을 평가하는 기준이 되지 못한다.
- **선택 시간**: Chunk Greedy는 여러 길이와 위치의 후보 구간에 점수를 매기고 정렬한다. $896\times896$ 가중치 행렬에서 행 절반을 고르는 데 노트북은 1.04 ms, Jetson Orin Nano는 0.92 ms가 걸렸고, 그 행들을 SSD에서 읽는 데에는 각각 0.38 ms, 0.52 ms가 걸렸다(4.3절).

### 제 2 절 연구 내용

본 논문의 내용은 다음과 같다.

1. Neuron Chunking 문제의 최적해가 단일 연속 구간임을 보이고(3.1절), 정확히 $R$개의 행을 선택하는 문제로 다시 정의한다(3.2절).
2. 포화 전환점을 기준으로 연속 구간의 읽기 시간을 두 직선으로 근사한 two-line 지연 모델을 도입하고, 구간 벡터의 합으로 고정 예산에서의 최소 추정 읽기 시간 조건을 정리한다(3.3절).
3. Dinkelbach 방법으로 비율 최대화 문제를 고정된 $q$의 선형 목적함수 문제로 바꾸고(3.4절), 각 단계를 동적계획법으로 풀어 최적 mask를 구하는 Global DP를 제시한다(3.5절).
4. 일정 길이의 타일을 단위로 행을 선택하는 Tiles를 제안한다. 계산 시간은 평균 $O(N)$이다(3.6절).
5. 선택한 모든 구간의 길이가 전환점 이상이면 추정 읽기 시간이 최소가 되므로, 중요도 상위 $R$개 행(Top-$R$) 대비 보존한 중요도 비율만큼 최적 목적함수 값도 보장됨을 보인다(3.7절).

실험은 노트북과 Jetson Orin Nano의 두 장치에서 수행하였으며, 결과는 다음과 같다.

- **지연 모델**: 포화 전환점이 다른 두 SSD(208 KiB, 636 KiB)의 구간 읽기 시간을 two-line 모델이 각각 test MAPE 3.4%, 5.3%로 근사하였다.
- **최적해와의 비교**: 지연 모델의 중요도–추정 읽기 시간 평면에서 전환점 이상의 타일 길이를 쓴 Tiles와 Chunk Greedy는 Global DP 최적 곡선과 거의 겹쳤고, 타일 길이를 줄이면 Top-$R$로 수렴하였다.
- **단일 행렬의 시간**: 실제 SSD 읽기 시간은 두 방법이 비슷하였으나, 행렬당 선택 시간이 0.2–2.6 ms에서 0.01–0.08 ms로 줄어 전체 시간이 단축되었다.
- **VLM 적용**: LLaVA-OneVision-Qwen2-0.5B의 168개 projection에서 두 방법의 영상 질문 정확도와 프레임당 읽기 시간은 비슷하였다. 그러나 프레임당 선택 시간이 Chunk Greedy는 71–107 ms로 누적되어 예산이 클 때 모든 행을 읽는 것보다 느려진 반면, Tiles는 2–7 ms에 그쳐 모든 조건에서 더 빨랐다.

### 제 3 절 논문의 구성

2장에서는 SSD의 처리량 포화 특성을 살펴본 뒤 행 선택 mask의 중요도와 추정 읽기 시간을 정의하고, Neuron Chunking의 목적함수와 선택 방법을 정리한다. 3장에서는 문제를 다시 정의하고 two-line 모델, Global DP, Tiles와 최적값에 대한 보장을 제시한다. 4장에서는 두 장치에서 수행한 지연 모델 적합, 지연 모델에서의 선택 방법 비교, 단일 행렬의 시간 측정, VLM 적용의 네 실험을 다룬다. 5장에서 결론을 맺는다. 실험을 재현하는 자료는 부록에 정리하였다.

## 제 2 장 배경

이 장에서는 먼저 SSD의 처리량이 요청 크기에 따라 포화되는 특성을 살펴보고(2.1절), 이를 바탕으로 플래시에 저장된 가중치 행렬에서 읽을 행을 고르는 문제를 순서대로 구성한다. 2.2절과 2.3절에서는 읽을 행을 나타내는 이진 mask와 연속 구간 분할을 도입하고, 2.4절과 2.5절에서는 각각 중요도와 추정 읽기 시간을 정의한다. 이어서 2.6절에서는 두 양을 결합한 행 선택의 목적함수를, 2.7절에서는 Neuron Chunking의 greedy 선택 방법인 Chunk Greedy를 정리한다.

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

휴대용 기기에서 LLM이나 VLM을 실행할 때 DRAM이 부족하면 가중치를 플래시에 저장해 두고, 입력마다 필요한 행만 읽어 오는 activation sparsification을 사용한다 [1]. 입력 채널이 $N$개, 출력 채널이 $D$개인 선형 projection에서 입력 채널 $i$에 곱해지는 가중치 벡터 $w_i\in\mathbb R^D$를 플래시의 행 $i$에 저장하자. 읽을 행을 선택 mask $M=(M_0,\ldots,M_{N-1})\in\{0,1\}^N$으로 나타내어 $M_i=1$인 행만 읽으면, 입력 $x=(x_0,\ldots,x_{N-1})\in\mathbb R^N$에 대한 출력을 부분합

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

제외된 행 $i$가 출력에 만드는 오차는 $x_iw_i$이므로, 입력 activation의 크기가 큰 채널일수록 출력에 미치는 영향이 크다. 토큰 수가 $H$인 입력에서 토큰 $t$의 채널 $i$ activation을 $a_{t,i}$라 할 때, 행 $i$의 중요도 $v_i$와 mask $M$이 보존하는 중요도 $I(M)$은 다음과 같이 정의한다 [3].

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

이제 각 mask $M\in\{0,1\}^N$에 대해 중요도 $I(M)$과 추정 읽기 시간 $L(M)$이 정해졌으므로, 행 예산 $R$에서 무엇을 최적화할지가 문제로 남는다. 중요도가 가장 큰 $R$개 행을 고르는 **Top-$R$**은 $\|M\|_1=R$에서 $I(M)$만 최대화한다. 그러나 중요한 행들이 플래시에서 넓게 흩어져 있으면 짧은 구간을 많이 읽게 되어 $L(M)$이 커지며, 특히 채널 중요도가 고르게 분포하는 VLM에서는 산발적 읽기에 따른 지연이 크다.

Yang 등 [3]의 Neuron Chunking은 중요도와 읽기 시간을 함께 반영하기 위해, 행 예산 $R$ 아래에서 단위 추정 읽기 시간당 중요도를 최대화하는 다음 문제를 제안하였다.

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

이 장에서는 먼저 Neuron Chunking 문제의 최적해가 단일 연속 구간이 됨을 보이고, 문제를 정확히 $R$개 행을 선택하는 형태로 바꾼다. 이어서 SSD의 처리량 포화를 반영한 two-line 지연 모델을 도입한 뒤, Dinkelbach 방법과 동적계획법으로 최적 mask를 구하는 Global DP, 계산이 가벼운 선택 방법인 Tiles, 그리고 선택한 mask가 최적값에 얼마나 가까운지에 대한 보장을 차례로 제시한다.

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

이므로 행 예산을 만족한다. 앞선 부등식에 의해 $C^\star$의 비율은 $M^\star$보다 작지 않고, $M^\star$의 최적성에 의해 더 클 수도 없다. 따라서 $C^\star$도 최적해다.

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
  <figcaption><em>그림 3.1: 처리량 포화와 two-line 모델의 구간 벡터 해석. (a) 구간 길이가 $\ell_0$ 이상이면 처리량이 포화된다. (b) 이에 대응하는 two-line 모델에서 $|C|<\ell_0$인 구간 벡터는 기울기가 $\alpha$보다 크고, $|C|\ge\ell_0$인 구간 벡터는 원점을 지나는 최소 기울기 $\alpha$ 직선 위에 놓인다. (c) 가로축 예산 $R$까지 구간 벡터들을 더할 때, 길이가 $\ell_0$ 이상인 구간들의 합은 구간 수와 관계없이 최소 추정 읽기 시간 $(R,\alpha R)$에 도달한다.</em></figcaption>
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
  <figcaption><em>그림 3.2: $(q,\,I(M)-qL(M))$ 평면에서의 Dinkelbach 탐색. 가능한 각 mask $M$은 가로축 절편이 $I(M)/L(M)$인 감소 직선에 대응하므로, 최적 비율 $q^\star$는 가장 오른쪽 가로축 교점이다. 각 단계는 현재 $q_k$에서 가장 높이 있는 직선 $M_k$를 찾고 그 직선의 가로축 교점 $q_{k+1}=I(M_k)/L(M_k)$로 이동한다.</em></figcaption>
</figure>

앞 절의 two-line 지연 모델 아래에서 3.2절의 최적 비율을

$$
q^\star=
\max_{\substack{M\in\{0,1\}^N\\\|M\|_1=R}}
\frac{I(M)}{L(M)}
$$

이라 하자($1\le R\le N$, $v_i\ge0$). 분자와 분모가 모두 구간 합인 비율은 부분문제끼리 바로 더할 수 없으므로 동적계획법을 직접 적용하기 어렵다.

이를 해결하기 위해 가능한 각 mask $M$ ($\|M\|_1=R$)을 가로축이 $q$이고 세로축이 $I(M)-qL(M)$인 평면 위의 직선으로 나타내자(그림 3.2). 모든 가능한 mask는 $L(M)\ge T(R)>0$을 만족하므로 각 직선은 음의 기울기 $-L(M)$을 가지며, 세로값이 $0$이 되는 가로축 교점이 바로 그 mask의 목적함수 값 $q=I(M)/L(M)$이다. 따라서 비율 $I(M)/L(M)$을 최대화하는 문제는 직선들의 가로축 교점 중 가장 오른쪽에 있는 점 $q^\star$를 찾는 문제와 같다.

Dinkelbach 방법 [4]은 고정된 $q$에서 가장 높이 있는 직선의 높이를 구하는 선형 목적함수 문제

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

으로 갱신한다. 양의 높이에서 음의 기울기로 내려가므로 교점은 항상 오른쪽으로 이동하며($q_k<q_{k+1}\le q^\star$), 가능한 mask의 수가 유한하므로 정확한 산술 아래에서는 유한 번의 반복 만에 $q^\star$에 도달한다. 구현에서는 길이 $R$의 단일 연속 구간 중 중요도가 가장 큰 mask에서 시작하고, float64 반올림 오차를 고려해 상대 허용 오차 $10^{-6}$에서 종료한다.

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

구간 읽기 시간 $L(C)=T(|C|)$는 연속된 $1$ 구간 전체의 길이에 따라 정해지므로, 마지막으로 제외한 행($0$)을 경계로 자르면 오른쪽이 하나의 온전한 구간이 되어 왼쪽과 독립적으로 분리된다. 이때 경계 $0$ 하나를 떼어낼 때마다 제외한 행의 개수가 정확히 $1$씩 줄어들므로, 제외한 행($0$)의 개수 $z$와 선택한 행($1$)의 개수 $r$을 상태로 잡는다.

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
  <figcaption><em>그림 3.4: Tiles의 두 비중첩 타일 배치 $\mathcal T_1,\mathcal T_2$. 시작 위치를 반 타일($d=\lfloor B/2\rfloor$)만큼 어긋나게 둔 두 배치에서 각각 중요도 $I(C)$가 큰 상위 $K$개 타일을 선택하며, $\mathcal T_1$의 타일 경계에 걸려 나뉘는 고중요도 구간을 $\mathcal T_2$가 온전히 포착한다.</em></figcaption>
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

이다. 끝 행이 $N-1$을 넘는 타일은 제외하고, 각 배치에서 mask를 독립적으로 구성한다(그림 3.4). 반 타일만큼 어긋난 $\mathcal T_2$는 중요한 행들이 $\mathcal T_1$의 타일 경계에 걸려 나뉘는 경우를 보완한다.

행 예산을

$$
R=KB+r,
\qquad
K=\left\lfloor\frac RB\right\rfloor,
\qquad
0\le r<B
$$

로 나누고, 각 배치에서 중요도 $I(C)$가 큰 상위 $K$개 타일을 선택한다. $r>0$이면 선택한 타일과 겹치지 않는 길이 $r$의 연속 구간 중 중요도가 가장 큰 구간을 하나 추가하고, $R<B$이면 중요도가 가장 큰 길이 $R$의 연속 구간을 선택한다. 두 배치에서 얻은 mask 중 $I(M)/L(M)$이 큰 것을 $M_{\mathrm{Tiles}}$로 택한다. 중요도 누적합과 상위 $K$개 부분 선택을 이용하므로, 고정된 $B$에서 시간 복잡도는 평균 $O(N)$, 메모리 복잡도는 $O(N)$이다.

#### 3.6.2 $B=1$에서의 중요도 최대화

$B=1$이면 $d=0$이어서 두 배치가 모두 개별 행 $\{C_{0,1},\ldots,C_{N-1,1}\}$이 되고, $K=R$, $r=0$이므로 중요도가 가장 큰 $R$개 행을 그대로 고르게 된다. 따라서 $B=1$인 Tiles는 Top-$R$과 일치하며, $\|M\|_1=R$인 모든 mask 가운데 중요도 $I(M)$을 전역 최대화한다. 반면 선택한 행들이 넓게 흩어져 있으면 짧은 구간이 많아져 추정 읽기 시간 $L(M)$이 커진다.

#### 3.6.3 $B\ge\ell_0$에서의 추정 읽기 시간 최소화

$B\ge\ell_0$이고 $R\ge B$이면 선택한 $K$개 완전 타일의 길이가 모두 전환점 $\ell_0$ 이상이다. 그림 3.1(c)에서 이 타일들의 구간 벡터는 모두 최소 기울기 직선 $y=\alpha x$를 따라 이동하므로, 추가 지연은 완전 타일과 합쳐지지 않은 잔여 구간에서만 발생할 수 있다. 따라서

$$
\alpha R
\le L(M_{\mathrm{Tiles}})
\le\alpha(R-r)+T(r)
$$

이다. 특히 $r=0$이거나 잔여 구간이 완전 타일과 인접해 합쳐지면 모든 구간의 길이가 $\ell_0$ 이상이 되어 전역 최소 추정 읽기 시간 $L(M_{\mathrm{Tiles}})=\alpha R$을 달성한다. 이처럼 타일 길이 $B$를 $1$에서 $\ell_0$ 이상으로 늘리면 중요도 최대화에서 추정 읽기 시간 최소화로 선택 기준이 연속적으로 이동한다.

### 제 7 절 최적 비율에 대한 하한 보장

행 예산 $\|M\|_1=R$인 임의의 mask $M$에 대해 목적함수 비율을 $q(M)=I(M)/L(M)$이라 쓰고, 중요도가 가장 큰 $R$개 행을 고른 Top-$R$ mask의 중요도를 $I_T$라 하자. 가능한 모든 mask는 $I(M)\le I_T$(3.6.2절)와 $L(M)\ge\alpha R$(3.3절)을 만족하므로 최적 비율은 $q^\star\le I_T/(\alpha R)$이다. 따라서 $I_T>0$일 때 임의의 mask $M$에 대해 다음 하한이 성립한다.

$$
\boxed{
\frac{q(M)}{q^\star}
\ge\frac{q(M)}{I_T/(\alpha R)}
=\frac{I(M)}{I_T}\,\frac{\alpha R}{L(M)}.
}
$$

우변의 첫째 항은 Top-$R$ 대비 중요도 보존율이고 둘째 항은 최소 추정 읽기 시간 $\alpha R$과 $L(M)$의 비이다. 두 항은 모두 $0$과 $1$ 사이에 있으며, Global DP로 $q^\star$를 직접 구하지 않고도 임의의 mask가 최적 비율에 얼마나 가까운지 확인할 수 있다.

특히 선택한 모든 구간의 길이가 전환점 $\ell_0$ 이상이면 $L(M)=\alpha R$이 되어 둘째 항이 $1$이므로, 하한이 중요도 보존율 하나로 단순해진다.

$$
\boxed{
\frac{q(M)}{q^\star}
\ge\frac{I(M)}{I_T}.
}
$$

이 조건에서는 추정 읽기 시간이 이미 최솟값에 도달해 있으므로, Top-$R$ 중요도의 $95\%$를 보존하면 목적함수 비율도 최적값 $q^\star$의 $95\%$ 이상이 보장된다. 여기서 하한의 달성과 비율 보장은 two-line 지연 모델의 추정 읽기 시간을 기준으로 한다.

$B\ge\ell_0$, $R\ge B$인 Tiles에서 $r=0$이거나 잔여 구간이 선택된 완전 타일과 인접하면 모든 구간의 길이가 $\ell_0$ 이상이므로 위 하한 $I(M_{\mathrm{Tiles}})/I_T$가 그대로 성립한다. 반면 $0<r<\ell_0$이고 잔여 구간이 완전 타일과 떨어져 있으면 길이 $r$인 짧은 구간 때문에 $L(M_{\mathrm{Tiles}})=\alpha R+\lambda(\ell_0-r)>\alpha R$이 되므로, 첫 식의 일반 하한이 적용된다.

## 제 4 장 실험

이 장에서는 네 가지 실험을 차례로 다룬다. 4.1절에서는 실험 장치의 구간 읽기 시간에 two-line 모델을 적합하고, 4.2절에서는 적합된 지연 모델 아래에서 선택 방법들을 최적해와 비교한다. 4.3절에서는 가중치 행렬 하나에서 행을 선택하는 시간과 SSD에서 읽는 시간을 측정하고, 4.4절에서는 VLM 전체에 적용하여 영상 질문의 정확도와 프레임당 시간을 측정한다.

모든 실험은 표 4.1의 노트북과 Jetson Orin Nano에서 같은 절차로 수행하였다. Jetson Orin Nano는 Neuron Chunking [3]이 기본 평가에 사용한 장치와 보드·SSD 구성이 같다.

표 4.1: 실험 장치

| 항목 | 노트북 | Jetson Orin Nano |
| --- | --- | --- |
| 기기 | Lenovo IdeaPad Pro 5 16AHP9 | Jetson Orin Nano Dev Kit |
| CPU | Ryzen 7 8845HS (8C/16T) | Cortex-A78AE (6C, 1.728 GHz) |
| 메모리 | 13.4 GiB | 7.4 GiB (CPU·GPU 공유) |
| GPU | RTX 3050 Laptop (6 GB) | 내장 Orin GPU |
| SSD | WD_BLACK SN850X 1 TB (PCIe 4.0) | SK hynix Gold P31 500 GB (PCIe 3.0) |
| 파일 시스템 | btrfs, 스케줄러 `none` | ext4, 스케줄러 `none` |
| 운영체제 | Fedora Linux 44 (kernel 7.2.10) | Ubuntu 22.04.5 (R36.4.4, `MAXN_SUPER`) |

### 제 1 절 Chunk 크기에 따른 SSD 읽기 시간

이 절에서는 두 장치의 chunk 크기별 읽기 시간을 측정하여 3.3절의 two-line 모델을 적합한다. 적합에 쓰지 않은 반복 측정값으로 예측 오차를 평가하고, 4.2절의 알고리즘 비교에 사용할 지연 함수를 정한다.

#### 4.1.1 측정 설정

두 장치의 SSD에 저장한 128 MiB 파일을 대상으로, 6개 스레드와 O_DIRECT를 사용하여 구간 읽기 시간을 측정하였다. 조사한 chunk 크기는 다음 두 구간의 432개이다.

- 1–320 KiB: 1 KiB 간격
- 324–768 KiB: 4 KiB 간격

한 크기의 처리량은 2.5절에서 설명한 측정 방식에 따라 다음 순서로 추정하였다.

1. 같은 크기의 chunk 사이에 32 KiB를 비워 두고, chunk 수를 늘려 가며 읽는다.
2. 각 읽기 조건에서 3회 warmup 후 10회 측정하고, 그 시간의 중앙값을 사용한다.
3. 처리량의 변화가 작아지는 구간을 찾아 대표 처리량을 추정한다.

전체 크기 범위에 대한 측정은 두 장치 모두 7회 반복하였다. 각 반복에서는 크기를 방문하는 순서를 무작위로 섞어, 항상 같은 순서로 측정할 때 발생할 수 있는 영향을 줄였다.

Jetson Orin Nano에서는 읽기 하나가 커널의 I/O timeout까지 멈추는 일이 드물게 있었다. 500 ms 이상 걸린 읽기는 버리고 다시 읽었으며, 이 측정에서 버린 읽기는 229회이다.

요청 크기를 $z$ KiB, 반복 $t$에서 추정한 처리량을 $\widehat\beta_t(z)$ MiB/s라 하자. 이를 chunk당 읽기 시간으로 환산하면

$$
T_t(z)=\frac{1000z}{1024\widehat\beta_t(z)}
\qquad \mathrm{ms/chunk}
$$

이다. 모델에는 배치 처리량에서 환산한 이 chunk당 시간을 적합한다. 처리량 계산에는 O_DIRECT 정렬을 위한 padding을 제외한 논리적 요청 크기를 사용하였다.

#### 4.1.2 모델의 적합과 평가

7회 반복 중 앞의 4회를 **train 자료**, 나머지 3회를 **test 자료**라 부른다. 모델의 계수와 전환점은 모두 train 자료만으로 결정하고, 오차는 적합에 쓰지 않은 test 자료로 평가하였다. 각 요청 크기에서 train 자료의 중앙값을 $T_{\mathrm{train}}(z)$, test 자료의 중앙값을 $T_{\mathrm{test}}(z)$라 하자.

모델 적합에는 행 수 대신 요청 크기 $z$를 사용한다. 3.3절의 $\alpha,\lambda,\ell_0$에 대응하는 KiB 단위 계수와 전환점을 각각 $\alpha_z,\lambda_z,z_0$라 하자. 가중치 한 행의 크기가 $w$ KiB이면 $z=w\ell$이므로, 행 단위 모델과는 다음 관계를 갖는다.

$$
\alpha=w\alpha_z,
\qquad
\lambda=w\lambda_z,
\qquad
\ell_0=\frac{z_0}{w}.
$$

적합한 모델은 다음 세 가지이다.

- **Two-line**: 3.3절의 모델이다. 계수 제약을 유지하면서, 측정한 각 크기를 전환점 후보로 두고 비음수 최소제곱법으로 계수를 적합하였다. 그중 train RMSE가 가장 작은 전환점을 선택하였다.
- **Hinge**: 연속된 두 직선으로 구성된 비교 모델이다. 큰 요청에서 읽기 시간이 요청 크기에 정비례해야 한다는 제약을 두지 않는다. 전환점은 two-line과 같이 train RMSE로 선택하였다.
- **Affine**: 하나의 직선으로 구성된 비교 모델이다.

두 비교 모델의 식은 다음과 같다.

$$
\begin{aligned}
T_{\mathrm H}(z)&=a_{\mathrm H}+b_{\mathrm H}z+c_{\mathrm H}(z-z_{\mathrm H})_+,\\
T_{\mathrm A}(z)&=a_{\mathrm A}+b_{\mathrm A}z.
\end{aligned}
$$

여기서 $(x)_+=\max(x,0)$이다. 모든 크기에 같은 가중치를 부여하였으므로, 측정 간격이 촘촘한 320 KiB 이하 구간이 더 많은 관측값을 제공한다.

평가에는 두 지표를 사용한다. 적합된 모델의 예측값을 $\widehat T(z)$, 432개 요청 크기의 집합을 $\mathcal Z$라 하면, test 자료에 대한 두 지표는

$$
\mathrm{RMSE}=\sqrt{\frac{1}{|\mathcal Z|}\sum_{z\in\mathcal Z}\bigl(\widehat T(z)-T_{\mathrm{test}}(z)\bigr)^2},
\qquad
\mathrm{MAPE}=\frac{100}{|\mathcal Z|}\sum_{z\in\mathcal Z}\frac{\bigl|\widehat T(z)-T_{\mathrm{test}}(z)\bigr|}{T_{\mathrm{test}}(z)}
$$

이다. **RMSE**는 시간 예측의 절대적인 오차 크기를, **MAPE**는 측정값 대비 절대 오차의 평균 비율을 나타낸다. Train RMSE는 같은 식에서 $T_{\mathrm{test}}$ 대신 $T_{\mathrm{train}}$을 사용한 값이다.

#### 4.1.3 결과와 해석

그림 4.1은 두 장치에서 측정한 요청 크기별 처리량이다. 두 SSD 모두 작은 요청에서는 처리량이 빠르게 오르다가 일정 크기 이후 평평해지는 포화 형태를 보인다. 다만 노트북의 PCIe 4.0 SSD는 240 KiB 부근에서 일찍 포화하는 반면, Jetson Orin Nano의 PCIe 3.0 SSD는 더 낮은 처리량에서 더 늦게 포화한다(3점 이동 중앙값의 99% 도달 크기 $s_{99}$는 각각 233 KiB, 560 KiB).

<figure class="report-figure report-figure--wide">
  <div style="display:flex; gap:12px; align-items:flex-start;">
    <div style="flex:1;">
      <img src="figures/01/01_throughput.png" alt="노트북에서 요청 크기에 따른 처리량">
      <p align="center"><small>(a) 노트북</small></p>
    </div>
    <div style="flex:1;">
      <img src="figures/01/01_throughput_jetson.png" alt="Jetson Orin Nano에서 요청 크기에 따른 처리량">
      <p align="center"><small>(b) Jetson Orin Nano</small></p>
    </div>
  </div>
  <figcaption><em>그림 4.1: 두 장치에서 전체·train·test 자료의 읽기 시간 중앙값으로 환산한 처리량. 수직선은 train 자료의 최고 처리량 위치와 3점 이동 중앙값을 적용한 처리량의 99% 도달 위치를 나타낸다.</em></figcaption>
</figure>

Train RMSE를 최소화하는 two-line 모델의 전환점은 노트북에서 $z_0=208$ KiB, Jetson에서 $z_0=636$ KiB로 선택되었다. 이 값은 위의 두 처리량 지표와 구분한다. $z$를 KiB, 시간을 µs로 두면 적합된 two-line 모델은 각각

$$
\begin{aligned}
T^{\text{노트북}}(z)&\approx
\begin{cases}
12.22+0.1251\,z, & 0<z<208,\\
0.1838\,z, & z\ge208,
\end{cases}\\
T^{\text{Jetson}}(z)&\approx
\begin{cases}
28.11+0.2803\,z, & 0<z<636,\\
0.3245\,z, & z\ge636
\end{cases}
\end{aligned}
$$

이다. 3.3절의 기호로는 노트북이 $\alpha_z\approx0.1838\;\mathrm{\mu s/KiB}$, $\lambda_z\approx0.0588\;\mathrm{\mu s/KiB}$이고, Jetson이 $\alpha_z\approx0.3245\;\mathrm{\mu s/KiB}$, $\lambda_z\approx0.0442\;\mathrm{\mu s/KiB}$이다.

그림 4.2는 test 자료의 측정값과 모델별 예측 곡선이고, 표 4.2는 적합 오차이다. 노트북에서는 전환점 부근에서 꺾이는 two-line 곡선이 직선 하나인 affine 모델보다 측정값을 잘 따라가고, 전환점이 측정 범위 끝쪽에 놓인 Jetson에서도 포화 이후의 정비례 조건을 유지하면서 낮은 오차를 보인다. 그림 4.3의 잔차에서 보이는 국소적인 음의 구간은 그림 4.1의 일시적인 처리량 하락에 대응하며, two-line 모델은 포화 이후의 처리량을 상수로 두어 이를 단순화한다.

<figure class="report-figure report-figure--wide">
  <div style="display:flex; gap:12px; align-items:flex-start;">
    <div style="flex:1;">
      <img src="figures/01/02_model_fit.png" alt="노트북에서 Test 자료의 읽기 시간과 모델 예측 곡선">
      <p align="center"><small>(a) 노트북</small></p>
    </div>
    <div style="flex:1;">
      <img src="figures/01/02_model_fit_jetson.png" alt="Jetson Orin Nano에서 Test 자료의 읽기 시간과 모델 예측 곡선">
      <p align="center"><small>(b) Jetson Orin Nano</small></p>
    </div>
  </div>
  <figcaption><em>그림 4.2: 두 장치에서의 요청 크기별 읽기 시간 측정값과 모델 예측. Test profile은 test 자료의 중앙값이다. Two-line (free)는 표 4.2의 Two-line 모델이며, Two-line (efficiency)는 전환점을 각 장치의 train 최고 처리량 크기(240 KiB, 608 KiB)로 고정한 비교 설정이다.</em></figcaption>
</figure>

표 4.2: 두 장치에서의 모델별 전환점과 적합 오차

| 장치 | 모델 | 전환점 (KiB) | Train RMSE (µs) | Test RMSE (µs) | Test MAPE (%) |
| --- | --- | ---: | ---: | ---: | ---: |
| 노트북 | Two-line | 208 | 2.076 | 2.043 | 3.415 |
|  | Hinge | 233 | 1.814 | 1.731 | 2.707 |
|  | Affine | — | 3.887 | 3.909 | 10.467 |
| Jetson | Two-line | 636 | 5.735 | 5.967 | 5.281 |
|  | Hinge | 40 | 5.624 | 5.844 | 4.537 |
|  | Affine | — | 5.800 | 6.020 | 5.261 |

<figure class="report-figure report-figure--wide">
  <div style="display:flex; gap:12px; align-items:flex-start;">
    <div style="flex:1;">
      <img src="figures/01/03_residuals.png" alt="노트북에서 각 모델의 예측 잔차">
      <p align="center"><small>(a) 노트북</small></p>
    </div>
    <div style="flex:1;">
      <img src="figures/01/03_residuals_jetson.png" alt="Jetson Orin Nano에서 각 모델의 예측 잔차">
      <p align="center"><small>(b) Jetson Orin Nano</small></p>
    </div>
  </div>
  <figcaption><em>그림 4.3: 두 장치에서의 요청 크기별 예측 잔차. 양수는 읽기 시간의 과대 예측, 음수는 과소 예측을 의미한다.</em></figcaption>
</figure>

### 제 2 절 지연 모델에서의 선택 알고리즘 비교

이 절에서는 4.1절에서 적합한 장치별 two-line 모델 아래에서 Global DP, Chunk Greedy, Tiles, Top-$R$의 보존 중요도와 추정 읽기 시간을 비교한다. Global DP를 고정 행 예산에서의 비율 최적해로 두고, 각 방법이 이 기준에 얼마나 가까운지 확인한다. 실제 선택 계산 시간과 SSD 읽기 시간은 4.3절에서 측정한다.

#### 4.2.1 입력 자료와 지연 모델

중요도는 각 장치에서 실제 언어 모델을 실행하여 얻었다. [Qwen2.5-0.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct)에 세 개의 텍스트 입력을 주고, attention과 MLP의 projection에 들어가는 activation을 수집하였다. 채널별 activation 절댓값의 평균을 그 채널의 중요도로 삼았으며, 이 중요도 벡터 하나를 trace라 부른다. 장치마다 총 504개 trace를 사용하였다.

가중치는 원소당 2바이트이며, 입력 채널별 가중치를 한 행으로 배열했을 때 행 수를 $N$, 행당 원소 수를 $D$라 하자. Projection의 크기 $N\times D$는 다음 네 가지이다.

- $896\times128$ ($w=0.25$ KiB)
- $896\times896$ ($w=1.75$ KiB)
- $896\times4864$ ($w=9.50$ KiB)
- $4864\times896$ ($w=1.75$ KiB)

모든 방법에 4.1절에서 각 장치에 적합한 two-line 모델을 적용하였다. 한 행의 크기가 $w$ KiB이면 전환점은 $\ell_0=z_0/w$행이므로, 예를 들어 $896\times896$($w=1.75$ KiB)에서는 노트북이 $\ell_0\approx118.86$, Jetson이 $\ell_0\approx363.43$이다. 선택된 행들을 최대 연속 구간으로 합친 뒤 각 구간의 시간을 더하여 $L(M)$을 계산하였다.

각 trace에서 요청 행 비율을 $f\in\{0.1,0.2,\ldots,0.9\}$로 바꾸며

$$
R=\max\{1,\lfloor fN\rfloor\}
$$

개의 행을 예산으로 주었다.

#### 4.2.2 비교 방법과 평가 지표

비교한 방법은 다음 네 가지이다.

- **Global DP**: 정확히 $R$개 행을 선택하면서 $I(M)/L(M)$을 최대화하는 3.4–3.5절의 방법이다. 다른 방법을 평가하는 기준으로 사용한다.
- **Top-$R$**: 중요도가 가장 큰 $R$개 행을 선택한다.
- **Tiles**: 3.6절의 방법이다. 타일 길이는 각 장치의 전환점을 올림한 $B=\lceil\ell_0\rceil$를 기본으로 하고, 이보다 길거나 짧은 길이도 함께 시험하였다.
- **Chunk Greedy**: 2.7절의 greedy 방법이다. 다른 방법과 같은 장치별 two-line 모델을 주었다. 후보 설정은 원 논문을 따라 두 장치 모두 $\ell_{\min}=\Delta\ell=J=8$ KiB($4864\times896$에서는 $\ell_{\min}=\Delta\ell=12$ KiB, $J=16$ KiB)로 두고, 최대 크기는 각 장치의 $s_{99}$(233 KiB, 560 KiB)로 두었다.

Global DP, Tiles, Top-$R$은 예산을 모두 채우지만, Chunk Greedy는 더 적은 행을 선택할 수 있다. 비교에는 각 방법이 실제로 반환한 mask의 중요도와 추정 읽기 시간을 사용하였다.

평가에는 두 지표를 사용한다. **보존 중요도**는 전체 중요도 중 mask가 보존한 비율이다. **DP 대비 비율**은 같은 trace와 요청 예산에서, 각 방법의 중요도–지연시간 비율을 Global DP의 값으로 나눈 것이다. 3.7절과 같이 $q(M)=I(M)/L(M)$이라 쓰고 Global DP의 mask를 $M_{\mathrm{DP}}$라 하면, 두 지표는 차례로

$$
100\cdot\frac{I(M)}{\sum_i v_i},
\qquad
100\cdot\frac{q(M)}{q(M_{\mathrm{DP}})}
$$

이며 단위는 %이다. 아래의 수치는 모두 trace 간 중앙값이며, DP 대비 비율은 trace마다 먼저 계산한 뒤 중앙값을 구하였다.

#### 4.2.3 중요도와 추정 읽기 시간

그림 4.4는 두 장치의 $896\times896$에서 요청 예산을 바꾸었을 때 보존 중요도(세로축)와 추정 읽기 시간(가로축)의 관계이다. 짧은 추정 시간으로 많은 중요도를 보존할수록 점과 곡선이 좌상단에 놓이며, 각 패널의 점선은 기준인 Global DP의 예산별 중앙값이다.

<figure class="report-figure report-figure--wide">
  <div style="display:flex; gap:12px; align-items:flex-start;">
    <div style="flex:1;">
      <img src="figures/02/01_importance_latency_896x896.png" alt="노트북 896 × 896에서 Global DP, Chunk Greedy, Tiles, Top-R의 보존 중요도와 추정 읽기 시간">
      <p align="center"><small>(a) 노트북 ($s=\ell_0\approx118.86$행)</small></p>
    </div>
    <div style="flex:1;">
      <img src="figures/02/01_importance_latency_896x896_jetson.png" alt="Jetson Orin Nano 896 × 896에서 Global DP, Chunk Greedy, Tiles, Top-R의 보존 중요도와 추정 읽기 시간">
      <p align="center"><small>(b) Jetson Orin Nano ($s=\ell_0\approx363.43$행)</small></p>
    </div>
  </div>
  <figcaption><em>그림 4.4: 두 장치에서 요청 행 비율에 따른 보존 중요도와 two-line 추정 읽기 시간 ($896\times896$). 색은 요청 비율을 나타내며, 그림의 s는 행 단위 전환점이고 Paper greedy는 본문의 Chunk Greedy이다. Baseline/coarse와 fine 패널은 서로 다른 가로축 범위를 사용하고, 가로축은 로그 척도이다.</em></figcaption>
</figure>

두 장치의 그림에서 두 가지가 확인된다. 첫째, Chunk Greedy와 타일 길이가 전환점 이상($B\ge s$)인 Tiles의 실선은 Global DP 점선과 거의 같은 위치에 놓인다. 둘째, 타일 길이 $B$를 전환점 아래로 절반씩 줄여 가면 곡선이 점선에서 떨어져 점차 위쪽과 오른쪽으로 이동하고, $B=1$에 이르면 Top-$R$에 수렴한다. 즉 3.6절에서 본 대로 $B$가 크면 추정 읽기 시간을 최소화하는 최적 곡선에 가까워지고, $B$가 작아지면 중요도만 최대화하는 Top-$R$로 연속적으로 이어진다.

기준 길이 $B=\lceil\ell_0\rceil$를 썼을 때 50% 예산($R=448$)의 수치는 표 4.3($896\times896$)과 표 4.4(네 가지 shape)에 정리하였다. 표 4.3에서 Chunk Greedy의 보존 중요도가 Global DP보다 조금 높은 것은 Global DP가 중요도 자체가 아니라 비율 $I(M)/L(M)$을 최대화하기 때문이다. Chunk Greedy는 남은 예산을 채우며 전환점보다 짧은 구간을 더 포함해 중요도를 조금 더 얻지만, 짧은 구간의 지연으로 추정 읽기 시간이 더 크게 늘어 비율은 낮아진다. 또한 Tiles의 추정 읽기 시간이 Global DP의 최솟값 $\alpha R$보다 조금 큰 것은 타일로 나누어떨어지지 않는 잔여 구간이 전환점보다 짧아 3.7절의 추가 지연이 더해지기 때문이다.

표 4.3: $896\times896$, 50% 예산에서의 보존 중요도와 추정 읽기 시간 (trace 간 중앙값)

| 장치 | 방법 | 보존 중요도 (%) | 추정 읽기 시간 (ms) | DP 대비 비율 (%) |
| --- | --- | ---: | ---: | ---: |
| 노트북 | Global DP | 58.44 | 0.1441 | 100.00 |
|  | Chunk Greedy | 58.97 | 0.1483 | 96.82 |
|  | Tiles ($B=119$) | 56.32 | 0.1470 | 95.87 |
|  | Top-$R$ | 72.48 | 2.6400 | 7.22 |
| Jetson | Global DP | 54.74 | 0.2544 | 100.00 |
|  | Chunk Greedy | 57.48 | 0.2760 | 94.84 |
|  | Tiles ($B=364$) | 55.66 | 0.2760 | 94.54 |
|  | Top-$R$ | 72.40 | 6.0661 | 5.85 |

표 4.4: 두 장치의 네 가지 shape에서 50% 예산일 때의 DP 대비 비율 (%, trace 간 중앙값)

| $N\times D$ | 노트북 Chunk Greedy | 노트북 Tiles | 노트북 Top-$R$ | Jetson Chunk Greedy | Jetson Tiles | Jetson Top-$R$ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| $896\times128$ | 99.72 | 100.00 | 1.30 | 99.71 | 100.00 | 1.28 |
| $896\times896$ | 96.82 | 95.87 | 7.22 | 94.84 | 94.54 | 5.85 |
| $896\times4864$ | 97.51 | 95.78 | 26.60 | 94.91 | 97.11 | 21.24 |
| $4864\times896$ | 98.68 | 96.46 | 6.10 | 97.08 | 97.98 | 4.84 |

<section class="report-measurement-setup">

### 제 3 절 실제 선택 시간과 SSD 읽기 시간 비교

이 절에서는 두 장치에서 Chunk Greedy, Tiles, Top-$R$을 실행하여 행을 선택하는 시간과 SSD에서 읽는 시간을 직접 측정한다. 이를 통해 4.2절에서 본 추정 읽기 시간의 관계가 실제 읽기 시간에서도 나타나는지와, 선택 시간을 포함했을 때 방법 간 차이가 어떻게 달라지는지를 확인한다. 계산 시간이 긴 Global DP는 이 비교에서 제외하였다.

#### 4.3.1 측정 설정

각 장치의 4.2절 중요도 자료에서 shape별로 저장 순서상 균등한 간격의 32개 trace를 골라, 장치마다 총 128개를 사용하였다. 요청 행 비율은 $f\in\{0.3,0.4,\ldots,1.0\}$으로 바꾸었으며, 행 예산은 4.2절과 같이

$$
R=\max\{1,\lfloor fN\rfloor\}
$$

이다.

읽는 대상은 임의 바이트로 채워 각 장치의 SSD에 저장한 파일이다. 각 행이 가중치 한 행과 같은 크기($2D$바이트)를 갖도록 두고, 선택한 행 위치의 데이터를 최대 6개 스레드와 O_DIRECT로 읽었다. 모델의 행렬 곱셈 연산은 이 측정에 포함하지 않는다.

각 trace와 예산에서 3회 warmup 뒤 30회 측정하였다. 매 반복에서 방법의 실행 순서를 무작위로 섞었고, 방법마다 mask를 다시 계산한 뒤 읽기를 수행하였다. Jetson Orin Nano에서는 4.1.1절과 같이 500 ms 이상 멈춘 읽기를 버리고 다시 읽었으며, 버린 읽기는 92회이다.

#### 4.3.2 측정한 세 가지 시간

한 번의 반복에서 표 4.5의 세 시간을 따로 기록하였다.

표 4.5: 한 번의 반복에서 기록한 세 가지 시간

| 시간 | 측정 범위 |
| --- | --- |
| **선택 시간** | 미리 준비된 중요도에서 읽을 행의 mask를 구성하는 시간 |
| **읽기 시간** | Reader가 그 mask의 행들을 읽는 시간 |
| **전체 시간** | 선택을 시작한 때부터 읽은 데이터를 반환할 때까지의 시간 |

전체 시간에는 읽기 요청과 버퍼를 준비하는 시간도 들어 있다. 따라서 전체 시간은 선택 시간과 읽기 시간의 합보다 조금 크다.

trace·예산·방법의 조합 하나를 조건이라 하자. 각 조건에서 30회 반복의 중앙값을 먼저 구하고, 같은 장치·shape·방법·예산에 속하는 32개 trace의 중앙값으로 결과를 요약하였다.

#### 4.3.3 선택 방법의 설정

4.2절에서는 모든 방법에 two-line 모델의 구간 읽기 시간을 주었다. 이번에는 근사 대신 4.1절에서 측정한 크기별 읽기 시간(7회 반복의 중앙값)을 그대로 주었다. 이에 맞추어 Tiles의 기준 크기도 측정한 크기 중 KiB당 읽기 시간이 가장 작은 $z_\ast$로 바꾸었으며, 노트북에서는 240 KiB, Jetson에서는 648 KiB이다.

한 행의 크기가 $w$ KiB일 때, $z_\ast$에 해당하는 행 수 $s$와 기준 타일 길이 $B$는

$$
s=\frac{z_\ast}{w},
\qquad
B=\lceil s\rceil
$$

이다. 예를 들어 $896\times896$($w=1.75$ KiB)에서는 노트북이 $s\approx137.14$, $B=138$이고, Jetson이 $s\approx370.29$, $B=371$이다. 4.2절과 같이 이보다 길거나 짧은 타일 길이도 함께 시험하였다.

비교한 방법과 선택 계산을 수행하는 장치는 다음과 같다.

- **Chunk Greedy (GPU 정렬)**: 후보 구간의 점수를 GPU에서 정렬한 뒤, 겹치지 않는 구간을 점수 순서대로 받아들인다. 선택 시간에는 점수와 정렬 결과를 GPU와 주고받는 시간이 포함된다.
- **Chunk Greedy (CPU 정렬)**: 같은 점수를 CPU에서 정렬한다. GPU 정렬과 같은 mask를 반환하며, 선택 시간만 다르다.
- **Tiles**, **Top-$R$**: CPU에서 실행하는 C++ 구현이다.

Chunk Greedy의 선택 시간은 후보를 얼마나 촘촘하게 만드는지에 따라 달라진다. 2.7절의 최소 후보 길이 $\ell_{\min}$과 이동 간격 상한 $J$가 작을수록 점수를 계산하고 정렬할 후보가 늘어나기 때문이다. 최대 후보 길이는 구간 읽기 시간을 측정한 상한인 768 KiB에 해당하는 행 수로, 길이 증가 간격은 $\Delta\ell=\ell_{\min}$으로 두고, $\ell_{\min}$과 $J$는 측정 전에 장치와 shape마다 다음 순서로 정하였다.

1. 두 값을 각각 4–64 KiB 범위에서 4 KiB 간격으로 바꾸어 가며, 난수 중요도에서 선택 시간(GPU 정렬)을 측정한다.
2. 선택 시간이 1.6 ms 이하인 설정 가운데 두 값의 합이 가장 작은 것을 고른다.

그 결과 $(\ell_{\min},J)$는 네 가지 shape($896\times128$, $896\times896$, $896\times4864$, $4864\times896$)에 대하여 노트북에서 차례로 $(4,4)$, $(4,4)$, $(4,4)$, $(8,8)$ KiB로, Jetson Orin Nano에서 차례로 $(4,4)$, $(8,8)$, $(4,20)$, $(12,20)$ KiB로 정해졌다.

4.2절과 같이 Chunk Greedy는 예산보다 적은 행을 선택할 수 있다. 비교는 동일한 trace와 요청 예산을 기준으로 수행하고, 중요도는 각 방법이 반환한 mask에서 계산하였다.

</section>

#### 4.3.4 보존 중요도와 종류별 실행 시간

그림 4.5–4.7은 두 장치의 $896\times896$에서 실제로 측정한 선택 시간, 읽기 시간, 전체 시간이다. 4.2.3절과 같이 좌상단에 가까울수록 짧은 시간에 많은 중요도를 보존하며, 각 패널의 점선은 비교 기준인 Chunk Greedy(GPU 정렬)의 중앙값이다.

**선택 시간**(그림 4.5)에서는 타일 크기 $B$와 관계없이 모든 Tiles 곡선이 Chunk Greedy 점선보다 크게 왼쪽에 놓인다(100% 예산에서만 모든 방법이 선택을 생략하므로 점선의 마지막 점이 왼쪽으로 꺾인다). 이 차이는 후보 수와 정렬 경로에서 나온다. Chunk Greedy는 수만 개의 중첩 후보(노트북 74,241개, Jetson 18,530개)에 점수를 매겨 GPU에서 정렬한 뒤 인덱스를 다시 CPU로 가져와 겹침을 순서대로 검사하는 반면, Tiles는 두 배치의 소수 비중첩 타일과 잔여 구간만 두고 CPU 안에서 부분 선택(`std::nth_element`)으로 상위 $K$개 타일만 고른다. Jetson에서 두 곡선의 간격이 노트북보다 좁은 것은 후보 수가 더 적고 CPU·GPU가 메모리를 공유하는 반면 단일 Arm 코어에서 Tiles의 실행 시간이 더 걸렸기 때문이다.

<figure class="report-figure report-figure--wide">
  <div style="display:flex; gap:12px; align-items:flex-start;">
    <div style="flex:1;">
      <img src="figures/03/01_selection_latency_896x896.png" alt="노트북 896 × 896에서 보존 중요도와 선택 시간">
      <p align="center"><small>(a) 노트북 ($s\approx137.14$행)</small></p>
    </div>
    <div style="flex:1;">
      <img src="figures/03/01_selection_latency_896x896_jetson.png" alt="Jetson Orin Nano 896 × 896에서 보존 중요도와 선택 시간">
      <p align="center"><small>(b) Jetson Orin Nano ($s\approx370.29$행)</small></p>
    </div>
  </div>
  <figcaption><em>그림 4.5: 두 장치에서의 보존 중요도와 선택 시간 ($896\times896$). 색은 요청 비율을 나타내며, 그림의 s는 각 장치의 $z_\ast$를 행 단위로 환산한 기준이고 Paper greedy와 Paper는 본문의 Chunk Greedy이다. Baseline/coarse와 fine 패널은 서로 다른 가로축 범위를 사용하고, 가로축은 로그 척도이다.</em></figcaption>
</figure>

**읽기 시간**(그림 4.6)에서는 지연 모델로 본 그림 4.4의 경향이 실제 SSD에서도 그대로 나타난다. $B\ge s$인 Tiles는 Chunk Greedy 점선과 비슷한 위치에 머물고, $B$를 기준 아래로 줄여 갈수록 곡선이 오른쪽으로 밀리며 $B=1$인 Top-$R$에 수렴한다.

<figure class="report-figure report-figure--wide">
  <div style="display:flex; gap:12px; align-items:flex-start;">
    <div style="flex:1;">
      <img src="figures/03/01_io_latency_896x896.png" alt="노트북 896 × 896에서 보존 중요도와 읽기 시간">
      <p align="center"><small>(a) 노트북 ($s\approx137.14$행)</small></p>
    </div>
    <div style="flex:1;">
      <img src="figures/03/01_io_latency_896x896_jetson.png" alt="Jetson Orin Nano 896 × 896에서 보존 중요도와 읽기 시간">
      <p align="center"><small>(b) Jetson Orin Nano ($s\approx370.29$행)</small></p>
    </div>
  </div>
  <figcaption><em>그림 4.6: 두 장치에서의 보존 중요도와 읽기 시간 ($896\times896$).</em></figcaption>
</figure>

<figure class="report-figure report-figure--wide">
  <div style="display:flex; gap:12px; align-items:flex-start;">
    <div style="flex:1;">
      <img src="figures/03/01_wall_latency_896x896.png" alt="노트북 896 × 896에서 보존 중요도와 전체 시간">
      <p align="center"><small>(a) 노트북 ($s\approx137.14$행)</small></p>
    </div>
    <div style="flex:1;">
      <img src="figures/03/01_wall_latency_896x896_jetson.png" alt="Jetson Orin Nano 896 × 896에서 보존 중요도와 전체 시간">
      <p align="center"><small>(b) Jetson Orin Nano ($s\approx370.29$행)</small></p>
    </div>
  </div>
  <figcaption><em>그림 4.7: 두 장치에서의 보존 중요도와 선택·읽기 전체 시간 ($896\times896$).</em></figcaption>
</figure>

**전체 시간**(그림 4.7)은 앞의 두 시간이 합쳐진 결과이다. $B\ge s$인 Tiles는 읽기 시간을 유지한 채 선택 시간만 줄여 Chunk Greedy 점선의 왼쪽에 놓이고, $B$를 지나치게 줄이면 읽기 시간이 급증하여 다시 점선의 오른쪽으로 넘어간다. 기준 길이 $B=\lceil s\rceil$에서의 50% 예산 수치(표 4.6)와 네 가지 shape 전체의 쌍별 차이(표 4.7)에서도, 두 장치와 모든 shape에 걸쳐 읽기 시간은 비슷하고 선택 시간이 줄어 Tiles의 전체 시간이 더 짧다.

표 4.6: $896\times896$, 50% 예산에서의 보존 중요도와 실행 시간 (32개 trace의 중앙값)

| 장치 | 방법 | 보존 중요도 (%) | 선택 시간 (ms) | 읽기 시간 (ms) | 전체 시간 (ms) |
| --- | --- | ---: | ---: | ---: | ---: |
| 노트북 | Chunk Greedy (GPU 정렬) | 61.36 | 1.04 | 0.38 | 1.49 |
|  | Chunk Greedy (CPU 정렬) | 61.36 | 4.25 | 0.39 | 4.71 |
|  | Tiles ($B=138$) | 57.74 | 0.01 | 0.41 | 0.45 |
|  | Top-$R$ | 74.02 | 0.03 | 1.99 | 2.05 |
| Jetson | Chunk Greedy (GPU 정렬) | 60.19 | 0.92 | 0.52 | 1.58 |
|  | Chunk Greedy (CPU 정렬) | 60.19 | 1.92 | 0.52 | 2.58 |
|  | Tiles ($B=371$) | 56.01 | 0.04 | 0.62 | 0.76 |
|  | Top-$R$ | 74.01 | 0.08 | 3.55 | 3.75 |

표 4.7: 두 장치의 shape별 Tiles에서 Chunk Greedy(GPU 정렬)를 뺀 차이 (256쌍의 중앙값, 음수는 Tiles가 더 짧음)

| 장치 | $N\times D$ | 보존 중요도 (%p) | 선택 시간 (ms) | 읽기 시간 (ms) | 전체 시간 (ms) |
| --- | --- | ---: | ---: | ---: | ---: |
| 노트북 | $896\times128$ | $+0.52$ | $-0.17$ | $+0.00$ | $-0.17$ |
|  | $896\times896$ | $-1.82$ | $-1.07$ | $+0.02$ | $-1.05$ |
|  | $896\times4864$ | $-1.11$ | $-1.11$ | $+0.06$ | $-1.03$ |
|  | $4864\times896$ | $-0.83$ | $-1.93$ | $+0.11$ | $-1.86$ |
| Jetson | $896\times128$ | $+0.00$ | $-0.65$ | $+0.00$ | $-0.67$ |
|  | $896\times896$ | $-1.91$ | $-0.91$ | $+0.05$ | $-0.90$ |
|  | $896\times4864$ | $-1.34$ | $-1.41$ | $-0.08$ | $-1.56$ |
|  | $4864\times896$ | $-0.66$ | $-1.33$ | $-0.03$ | $-1.38$ |

### 제 4 절 실제 VLM에서의 정확도와 프레임당 시간

앞선 세 실험은 언어 모델에서 수집한 단일 행렬의 중요도로 보존 중요도와 시간을 비교하였다. 영상을 프레임 단위로 처리하는 VLM에서는 프레임마다 모든 선형 projection에서 행 선택과 읽기가 반복되므로 선택 시간이 프레임당 대기 시간에 누적되며, 선택한 행만 사용했을 때 모델이 질문에 맞게 답하는지도 확인해야 한다. 이 절에서는 두 장치에서 VLM 전체에 선택 방법을 적용하여 영상 질문의 정확도와 프레임당 시간을 측정한다.

#### 4.4.1 실험 설정과 측정 방법

모델은 Neuron Chunking [3]이 평가한 [LLaVA-OneVision-Qwen2-0.5B](https://huggingface.co/llava-hf/llava-onevision-qwen2-0.5b-ov-hf)이다. 행을 선택하는 대상은 언어 모델의 24개 block에 있는 168개 선형 projection으로, block마다 attention의 `q_proj`, `k_proj`, `v_proj`, `o_proj`와 MLP의 `gate_proj`, `up_proj`, `down_proj`가 있으며 크기는 4.2.1절의 네 가지와 같다.

평가 자료는 [TempCompass](https://huggingface.co/datasets/lmms-lab/TempCompass)의 객관식 질문으로, 무작위로 고른 100개 영상의 391문항을 평가에 쓰고 별도의 25개 영상을 calibration에 사용하였다. 영상마다 균등한 간격으로 32개 프레임을 뽑았으며 프레임 하나는 196개 토큰이 된다.

선택 방법을 모델 전체에 적용하기 위해 원 논문 [3]과 같이 calibration 자료로 다음 두 가지를 미리 구하여 두 장치에 동일하게 사용하였다.

- **Hot–cold 재배열**: 25개 영상의 800개 프레임에서 각 행이 중요도 상위 절반에 든 횟수를 세어, 자주 활성화되는 행이 인접하도록 플래시의 저장 순서를 바꾸었다. Chunk Greedy와 Tiles는 이 순서로 저장한 파일에서 선택하고, Top-$R$은 원 논문과 같이 원래 순서로 저장한 파일에서 선택한다.
- **Projection별 행 예산**: 각 block의 projection 가중치 중 읽을 비율 $f\in\{0.3,0.5,0.7\}$이 주어졌을 때, block 출력의 $L_2$ 오차 증가가 가장 작은 projection부터 비율을 단계적으로 줄이는 TEAL [6]의 탐색으로 projection별 예산 $R_p$를 정하였다. 예를 들어 $f=0.5$에서 `q_proj`는 평균 26.8%, `v_proj`는 81.0%의 행을 읽으며, 세 조건에서 실제로 읽는 projection 가중치 비율은 29.7%, 49.9%, 69.8%이다.

모든 행을 읽는 기준 설정은 **Dense**($f=1.0$)라 부른다. Top-$R$은 CPU에서 PyTorch 정렬로 실행하고, Chunk Greedy(GPU 정렬)와 Tiles에는 4.3.3절에서 정한 장치별 구간 읽기 시간과 타일 길이 $B=\lceil z_\ast/w\rceil$, 후보 간격 $(\ell_{\min},J)$를 그대로 적용하였다. $896\times128$인 `k_proj`와 `v_proj`에서는 두 장치 모두 $B>N$이므로 Tiles는 길이 $R_p$의 단일 연속 구간을 선택한다.

언어 모델은 프레임을 한 번에 하나씩 읽으며, 원 논문의 공개 구현과 같이 프레임을 읽을 때에만 행을 선택하고 텍스트를 읽을 때에는 모든 행을 사용한다. 정확도는 모든 가중치를 메모리에 둔 채 선택되지 않은 입력 채널을 0으로 두어 391문항에서 측정하였고, 10,000회 재표집한 BCa bootstrap으로 95% 신뢰구간과 문항별 짝지은 차이를 구하였다.

프레임당 시간은 평가 영상 하나에서 따로 측정하였다. 처음 2개 프레임은 warmup으로 두고 나머지 30개 프레임에서 168개 projection의 **선택 시간** 합, 6개 스레드와 O_DIRECT로 가중치 파일을 CPU 메모리로 읽는 **읽기 시간** 합, 그리고 프레임마다 두 시간을 더한 **로딩 시간**을 기록하여 중앙값을 구하였다. 중요도를 계산하는 시간과 모델의 연산 시간은 포함하지 않으며, Jetson에서 500 ms 이상 멈춘 읽기 20회는 버리고 다시 읽었다.

#### 4.4.2 정확도와 프레임당 시간

그림 4.8은 두 장치에서 측정한 조건별 영상 질문 정확도(세로축)와 프레임당 시간(가로축)이며, 표 4.8은 그 수치이다. 점선이 교차하는 검은 마름모는 모든 행을 읽는 Dense이고, 회색 막대는 각 점의 95% 신뢰구간 폭이다.

<figure class="report-figure report-figure--wide">
  <img src="figures/05/01_accuracy_latency.png" alt="노트북에서 측정한 LLaVA-OneVision-Qwen2-0.5B의 정확도와 프레임당 시간">
  <p align="center"><small>(a) 노트북</small></p>
  <img src="figures/05/01_accuracy_latency_jetson.png" alt="Jetson Orin Nano에서 측정한 LLaVA-OneVision-Qwen2-0.5B의 정확도와 프레임당 시간">
  <p align="center"><small>(b) Jetson Orin Nano</small></p>
  <figcaption><em>그림 4.8: 두 장치에서 측정한 VLM의 정확도와 프레임당 시간. 왼쪽 패널은 읽기 시간, 오른쪽 패널은 선택과 읽기를 합한 로딩 시간이며 가로축은 로그 척도이다. 점선은 Dense(<i>f</i> = 1.0)의 위치이고, 그림의 Paper greedy는 본문의 Chunk Greedy이다.</em></figcaption>
</figure>

읽기 시간만 나타낸 왼쪽 패널에서 Top-$R$은 산발적 접근 때문에 Dense보다 훨씬 오른쪽에 놓이는 반면, Chunk Greedy와 Tiles는 세 예산 모두에서 Dense의 왼쪽에 거의 겹쳐 놓인다. 같은 예산에서 세 선택 방법의 정확도는 모두 신뢰구간 폭 안에 모여 서로 구별되지 않으며(문항별로 짝지은 아홉 개 쌍별 비교 모두 95% 신뢰구간이 0을 포함), 원 논문 [3]의 보고값과도 일치한다.

선택 시간과 읽기 시간을 합한 오른쪽 패널에서는 두 방법이 갈린다. 168개 projection의 선택 시간이 프레임마다 누적되면서 Chunk Greedy 곡선만 오른쪽으로 이동하여, Jetson의 70%와 읽기 시간이 더 짧은 노트북의 50%, 70% 조건에서 Dense의 세로 점선을 넘어간다. 반면 선택 시간이 짧은 Tiles는 왼쪽 패널과 거의 같은 위치에 머물러, 두 장치의 모든 예산에서 Chunk Greedy와 Dense의 왼쪽에 놓인다.

표 4.8: 두 장치에서의 조건별 VLM 정확도와 프레임당 시간 (30개 프레임의 중앙값). Dense의 선택 시간은 모든 행을 선택하는 mask를 만드는 시간이다.

| 장치 | 방법 | $f$ | 정확도 (%) [95% 구간] | 선택 시간 (ms) | 읽기 시간 (ms) | 로딩 시간 (ms) |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| 노트북 | Dense | 1.0 | 52.2 [47.3, 57.0] | 0.9 | 153.0 | 154.0 |
|  | Top-$R$ | 0.3 | 47.6 [42.7, 52.6] | 13.5 | 508.3 | 522.0 |
|  |  | 0.5 | 49.1 [44.2, 54.0] | 13.6 | 623.3 | 636.9 |
|  |  | 0.7 | 51.4 [46.5, 56.3] | 13.6 | 591.0 | 604.6 |
|  | Chunk Greedy | 0.3 | 46.3 [41.4, 51.2] | 70.8 | 74.5 | 145.4 |
|  |  | 0.5 | 48.1 [43.2, 53.2] | 77.5 | 103.4 | 180.7 |
|  |  | 0.7 | 50.6 [45.8, 55.5] | 86.6 | 144.4 | 230.2 |
|  | Tiles | 0.3 | 44.8 [39.9, 49.6] | 1.8 | 80.2 | 82.1 |
|  |  | 0.5 | 48.6 [43.7, 53.5] | 1.8 | 107.9 | 109.8 |
|  |  | 0.7 | 51.7 [46.8, 56.5] | 1.8 | 126.5 | 128.3 |
| Jetson | Dense | 1.0 | 51.9 [47.1, 56.8] | 4.3 | 262.0 | 266.3 |
|  | Top-$R$ | 0.3 | 47.1 [42.2, 51.9] | 40.4 | 861.5 | 902.0 |
|  |  | 0.5 | 49.4 [44.5, 54.2] | 40.6 | 1041.1 | 1081.6 |
|  |  | 0.7 | 51.4 [46.5, 56.3] | 40.8 | 1004.6 | 1045.5 |
|  | Chunk Greedy | 0.3 | 46.0 [41.2, 50.9] | 98.6 | 109.7 | 208.5 |
|  |  | 0.5 | 49.4 [44.5, 54.2] | 102.2 | 156.2 | 258.7 |
|  |  | 0.7 | 50.6 [45.8, 55.5] | 106.5 | 200.1 | 307.8 |
|  | Tiles | 0.3 | 46.0 [41.2, 50.9] | 6.9 | 109.9 | 116.8 |
|  |  | 0.5 | 49.1 [44.2, 54.0] | 6.9 | 156.4 | 163.2 |
|  |  | 0.7 | 51.2 [46.3, 56.0] | 6.8 | 196.6 | 203.4 |

## 제 5 장 결론

본 논문은 SSD의 처리량 포화를 고려하여 읽을 행을 선택하는 문제를 정확히 $R$개 행을 고르는 문제로 다시 정의하고, two-line 지연 모델 아래에서 최적해를 구하는 Global DP와 타일 기반 선택 방법인 Tiles를 제시하였다.

포화 전환점이 다른 노트북과 Jetson Orin Nano의 두 SSD에서 two-line 모델은 구간 읽기 시간의 포화 형태를 작은 오차로 근사하였다. 이 지연 모델 아래에서 타일 길이를 전환점 이상으로 둔 Tiles는 Neuron Chunking의 Chunk Greedy와 함께 Global DP 최적 곡선 근처에 놓였고, 타일 길이를 전환점 아래로 줄이면 중요도는 늘고 추정 읽기 시간이 급증하며 Top-$R$로 수렴하였다.

실제 SSD 측정에서도 전환점 이상의 타일을 쓴 Tiles는 Chunk Greedy와 비슷한 읽기 시간을 유지하면서 선택 시간을 크게 줄여 전체 시간을 단축하였다. 같은 관계는 두 장치에서 LLaVA-OneVision-Qwen2-0.5B의 모든 선형 projection에 적용하였을 때에도 나타났다. 두 방법의 영상 질문 정확도와 프레임당 읽기 시간은 구별되지 않았으나, 프레임마다 누적되는 선택 시간 때문에 Chunk Greedy는 예산이 커질 때 전체 행을 읽는 것보다 느려진 반면 Tiles는 모든 조건에서 더 짧은 로딩 시간을 유지하였다.

본 논문의 한계와 향후 과제는 다음과 같다.

- **추론과 읽기의 통합 및 대규모 모델**: 4.4절에서는 정확도와 프레임당 로딩 시간을 따로 측정하였고, 0.5B 모델 하나와 평가 자료 하나로 시험하였다. 읽기와 연산을 결합한 추론 시간 측정과 더 큰 모델에서의 확인이 필요하다.
- **잔여 구간**: Tiles는 타일 길이로 나누어떨어지지 않는 잔여 예산을 연속 구간 하나로 채운다. 이 구간이 완전 타일과 떨어져 있고 전환점보다 짧으면 3.7절의 최소 길이 조건을 벗어나 추정 읽기 시간이 늘어난다.
- **지연 모델**: Two-line 모델은 포화 이후의 처리량을 일정하다고 둔다. 두 장치의 실측 처리량에는 모두 요청 크기에 따른 국소적인 변동이 남아 있었고, 이 제약을 두지 않은 hinge 모델의 test 오차가 더 작았다.

## 참고문헌

[1] K. Alizadeh, S. I. Mirzadeh, D. Belenko, S. Khatamifard, M. Cho, C. C. Del Mundo, M. Rastegari, and M. Farajtabar, “LLM in a flash: Efficient large language model inference with limited memory,” in *Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)*, 2024, pp. 12562–12584.

[2] Y.-W. Jeong, Y. Park, K.-d. Seo, J. J. Yoo, and K. H. Park, “An SSD-based storage system for an interactive media server using video frame grouping,” *ETRI Journal*, vol. 35, no. 1, pp. 69–79, 2013.

[3] K. Yang, S. Kim, M. Kim, N. Zhang, C. Zhang, and Y. Lee, “VLM in a flash: I/O-efficient sparsification of vision-language model via neuron chunking,” in *39th Conference on Neural Information Processing Systems (NeurIPS 2025)*, 2025, arXiv:2511.18692.

[4] W. Dinkelbach, “On nonlinear fractional programming,” *Management Science*, vol. 13, no. 7, pp. 492–498, 1967.

[5] R. Bellman, *Dynamic Programming*. Princeton University Press, 1957.

[6] J. Liu, P. Ponnusamy, T. Cai, H. Guo, Y. Kim, and B. Athiwaratkun, “Training-free activation sparsity in large language models,” in *The Thirteenth International Conference on Learning Representations (ICLR 2025)*, 2025, arXiv:2408.14690.

## 부록: 재현 자료

4장의 두 하드웨어 결과를 생성한 Jupyter 노트북과 실행 코드, 측정 데이터, 분석 결과는 다음 저장소에 있다.

<https://github.com/yabsed/vlm-in-flash-jupyter>

Neuron Chunking의 Chunk Greedy, hot–cold 순서 계산, SSD reader에는 원 논문의 [공개 구현](https://github.com/snuhcs/vlm-flash)을 사용하였다.

각 절의 결과를 생성한 노트북은 표 A.1과 같다. 노트북과 Jetson Orin Nano의 자료는 저장소의 `results/`와 `jetson/` 폴더에 같은 하위 경로로 들어 있다. 수치 요약 노트북인 `02_06`과 `03_05`는 `results/`에, `05_04`는 `jetson/`에 있으며 반대쪽 장치의 표 수치도 저장된 CSV에서 같은 식으로 계산하였다.

표 A.1: 절별 노트북 (`results/` 및 `jetson/` 공통)

| 절 | 노트북 | 내용 |
| --- | --- | --- |
| 4.1 | `01/01_01_measure_chunk_latency` | 구간 읽기 시간 측정 |
|  | `01/01_02_chunk_latency` | 모델 적합·평가, 그림 4.1–4.3, 표 4.2 |
| 4.2 | `02/02_01_capture_traces` | 중요도 수집 |
|  | `02/02_02_global_oracle` | Global DP |
|  | `02/02_03_selector_sweep` | Chunk Greedy, Tiles, Top-$R$ |
|  | `02/02_04_analyze_oracle` | 그림 4.4 |
|  | `02/02_06_report_numbers` | 표 4.3–4.4 |
| 4.3 | `03/03_01_tune_paper` | Chunk Greedy의 후보 설정 |
|  | `03/03_02_measure_latency` | 선택·읽기 시간 측정 |
|  | `03/03_03_compare_methods` | 그림 4.5–4.7, 표 4.7 |
|  | `03/03_05_report_numbers` | 표 4.6 |
| 4.4 | `05/05_01_calibrate` | Hot–cold 순서와 projection별 행 예산 |
|  | `05/05_02_run_vlm` | VLM 실행, 정확도와 프레임당 시간 측정 |
|  | `05/05_03_accuracy_latency` | 그림 4.8, 표 4.8 |
|  | `05/05_04_report_numbers` | 쌍별 정확도 차이와 시간 비율 |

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
