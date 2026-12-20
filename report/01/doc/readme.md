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

휴대용 기기에서 대형 언어 모델이나 시각-언어 모델(VLM)을 실행할 때에는 DRAM에 올리지 못한 가중치를 플래시에 두고, 입력마다 중요한 행만 선택하여 읽는 방법이 쓰인다. SSD의 처리량은 요청 크기가 커질수록 증가하다가 포화되므로, 같은 수의 행을 읽더라도 선택한 행이 얼마나 연속되어 있는지에 따라 읽기 시간이 달라진다. Yang 등의 Neuron Chunking은 이 점을 반영하여 추정 읽기 시간당 보존 중요도를 최대화하는 행 선택 문제와 greedy 선택 방법(본 논문의 Chunk Greedy)을 제안하였다.

본 논문은 이 문제가 행 수의 상한만 제약하기 때문에 단일 연속 구간이 항상 최적해가 됨을 보이고, 정확히 $R$개의 행을 선택하는 문제로 바꾼다. 이어서 처리량 포화를 두 직선으로 근사한 two-line 지연 모델을 도입한다. 이 모델에서 읽기 비용은 행 수에 비례하는 비용과 짧은 구간의 추가 비용으로 분해된다. 이를 이용하여 동적계획법과 Dinkelbach 방법으로 최적 mask를 구하는 Global DP와, 일정 길이의 타일을 단위로 행을 선택하는 Tiles를 제시한다. 또한 모든 구간의 길이가 전환점 이상이면 Top-$R$ 대비 중요도 보존율이 최적 비율 대비 달성률의 하한이 됨을 보이고, 잔여 구간에서의 적용 조건을 정리한다.

SSD 포화 특성과 메모리 구조가 다른 노트북(PCIe 4.0 SSD, 전환점 208 KiB)과 Jetson Orin Nano(PCIe 3.0 SSD, 전환점 636 KiB)에서 측정한 읽기 비용에 대하여 two-line 모델의 test MAPE는 각각 3.4%, 5.3%였다. 언어 모델에서 수집한 중요도로 비교한 결과, $896\times896$ 가중치 행렬의 50% 예산에서 Tiles는 최적 비율의 95.9%(노트북)와 94.5%(Jetson)에, Chunk Greedy는 96.8%와 94.8%에 도달하였다. 실측에서 두 방법의 SSD 읽기 시간은 비슷하였으나 선택 시간은 Tiles가 노트북에서 약 100분의 1(0.01 vs 1.04 ms), Jetson에서 약 23분의 1(0.04 vs 0.92 ms)로 줄어 선택과 읽기를 합한 전체 시간이 각각 약 3분의 1과 절반으로 단축되었으며, 두 장치의 네 가지 행렬 크기 모두에서 Tiles가 더 빨랐다.

**주요어: 선택적 가중치 로딩, SSD 처리량 포화, activation sparsification, 동적계획법, 분수 계획법, on-device 추론**

## 제 1 장 서론

### 제 1 절 연구 배경

휴대용 기기에서 대형 언어 모델(LLM)이나 시각-언어 모델(VLM)을 실행할 때에는 DRAM 용량이 모델 전체를 담기에 부족한 경우가 많다. 이에 가중치를 플래시에 저장해 두고, 입력마다 중요할 것으로 예상되는 행만 선택하여 DRAM으로 읽어 오는 방법이 연구되어 왔다 [1]. 특히 영상을 프레임 단위로 처리하는 VLM에서는 행을 선택하고 플래시에서 읽는 과정이 프레임마다 모든 가중치 행렬에서 반복된다.

SSD의 처리량은 요청 크기가 커질수록 증가하다가 일정 크기에서 포화된다 [2]. 따라서 같은 수의 행을 읽더라도 선택한 행이 연속되어 있을수록 읽기 시간이 짧다. Yang 등 [3]의 Neuron Chunking은 이 점을 반영하여 연속 구간의 길이별 읽기 비용을 측정하고, 추정 읽기 시간당 보존 중요도가 높은 후보 구간부터 선택하는 greedy 방법(이하 **Chunk Greedy**)을 제안하였다.

본 논문은 Neuron Chunking의 다음 두 가지 점에서 출발한다.

- **문제의 최적해**: Neuron Chunking이 제안한 최적화 문제는 행 수의 상한만 제약한다. 이 경우 단일 연속 구간이 항상 최적해가 되어, 행 예산을 채우는 여러 구간의 선택을 평가하는 기준이 되지 못한다.
- **선택 시간**: Chunk Greedy는 여러 길이와 위치의 후보 구간에 점수를 매기고 정렬한다. 본 논문의 측정에서 $896\times896$ 가중치 행렬의 행 절반을 선택하는 데 노트북에서 1.04 ms(Jetson Orin Nano에서 0.92 ms)가 걸렸고, 그 행들을 SSD에서 읽는 데에는 각각 0.38 ms(0.52 ms)가 걸렸다(4.3절).

### 제 2 절 연구 내용

본 논문의 내용은 다음과 같다.

1. Neuron Chunking 문제의 최적해가 단일 연속 구간임을 보이고, 정확히 $R$개의 행을 선택하는 문제로 다시 정의한다(3.1절).
2. 처리량 포화를 두 직선으로 근사한 two-line 지연 모델을 도입한다. 이 모델에서 읽기 비용은 행 수에 비례하는 비용과 짧은 구간의 추가 비용으로 분해된다(3.2절).
3. Two-line 구조를 활용하여 동적계획법과 Dinkelbach 방법으로 최적 mask를 구하는 Global DP를 제시한다(3.3절).
4. 일정 길이의 타일을 단위로 행을 선택하는 Tiles를 제안한다. 계산 시간은 평균 $O(N)$이다(3.4절).
5. 모든 구간의 길이가 전환점 이상이면, Top-$R$ 대비 중요도 보존율이 최적 비율 대비 달성률의 하한이 됨을 보이고, Tiles의 잔여 구간에서의 적용 한계를 함께 정리한다(3.5절).

노트북(PCIe 4.0 SSD, 외장 GPU)과 Jetson Orin Nano(PCIe 3.0 SSD, 공유 메모리)의 두 하드웨어에서 수행한 실험의 결과는 다음과 같다.

- **비용 모델**: 전환점이 크게 다른 노트북($z_0=208$ KiB)과 Jetson Orin Nano($z_0=636$ KiB)의 NVMe SSD 읽기 비용에 대하여 two-line 모델의 test MAPE는 각각 3.4%, 5.3%였다.
- **최적해와의 비교**: $896\times896$ 가중치 행렬의 50% 예산에서 Tiles는 최적 비율의 95.9%(노트북)와 94.5%(Jetson)에, Chunk Greedy는 96.8%와 94.8%에 도달하였다. 네 가지 크기 전체의 50% 예산에서도 두 장치 모두 두 방법이 최적 비율의 94.5% 이상을 달성하였다.
- **실제 선택·읽기 시간**: $896\times896$ 행렬의 50% 예산에서 두 방법의 SSD 읽기 시간은 비슷하였고, Tiles의 선택 시간은 노트북에서 약 100분의 1(0.01 vs 1.04 ms), Jetson에서 약 23분의 1(0.04 vs 0.92 ms)로 줄어들어 선택과 읽기를 합한 전체 시간이 각각 약 3분의 1(0.45 vs 1.49 ms)과 절반(0.76 vs 1.58 ms)이었다. 두 장치의 네 가지 행렬 크기 모두에서 Tiles의 전체 시간이 더 짧았다.

### 제 3 절 논문의 구성

2장에서는 SSD의 처리량 포화와 Neuron Chunking을 정리한다. 3장에서는 문제를 다시 정의하고 two-line 모델, Global DP, Tiles와 최적값에 대한 보장을 제시한다. 4장에서는 노트북과 Jetson Orin Nano 두 장치에서 수행한 비용 모델의 적합, 비용 모델에서의 선택 방법 비교, 실제 선택·읽기 시간 측정의 세 실험을 다룬다. 5장에서 결론을 맺는다. 실험을 재현하는 자료는 부록에 정리하였다.

## 제 2 장 배경

이 장에서는 본 논문의 바탕이 되는 두 선행 연구를 정리한다. 2.1절은 SSD의 처리량이 요청 크기에 따라 포화되는 현상을, 2.2절은 이 현상을 가중치 선택에 반영한 Neuron Chunking을 다룬다.

### 제 1 절 SSD의 처리량 포화

Jeong 등 [2]의 연구 결과에 따르면, 플래시 메모리는 HDD와 달리 물리적 위치와 무관하게 데이터를 빠르게 접근할 수 있기 때문에, 랜덤 접근에서 균일하고 빠른 속도를 제공하는 장점이 있다. 그러나 단일 플래시 메모리의 지속 읽기/쓰기 속도는 HDD에 비해 느린데, 이것을 보완하기 위해 대부분의 SSD는 다중 채널(multichannel) 및 다중 웨이(multiway) 구조를 채택한다(그림 2.1).

<figure class="report-figure">
  <img src="figures/background/ssd_architecture.png" alt="SSD의 m-channel, n-way 구조">
  <figcaption><em>그림 2.1: SSD의 <i>m</i>-channel, <i>n</i>-way 구조. 출처: Jeong 등 [2]의 Fig. 4.</em></figcaption>
</figure>

해당 연구진은 IOMeter를 이용해 HDD와 SSD가 처리하는 요청 크기(request size)에 따라 처리량(throughput, 단위 시간당 처리 용량)이 어떻게 변화하는지를 측정하였다. SSD의 읽기와 순차 쓰기 작업 모두에서, 요청 크기가 증가할수록 처리량이 증가하다가 특정 크기를 넘어가면 증가를 멈추는 현상이 발견되었다. 이는 요청 크기가 커짐에 따라 SSD가 다중 채널을 병렬적으로 사용하여 채널 활용도를 최대화한 상태에 도달하기 때문이다.

또한 연구진은 SSD의 쓰기와 읽기 작업에서 이러한 처리량 포화(throughput saturation) 현상이 어떻게 달라지는지를 분석하였다. 쓰기 작업에서는 순차 접근이 랜덤 접근보다 높은 처리량을 보였다. 반면 읽기 작업에서는 순차 접근과 랜덤 접근이 비슷한 요청 크기에서 포화되었고, 포화 상태의 처리량 수준도 유사하였다.

### 제 2 절 Neuron Chunking

LLM이나 VLM과 같은 모델을 휴대용 기기에서 실행할 때의 난점은 DRAM 용량이 모델 전체를 담기에 충분하지 않은 경우가 많다는 것이다. 이에 가중치를 플래시에 저장해 두고, 입력마다 중요할 것으로 예상되는 행만 선별해 DRAM으로 가져오는 activation sparsification 방법이 연구되어 왔다 [1].

선형 projection 하나는 입력 채널 $N$개와 출력 채널 $D$개를 잇는 행렬–벡터 곱셈을 수행한다. 입력 채널 $i$에 대응하는 가중치 벡터 $w_i\in\mathbb R^D$를 플래시의 $i$번째 행에 저장하면, 선택 mask $M\in\{0,1\}^N$에서 $M_i=1$인 행만 읽어 부분합 $\sum_{i=0}^{N-1}M_ix_iw_i$를 계산할 수 있다. 각 행 벡터의 크기가 비슷하다면 행의 기여도는 입력 토큰들의 activation 절댓값에 비례하여 커진다. 토큰 수가 $H$인 입력에서 토큰 $t$의 채널 $i$번째 activation을 $a_{t,i}$라 할 때, 채널 $i$의 중요도 $v_i$와 mask $M$이 보존하는 중요도 $I(M)$은 다음과 같이 정의한다 [3].

$$
v_i=\frac1H\sum_{t=1}^{H}|a_{t,i}|,
\qquad
I(M)=\sum_{i=0}^{N-1}v_iM_i.
$$

읽을 행 예산이 $R$일 때 중요도가 가장 큰 $R$개 행을 고르는 **Top-$R$**은 $\|M\|_1=R$인 mask 가운데 $I(M)$을 최대화하지만, 선택한 행들의 저장 위치는 고려하지 않는다.

Yang 등 [3]은 I/O 지연시간이 읽는 데이터의 양에만 비례한다는 기존 방법론의 전제에 의문을 제기하였다. 같은 수의 행을 읽더라도 선택한 행들이 넓은 범위에 듬성하게 흩어져 있으면 요청 크기가 작아져 처리량이 낮아진다. 특히 VLM과 같이 채널 중요도가 비교적 고르게 분포하는 모델에서는 산발적 읽기에 따른 지연이 더 두드러진다. 이에 저자들은 선택된 행들의 물리적 연속성을 반영하는 chunk-based latency model과, 중요도와 읽기 지연시간을 함께 고려하는 Neuron Chunking을 제안하였다.

mask $M$에서 선택된 행들을 최대 연속 구간(chunk)으로 분해하고 그 집합을 $\mathcal C(M)$이라 하자. 길이가 $\ell$인 행 구간 하나를 읽는 데 걸리는 비용을 $T[\ell]$로 정의하면, 원 논문의 chunk-based latency model은 전체 읽기 비용을 구간별 비용의 합으로 근사한다.

$$
\widehat L_{\mathrm{table}}(M)
=\sum_{C\in\mathcal C(M)}T[|C|].
$$

연구팀은 각 구간 길이 $\ell$에 대해 충분한 수의 같은 크기 chunk를 읽어 처리량이 안정된 조건에서 $T[\ell]$을 측정하였다.

연구팀은 행 예산 $R$ 아래에서 단위 추정 지연시간당 보존 중요도를 최대화하는 다음 문제를 제안하였다.

$$
\max_{\substack{M\in\{0,1\}^N\\1\le\|M\|_1\le R}}
\frac{I(M)}{\widehat L_{\mathrm{table}}(M)}.
$$

이 목적함수의 값이 큰 mask를 구하기 위해, 원 논문은 연속 후보 구간들의 집합 $\mathcal G$를 생성하여 점수가 높은 구간부터 고르는 greedy 알고리즘을 사용한다. 원 논문은 이를 utility-guided chunk selection이라 부르며, 본 논문에서는 이하 **Chunk Greedy**라 부른다. 각 후보 $C\in\mathcal G$에 대해

$$
U(C)=\frac{\sum_{i\in C}v_i}{T[|C|]}
$$

를 계산하고, 점수가 높은 순서대로 검토하며 이미 선택한 행과 겹치지 않고 잔여 예산을 넘지 않는 구간을 선택해 mask를 갱신한다.

시작 행이 $j$이고 길이가 $\ell$인 구간 후보를

$$
C_{j,\ell}=\{j,j+1,\ldots,j+\ell-1\},
\qquad 0\le j\le N-\ell
$$

로 정의하자.

행 단위로 환산한 최소·최대 후보 길이를 $\ell_{\min},\ell_{\max}$, 길이 증가 간격을 $\Delta\ell$, 시작 위치의 이동 간격 상한을 $J$라 하자. 원 논문이 후보 집합 $\mathcal G$를 구성하기 위해 고려하는 $(j,\ell)$ 쌍은 다음과 같다.

$$
\begin{aligned}
\ell&=\ell_{\min}+k\Delta\ell\le\min(\ell_{\max},N),\\
j&=m\min(\ell,J)\le N-\ell,
\end{aligned}
\qquad k,m=0,1,2,\ldots
$$

이 규칙은 $\ell>J$일 때 같은 길이의 후보 간 중첩을 허용한다. $\ell_{\max}$는 장치의 처리량 포화 지점을 기준으로 정하고, $\ell_{\min}$, $\Delta\ell$, $J$는 탐색의 세밀함과 계산량을 조절하는 매개변수로 사용한다.

## 제 3 장 문제 정의와 제안 방법

이 장에서는 먼저 Neuron Chunking 문제의 최적해가 단일 연속 구간이 됨을 보이고, 문제를 정확히 $R$개 행을 선택하는 형태로 바꾼다. 이어서 SSD의 처리량 포화를 반영한 two-line 지연 모델을 도입하고, 이 모델 아래에서 최적 mask를 구하는 동적계획법과 계산이 가벼운 선택 방법인 Tiles, 그리고 선택한 mask가 최적값에 얼마나 가까운지에 대한 보장을 차례로 제시한다.

### 제 1 절 Neuron Chunking 문제의 최적해

2.2절의 Neuron Chunking 문제를 다시 생각해 보자.

$$
\max_{\substack{M\in\{0,1\}^N\\1\le\|M\|_1\le R}}
\frac{I(M)}{\widehat L_{\mathrm{table}}(M)}.
$$

$1\le R\le N$이고, 모든 길이 $1\le\ell\le R$에 대해 $T[\ell]>0$이라 하자.

행 예산 $1\le\|M\|_1\le R$ 아래에서 임의의 최적 mask $M^\star$를 생각하자. $\mathcal C(M^\star)$의 구간들은 선택된 행들을 분할하므로

$$
\begin{aligned}
\frac{I(M^\star)}{\widehat L_{\mathrm{table}}(M^\star)}
&=
\sum_{C\in\mathcal C(M^\star)}
\underbrace{
\frac{T[|C|]}{\widehat L_{\mathrm{table}}(M^\star)}
}_{w_C}
\underbrace{
\frac{\sum_{i\in C}v_i}{T[|C|]}
}_{U(C)}\\
&=
\sum_{C\in\mathcal C(M^\star)}w_CU(C)
\le
\max_{C\in\mathcal C(M^\star)}U(C).
\end{aligned}
$$

$w_C>0$이고 $\sum_Cw_C=1$이므로, 전체 비율은 각 구간의 비율을 latency로 가중한 평균이다. 따라서 가장 큰 구간 비율을 넘을 수 없다.

$U(C)$가 가장 큰 구간 $C^\star\in\mathcal C(M^\star)$만 남긴 mask를 $\widetilde M$이라 하자.

$$
1\le\|\widetilde M\|_1=|C^\star|\le\|M^\star\|_1\le R
$$

이므로 $\widetilde M$도 행 예산을 만족한다. 앞선 부등식에 의해 $\widetilde M$의 비율은 $M^\star$보다 작지 않고, $M^\star$의 최적성에 의해 더 클 수도 없다. 따라서 $\widetilde M$도 최적해다.

따라서 단일 연속 구간으로 이루어진 최적해가 존재하며, 원래 문제는 길이가 $R$ 이하인 모든 연속 구간 중 $U(C)$를 최대화하는 구간을 찾는 문제가 된다.

$$
\max_{\substack{M\in\{0,1\}^N\\1\le\|M\|_1\le R}}
\frac{I(M)}{\widehat L_{\mathrm{table}}(M)}
=
\max_{\substack{1\le\ell\le R\\0\le j\le N-\ell}}
U(C_{j,\ell}).
$$

오른쪽의 비교 대상은 후보 집합 $\mathcal G$에 한정되지 않는 모든 연속 구간이다.

이 현상은 목적함수가 중요도와 지연시간의 비율인데 제약 조건이 행 수의 상한만 두어, 예산보다 적은 행을 읽어도 불이익이 없기 때문에 발생한다. 주어진 예산을 채워 중요도를 확보하면서도 읽기 시간을 줄이는 선택 전략을 평가하려면 읽을 행 수를 고정해야 한다. 따라서 본 논문에서는 정확히 $R$개의 행을 선택하는 다음 문제를 다룬다.

$$
\boxed{
\max_{\substack{M\in\{0,1\}^N\\\|M\|_1=R}}
\frac{I(M)}{\widehat L(M)}.
}
$$

### 제 2 절 Two-line 지연 모델

#### 3.2.1 연속 구간의 읽기 비용

SSD의 처리량은 요청 크기가 증가함에 따라 증가하다가 일정 수준에서 포화되는 경향을 보인다. 포화 구간의 행당 읽기 비용을 $\alpha>0$라 두면, 길이가 $\ell$행인 I/O 요청의 지연시간을 다음과 같이 근사할 수 있다.

$$
T[\ell]=\alpha\ell,
\qquad \ell\gg1.
$$

작은 요청에서의 처리량 감소를 함께 반영하기 위해, 본 연구에서는 측정표 $T[\ell]$를 다음의 two-line 모델로 근사한다.

길이가 $\ell$행인 구간의 비용을 $T_{\mathrm{2L}}(\ell)$이라 하자. 행 단위로 환산한 전환점을 $\ell_0>0$, 추가 비용의 계수를 $0\le\lambda\le\alpha$라 두면

$$
\boxed{
\begin{aligned}
T_{\mathrm{2L}}(\ell)
&=\alpha\ell+\lambda(\ell_0-\ell)_+\\
&=
\begin{cases}
(\alpha-\lambda)\ell+\lambda\ell_0,
&0<\ell<\ell_0,\\
\alpha\ell,
&\ell\ge\ell_0.
\end{cases}
\end{aligned}
}
$$

여기서 $(x)_+=\max(x,0)$이며, 읽을 행이 없는 경우는 별도로 $T_{\mathrm{2L}}(0)=0$이라 둔다.

이때 두 직선은 $\ell=\ell_0$에서 연속이며, 행 단위 처리량은

$$
\frac{\ell}{T_{\mathrm{2L}}(\ell)}
=
\frac{1}{\alpha+\lambda(\ell_0/\ell-1)_+}
\le\frac1\alpha
$$

이다. $\lambda>0$이면 전환점 이전에는 길이가 늘수록 처리량이 증가하고, 전환점 이후에는 $1/\alpha$로 일정해진다.

모델의 계수 $\alpha,\lambda$와 전환점 $\ell_0$는 SSD 읽기 비용 측정값에 적합하여 결정한다.

#### 3.2.2 고정된 행 예산에서의 전체 읽기 비용

이제 이 모델을 이용해 정확히 $R$개 행을 선택한 mask $M$의 전체 읽기 비용을 살펴보자. 선택한 행 수가 같더라도 연속 구간의 구성에 따라 비용이 달라지며, two-line 모델에서는 이 차이를 짧은 구간의 추가 비용으로 표현할 수 있다.

선행연구의 구간별 비용을 합산하는 구조에 two-line 모델을 적용하자. $\sum_{C\in\mathcal C(M)}|C|=R$이므로 전체 비용은 다음과 같이 분해된다.

$$
\begin{aligned}
\widehat L_{\mathrm{2L}}(M)
&=\sum_{C\in\mathcal C(M)}T_{\mathrm{2L}}(|C|)\\
&=\alpha R
+\lambda\sum_{C\in\mathcal C(M)}(\ell_0-|C|)_+.
\end{aligned}
$$

따라서 같은 $R$에서 모델 비용의 차이는 전환점보다 짧은 구간들의 길이 부족분으로 결정된다. 각 구간은 길이가 $\ell_0$에 도달할 때까지 추가 비용을 줄일 수 있으며, 그 이후에는 추가 비용이 없다.

이 분해를 이용하면 고정된 행 예산에서의 비용 하한도 얻을 수 있다. 모든 구간의 길이가 $R$ 이하이므로 $\sum_C(\ell_0-|C|)_+\ge(\ell_0-R)_+$이고, 따라서

$$
\widehat L_{\mathrm{2L}}(M)
\ge
\alpha R+\lambda(\ell_0-R)_+
=T_{\mathrm{2L}}(R).
$$

길이 $R$의 단일 구간은 이 하한을 달성한다. $\lambda>0$일 때 $R<\ell_0$이면 단일 구간만 하한을 달성하지만, $R\ge\ell_0$이면 모든 구간의 길이가 $\ell_0$ 이상인 mask가 하한을 달성한다. 즉, 여러 구간으로 나뉘어 있더라도 각 구간이 충분히 길면 모델 비용은 동일한 $\alpha R$이다.

한편 행의 배치를 바꾸면 보존 중요도 $I(M)$도 달라진다. 또한 구간별 비용이 두 직선으로 이루어진 구조는 동적계획법의 전이 계산을 단순화한다. 다음 절에서는 이를 이용하여 중요도와 짧은 구간의 추가 비용을 함께 고려하는 다음 문제의 최적해를 구한다.

$$
\max_{\substack{M\in\{0,1\}^N\\\|M\|_1=R}}
\frac{I(M)}
{\displaystyle
\alpha R+
\lambda\sum_{C\in\mathcal C(M)}(\ell_0-|C|)_+
}.
$$

### 제 3 절 동적계획법을 이용한 최적 mask 탐색

앞 절에서 정의한 two-line 비용 모델 아래에서 정확히 $R$개 행을 선택하는 문제를 생각하자. 표기를 줄이기 위해 $T(\ell)=T_{\mathrm{2L}}(\ell)$, $L(M)=\widehat L_{\mathrm{2L}}(M)$이라 쓰고, 최적 비율을

$$
q^\star=
\max_{\substack{M\in\{0,1\}^N\\\|M\|_1=R}}
\frac{I(M)}{L(M)}
$$

이라 하자. 여기서 $1\le R\le N$, $v_i\ge0$이며, 앞 절의 계수 조건에 의해 모든 가능한 mask의 비용은 $L(M)\ge T(R)>0$이다.

비율의 추정값 $q$를 고정하면, 다음의 합 형태 목적함수를 동적계획법(DP) [4]으로 최대화할 수 있다.

$$
F_R(q)=
\max_{\substack{M\in\{0,1\}^N\\\|M\|_1=R}}
\{I(M)-qL(M)\}.
$$

먼저 고정된 $q$에서 이 문제를 푸는 방법을 설명한 뒤, DP 결과를 이용해 $q^\star$를 찾는 과정을 설명한다.

#### 3.3.1 고정된 $q$에서의 DP

행의 인덱스는 $0,\ldots,N-1$로 두고, 중요도의 누적합을 $P_j=\sum_{i=0}^{j-1}v_i$, $P_0=0$으로 정의하자. $D_{z,r}$는 앞의 $z+r$개 행에서 $z$개를 제외하고 $r$개를 선택했을 때의 $I-qL$의 최댓값이다. 필요한 상태의 범위는 $0\le z\le N-R$, $0\le r\le R$이다.

$z\ge1$인 mask에서 마지막으로 선택하지 않은 행을 기준으로 나누자. 그 행 앞에서 선택한 행 수가 $t$라면, 앞부분에는 제외한 행이 $z-1$개, 선택한 행이 $t$개 있다. 마지막으로 제외한 행의 인덱스는 $z+t-1$이고, 그 뒤의 $[z+t,z+r)$는 길이가 $r-t$인 연속 선택 구간이다.

제외한 행이 앞부분과 마지막 구간을 분리하므로 두 부분의 비용을 합산할 수 있다. 마지막 구간의 중요도는 $P_{z+r}-P_{z+t}$이므로

$$
\boxed{
D_{z,r}
=\max_{0\le t\le r}
\left\{
D_{z-1,t}
+P_{z+r}-P_{z+t}
-qT(r-t)
\right\}.
}
$$

$t=r$이면 mask가 선택하지 않은 행으로 끝나며, 마지막 구간은 비어 있다. 이 경우 $T(0)=0$을 사용한다. 모든 mask는 이러한 분해를 가지므로, 모든 $t$를 비교하는 위 점화식은 최적값을 구한다.

제외한 행이 없으면 앞의 $r$개 행을 모두 선택해야 하므로 초기값과 최종값은

$$
D_{0,r}=P_r-qT(r),
\qquad
F_R(q)=D_{N-R,R}
$$

이다. 최적 mask는 $(z,r)=(N-R,R)$에서 역추적한다. 각 상태에서 최댓값을 만드는 $t$를 찾아 $[z+t,z+r)$를 선택하고, $(z,r)\leftarrow(z-1,t)$로 이동한다. $z=0$에 도달하면 남은 앞의 $r$개 행을 모두 선택한다.

#### 3.3.2 Two-line 구조를 이용한 DP 계산

점화식에서 각 상태마다 모든 $t$를 따로 비교하면 계산량이 커진다. Two-line 모델에서는 마지막 구간을 빈 구간, 짧은 구간, 긴 구간으로 나누어 최댓값 계산을 공유할 수 있다.

정수 길이를 구분하기 위한 경계를

$$
h=\min(\lfloor\ell_0\rfloor,R)
$$

로 두자. $1\le r-t\le h$인 경우에는 짧은 구간의 비용식을, $r-t>h$인 경우에는 긴 구간의 비용식을 사용한다. $\ell_0$가 정수이면 경계에서 두 비용식이 같으므로 그 길이를 짧은 구간 쪽에 포함해도 된다. 비용 계산에 쓰는 전환점 $\ell_0$는 반올림하지 않는다.

점화식에서 $t$에 의존하는 항을

$$
\begin{aligned}
A_{z,t}&=D_{z-1,t}-P_{z+t}+q(\alpha-\lambda)t,\\
B_{z,t}&=D_{z-1,t}-P_{z+t}+q\alpha t
\end{aligned}
$$

로 모으면

$$
D_{z,r}=
\max\left\{
\begin{aligned}
&D_{z-1,r},\\
&P_{z+r}-q\bigl((\alpha-\lambda)r+\lambda\ell_0\bigr)
+\max_{\max(0,r-h)\le t<r}A_{z,t},\\
&P_{z+r}-q\alpha r
+\max_{0\le t<r-h}B_{z,t}
\end{aligned}
\right\}.
$$

세 항은 각각 마지막 구간이 비어 있는 경우, 짧은 경우, 긴 경우에 해당한다. 후보가 없는 범위의 최댓값은 $-\infty$로 둔다.

$r$이 증가할 때 $A_{z,t}$를 조회하는 범위는 폭이 $h$인 이동 구간이며, $B_{z,t}$를 조회하는 범위는 오른쪽 끝이 늘어나는 접두 구간이다. 따라서 이동 구간 최댓값과 누적 최댓값을 이용하면, 고정된 $z$에서 모든 $r$의 값을 $O(R+1)$ 시간에 계산할 수 있다.

DP 표의 크기는 $(N-R+1)(R+1)$이다. 역추적에서도 각 $z$마다 최대 $R+1$개의 후보를 비교하므로, 고정된 $q$에서의 DP 계산과 mask 복원에 필요한 시간과 메모리는 모두

$$
O\bigl((N-R+1)(R+1)\bigr)
$$

이다.

#### 3.3.3 최적 비율 $q$의 탐색

가능한 mask $M$에 대해

$$
I(M)-qL(M)
=L(M)\left(\frac{I(M)}{L(M)}-q\right)
$$

이고 $L(M)>0$이므로 다음이 성립한다.

$$
F_R(q)
\begin{cases}
>0,&q<q^\star,\\
=0,&q=q^\star,\\
<0,&q>q^\star.
\end{cases}
$$

최적 비율은 $F_R(q)=0$의 해이다. $F_R(q)$는 $q$에 대한 감소 일차함수들의 최댓값이므로 아래로 볼록하고 단조 감소한다. 이 근을 구하기 위해 각 점에서 접선의 가로축 절편으로 이동하는 Dinkelbach 방법 [5]을 사용한다.

길이 $R$의 연속 구간 중 중요도가 가장 큰 mask를 $M_C$, 중요도가 가장 높은 $R$개 행을 선택한 mask를 $M_T$라 하자.

$M_C$의 비용은 $T(R)$이고, 모든 가능한 mask는 $I(M)\le I(M_T)$, $T(R)\le L(M)$을 만족하므로 초기 하한과 상한을

$$
q_0=\frac{I(M_C)}{T(R)}
\le q^\star\le
u_0=\frac{I(M_T)}{T(R)}
$$

로 둔다.

$k$번째 반복에서 $q=q_k$로 DP를 풀고, 복원한 mask를 $M_k$라 하자. $F_R(q_k)=I(M_k)-q_kL(M_k)$을 이용하여 다음 비율을

$$
\boxed{
\begin{aligned}
q_{k+1}
&=\frac{I(M_k)}{L(M_k)}\\
&=\frac{q_kL(M_k)+F_R(q_k)}{L(M_k)}\\
&=q_k+\frac{F_R(q_k)}{L(M_k)}
\end{aligned}
}
$$

로 갱신한다.

$q_k\le q^\star$이면 $F_R(q_k)\ge0$이고, $M_k$도 정확히 $R$개 행을 선택하므로 $q_k\le q_{k+1}\le q^\star$이다. $F_R(q_k)>0$인 동안 비율은 증가하고, $F_R(q_k)=0$이면 $M_k$는 원래 비율 문제의 최적해이다. 가능한 mask의 수는 유한하므로, 정확한 DP 풀이와 산술 연산 아래에서는 유한 번의 반복으로 최적값에 도달한다.

#### 3.3.4 잔차를 이용한 상한의 갱신

임의의 최적 mask $M^\star$에 대해 $I(M^\star)=q^\star L(M^\star)$이다.

또한 $q^\star-q_k\ge0$이고 $T(R)\le L(M^\star)$이다.

$F_R(q_k)$의 정의에 의해 $I(M^\star)-q_kL(M^\star)\le F_R(q_k)$이므로

$$
\begin{aligned}
(q^\star-q_k)T(R)
&\le(q^\star-q_k)L(M^\star)\\
&=I(M^\star)-q_kL(M^\star)\\
&\le F_R(q_k).
\end{aligned}
$$

$T(R)>0$으로 나눈 뒤 양변에 $q_k$를 더하면

$$
q^\star
\le q_k+\frac{F_R(q_k)}{T(R)}.
$$

기존 상한 $u_k$와 위 식의 우변은 모두 $q^\star$ 이상이므로 상한을

$$
u_{k+1}
=\min\left\{
u_k,\;
q_k+\frac{F_R(q_k)}{T(R)}
\right\}
$$

로 갱신한다. 각 반복에서 $q_k\le q^\star\le u_k$를 유지하며, $q_0>0$일 때

$$
u_k-q_k\le\varepsilon q_0
$$

이면 반복을 종료한다.

구현에서는 float64 연산과 $\varepsilon=10^{-6}$을 사용한다. DP를 $K$회 호출할 때 DP 계산과 mask 복원에 드는 총 시간은 $O(K(N-R+1)(R+1))$이다.

### 제 4 절 타일 기반 행 선택

Global DP는 최적해를 구하지만 행렬이 커지면 계산 시간이 길어지고, Chunk Greedy는 여러 길이의 중첩 후보 구간을 많이 만들어 정렬해야 한다. 본 절에서 제안하는 Tiles는 행들을 길이 $B$의 겹치지 않는 타일로 나누어 완전 타일 후보의 수를 $O(N/B)$개로 줄이고, 남은 예산만 하나의 연속 구간으로 채운다. 중요한 행들이 한 배치의 타일 경계에 걸려 나뉘는 경우를 완화하기 위해, 반 타일만큼 어긋난 두 배치를 함께 비교한다.

타일 길이를 양의 정수 $B$라 하자. 시작 행을 $0$과 $d=\lfloor B/2\rfloor$로 두면 두 배치의 타일은

$$
\boxed{
\begin{aligned}
\mathcal T_1&=\{C_{0,B},C_{B,B},C_{2B,B},\ldots\},\\
\mathcal T_2&=\{C_{d,B},C_{d+B,B},C_{d+2B,B},\ldots\}
\end{aligned}
}
$$

이다. 끝 행이 $N-1$을 넘는 타일은 제외하고, 각 배치에서 mask를 독립적으로 구성한다.

행 예산을

$$
R=KB+r,
\qquad
K=\left\lfloor\frac RB\right\rfloor,
\qquad
0\le r<B
$$

로 나누고, 각 배치에서 중요도 $\sum_{i\in C}v_i$가 큰 $K$개 타일을 선택한다.

$r>0$이면 선택한 타일과 겹치지 않는 길이 $r$의 연속 구간 중 중요도가 가장 큰 구간을 추가한다. $R<B$이면 중요도가 가장 큰 길이 $R$의 연속 구간을 선택한다.

예산을 채운 mask 중 $I(M)/L(M)$이 큰 것을 $M_{\mathrm{Tiles}}$로 선택한다.

이처럼 타일 길이 $B$는 중요도 최대화와 읽기 비용 최소화 사이의 균형을 조절한다. 한쪽 극단인 $B=1$에서 Tiles는 Top-$R$과 같아져 보존 중요도 $I(M)$을 전역 최대화한다. 반대쪽인 $B\ge\ell_0$에서는 선택한 모든 완전 타일이 포화 처리량 기울기 $\alpha$로 읽히므로, $R\ge B$일 때 two-line 모델의 추가 비용은 완전 타일과 합쳐지지 않은 잔여 구간 하나에서만 발생할 수 있다. 따라서

$$
\alpha R
\le L(M_{\mathrm{Tiles}})
\le\alpha(R-r)+T(r)
$$

이다. $r=0$이거나 잔여 구간이 완전 타일과 합쳐지면 비용 하한인 $L(M_{\mathrm{Tiles}})=\alpha R$을 달성한다.

중요도 누적합과 상위 $K$개 타일의 부분 선택을 이용하기 때문에, 고정된 $B$에서 시간 복잡도는 평균 $O(N)$, 메모리 복잡도는 $O(N)$이다.

### 제 5 절 최소 구간 길이 제약과 최적값의 보장

Two-line 모델에서는 같은 수의 행을 선택하고 모든 구간이 충분히 길면 읽기 비용이 동일해진다. 이 성질을 이용하여 길이 제약 아래에서의 최적화 문제를 정리하고, 중요도 보존율로 원래 최적값에 얼마나 가까운지 평가해 볼 것이다.

mask $M$의 중요도–지연시간 비율을 $q(M)=I(M)/L(M)$이라 하자.

#### 3.5.1 길이 제약 아래에서의 최적해

정확히 $R$개 행을 선택하는 문제에, 모든 최대 연속 구간 $C\in\mathcal C(M)$의 길이가 $\ell_0$ 이상이어야 한다는 조건을 추가하자. 이 조건이 가능하도록 $\lceil\ell_0\rceil\le R\le N$을 가정한다. 이때 길이 $R$의 단일 구간은 항상 조건을 만족한다.

각 구간은 $T(|C|)=\alpha|C|$를 만족하고, 구간 길이의 합은 $R$이므로 전체 읽기 비용은

$$
\begin{aligned}
L(M)
&=\sum_{C\in\mathcal C(M)}T(|C|)\\
&=\alpha\sum_{C\in\mathcal C(M)}|C|
=\alpha R.
\end{aligned}
$$

따라서 선택한 행의 위치나 구간의 수가 달라도 읽기 비용은 같다. 중요도–지연시간 비율의 분모가 고정되므로, 이 조건 아래에서는 중요도를 최대화하는 mask가 비율도 최대화한다.

그 mask를 $M_{\mathrm{sat}}^\star$, 보존 중요도를 $I_{\mathrm{sat}}=I(M_{\mathrm{sat}}^\star)$이라 하자. 길이 제약 아래에서의 최적 비율은

$$
q_{\mathrm{sat}}
=q(M_{\mathrm{sat}}^\star)
=\frac{I_{\mathrm{sat}}}{\alpha R}
$$

이다.

#### 3.5.2 일반적인 mask에 대한 보장

이제 같은 행 예산에서 길이 조건을 두지 않은 문제의 최적 비율 $q^\star$와 비교하자.

중요도가 가장 높은 $R$개 행을 선택한 Top-$R$ mask를 $M_T$, 그 중요도를 $I_T=I(M_T)$라 하자. 정확히 $R$개 행을 선택한 모든 mask는 $I(M)\le I_T$를 만족한다. 또한 two-line 모델에서 $L(M)\ge\alpha R$이므로

$$
q^\star\le\frac{I_T}{\alpha R}.
$$

이 상한은 중요도 상한 $I_T$와 비용 하한 $\alpha R$을 결합한 것이다. 두 값을 동시에 달성하는 mask가 존재하지 않더라도 성립한다.

$I_T>0$이면 $q^\star>0$이다. 정확히 $R$개 행을 선택하는 임의의 mask $M$에 대해 $q(M)\ge0$이므로

$$
\boxed{
\begin{aligned}
\frac{q(M)}{q^\star}
&\ge\frac{q(M)}{I_T/(\alpha R)}\\
&=\frac{I(M)}{I_T}\,
\frac{\alpha R}{L(M)}.
\end{aligned}
}
$$

오른쪽 마지막 식의 두 항은 각각 Top-$R$ 대비 중요도 보존율과 읽기 효율의 상한 대비 달성률이다. 후자는 행 단위 처리량 $R/L(M)$을 그 상한 $1/\alpha$로 나눈 값이다. 두 항은 모두 $0$과 $1$ 사이에 있으며, 그 곱으로 최적 비율 대비 달성률의 하한을 얻는다.

#### 3.5.3 중요도 보존율에 따른 보장

모든 최대 연속 구간의 길이가 $\ell_0$ 이상인 mask는 비용 하한 $L(M)=\alpha R$을 달성한다. 따라서 앞 절의 보장에서 읽기 효율에 해당하는 항이 $1$이 되어

$$
\frac{q(M)}{q^\star}
\ge
\frac{I(M)}{I_T}
\underbrace{\frac{\alpha R}{L(M)}}_{=1}
=\frac{I(M)}{I_T}.
$$

이 조건 아래에서는 읽기 비용을 더 줄일 수 없으므로, 중요도 보존율만으로 최적 비율 대비 달성률을 보장할 수 있다. 중요도 상한 $I_T$에 도달하지 못하더라도, 비용 쪽의 하한은 이미 달성한 상태이기 때문이다.

특히 길이 제약 아래에서의 최적 mask $M_{\mathrm{sat}}^\star$에 적용하면

$$
\boxed{
\frac{q_{\mathrm{sat}}}{q^\star}
\ge
\frac{I_{\mathrm{sat}}}{I_T}.
}
$$

$M_{\mathrm{sat}}^\star$도 원래 문제에서 선택할 수 있는 mask이므로 $q_{\mathrm{sat}}\le q^\star$이다. 따라서 길이 제약 아래에서 Top-$R$ 중요도의 $95\%$ 이상을 보존하면, 중요도–지연시간 비율도 원래 최적값의 $95\%$ 이상이다.

이 보장은 원래 최적 mask를 직접 구하지 않고도 $I_{\mathrm{sat}}$과 $I_T$만으로 확인할 수 있다. 여기서 비용 하한의 달성과 비율에 대한 보장은 two-line 모델의 추정 비용을 기준으로 한다.

한편 $B\ge\ell_0$, $R\ge B$로 설정한 Tiles의 mask $M_{\mathrm{Tiles}}$에는 본 절의 단순화된 하한 $I(M)/I_T$가 항상 그대로 적용되지는 않는다. 선택한 완전 타일들의 길이는 모두 $\ell_0$ 이상이지만, $r=R\bmod B$가 $0<r<\ell_0$이고 잔여 구간이 어느 완전 타일과도 인접하지 않으면 길이 $r<\ell_0$인 구간이 하나 남기 때문이다. 이 경우에는 잔여 구간에서 최소 길이 조건이 깨져 $L(M_{\mathrm{Tiles}})=\alpha R+\lambda(\ell_0-r)>\alpha R$가 되므로, 3.5.2절의 일반 하한에 따라 읽기 효율 항 $\alpha R/L(M_{\mathrm{Tiles}})$를 함께 곱해야 한다. $r=0$이거나 잔여 구간이 인접한 완전 타일과 합쳐져 길이가 $B+r\ge\ell_0$가 될 때에만 모든 구간이 $\ell_0$ 이상이 되어 중요도 보존율만으로 하한이 성립한다.

## 제 4 장 실험

이 장에서는 세 가지 실험을 다룬다. 4.1절에서는 two-line 모델을 실험 장치의 읽기 비용에 적합하고, 4.2절에서는 이 비용 모델 아래에서 선택 방법들을 최적해와 비교하며, 4.3절에서는 행을 선택하는 시간과 SSD에서 읽는 시간을 직접 측정한다. 모든 실험은 표 4.1의 두 장치—외장 GPU와 PCIe 4.0 SSD를 갖춘 노트북과, Neuron Chunking [3]이 기본 평가 환경으로 사용한 공유 메모리·PCIe 3.0 SSD 구성의 임베디드 보드 Jetson Orin Nano—에서 동일한 절차로 수행하고 두 장치의 결과를 함께 제시한다.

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

### 제 1 절 Chunk 크기에 따른 SSD 읽기 비용

이번 실험에서는 3.2절에서 도입한 two-line 모델이 두 실험 장치의 읽기 비용을 얼마나 잘 근사하는지 살펴보았다. 각 장치의 chunk 크기별 읽기 비용에 모델을 적합하고, 별도의 반복 측정값으로 오차를 평가하여 4.2절의 알고리즘 비교에 사용할 비용 함수를 정한다.

#### 4.1.1 측정 설정

두 장치의 SSD에 저장한 128 MiB 파일을 대상으로, 6개 스레드와 O_DIRECT를 사용하여 읽기 비용을 측정하였다. 조사한 chunk 크기는 다음 두 구간의 432개이다.

- 1–320 KiB: 1 KiB 간격
- 324–768 KiB: 4 KiB 간격

한 크기의 처리량은 2.2절에서 설명한 비용 측정 방식에 따라 다음 순서로 추정하였다.

1. 같은 크기의 chunk 사이에 32 KiB를 비워 두고, chunk 수를 늘려 가며 읽는다.
2. 각 읽기 조건에서 3회 warmup 후 10회 측정하고, 그 시간의 중앙값을 사용한다.
3. 처리량의 변화가 작아지는 구간을 찾아 대표 처리량을 추정한다.

전체 크기 범위에 대한 측정은 두 장치 모두 7회 반복하였다. 각 반복에서는 크기를 방문하는 순서를 무작위로 섞어, 항상 같은 순서로 측정할 때 발생할 수 있는 영향을 줄였다. Jetson Orin Nano에서는 직접 읽기 하나가 커널의 NVMe 인터럽트 timeout까지 멈추는 현상이 드물게 발생하여, 500 ms 이상 걸린 읽기는 버리고 다시 측정하였다(전체 측정 중 229회).

요청 크기를 $z$ KiB, 반복 $t$에서 추정한 처리량을 $\widehat\beta_t(z)$ MiB/s라 하자. 이를 chunk당 읽기 비용으로 환산하면

$$
T_t(z)=\frac{1000z}{1024\widehat\beta_t(z)}
\qquad \mathrm{ms/chunk}
$$

이다. 이후 모델에 적합하는 값은 이처럼 배치 처리량으로 환산한 chunk당 비용이다. 처리량 계산에는 O_DIRECT 정렬을 위한 padding을 제외한 논리적 요청 크기를 사용하였다.

#### 4.1.2 모델의 적합과 평가

7회 반복 중 앞의 4회를 **train 자료**, 나머지 3회를 **test 자료**라 부른다. 모델의 계수와 전환점은 모두 train 자료만으로 결정하고, 오차는 적합에 쓰지 않은 test 자료로 평가하였다. 각 요청 크기에서 train 자료의 중앙값을 $T_{\mathrm{train}}(z)$, test 자료의 중앙값을 $T_{\mathrm{test}}(z)$라 하자.

모델 적합에는 행 수 대신 요청 크기 $z$를 사용한다. 3.2절의 $\alpha,\lambda,\ell_0$에 대응하는 KiB 단위 계수와 전환점을 각각 $\alpha_z,\lambda_z,z_0$라 하자. 가중치 한 행의 크기가 $w$ KiB이면 $z=w\ell$이므로, 행 단위 모델과는 다음 관계를 갖는다.

$$
\alpha=w\alpha_z,
\qquad
\lambda=w\lambda_z,
\qquad
\ell_0=\frac{z_0}{w}.
$$

적합한 모델은 다음 세 가지이다.

- **Two-line**: 3.2절의 모델이다. 계수 제약을 유지하면서, 측정한 각 크기를 전환점 후보로 두고 비음수 최소제곱법으로 계수를 적합하였다. 그중 train RMSE가 가장 작은 전환점을 선택하였다.
- **Hinge**: 연속된 두 직선으로 구성된 비교 모델이다. 큰 요청에서 비용이 요청 크기에 정비례해야 한다는 제약을 두지 않는다. 전환점은 two-line과 같이 train RMSE로 선택하였다.
- **Affine**: 하나의 직선으로 구성된 비교 모델이다.

두 비교 모델의 식은 다음과 같다.

$$
\begin{aligned}
T_{\mathrm H}(z)&=a_{\mathrm H}+b_{\mathrm H}z+c_{\mathrm H}(z-z_{\mathrm H})_+,\\
T_{\mathrm A}(z)&=a_{\mathrm A}+b_{\mathrm A}z.
\end{aligned}
$$

모든 크기에 같은 가중치를 부여하였으므로, 측정 간격이 촘촘한 320 KiB 이하 구간이 더 많은 관측값을 제공한다.

평가에는 두 지표를 사용한다. 적합된 모델의 예측값을 $\widehat T(z)$, 432개 요청 크기의 집합을 $\mathcal Z$라 하면, test 자료에 대한 두 지표는

$$
\mathrm{RMSE}=\sqrt{\frac{1}{|\mathcal Z|}\sum_{z\in\mathcal Z}\bigl(\widehat T(z)-T_{\mathrm{test}}(z)\bigr)^2},
\qquad
\mathrm{MAPE}=\frac{100}{|\mathcal Z|}\sum_{z\in\mathcal Z}\frac{\bigl|\widehat T(z)-T_{\mathrm{test}}(z)\bigr|}{T_{\mathrm{test}}(z)}
$$

이다. **RMSE**는 비용 예측의 절대적인 오차 크기를, **MAPE**는 측정 비용 대비 절대 오차의 평균 비율을 나타낸다. Train RMSE는 같은 식에서 $T_{\mathrm{test}}$ 대신 $T_{\mathrm{train}}$을 사용한 값이다.

#### 4.1.3 결과와 해석

그림 4.1은 두 장치에서 측정한 모든 요청 크기에서의 처리량을 보여준다. 노트북의 PCIe 4.0 SSD는 작은 요청에서 처리량이 빠르게 오르다가 240 KiB 부근에서 포화한다(train 자료의 최고 처리량 위치 240 KiB, 3점 이동 중앙값의 99% 도달 위치 $s_{99}=233$ KiB). Jetson Orin Nano의 PCIe 3.0 SSD는 포화 처리량이 약 3,050 MiB/s로 노트북보다 낮고, 포화에 이르는 크기도 약 2.5배 크다(train 최고 처리량 위치 608 KiB, 99% 도달 위치 $s_{99}=560$ KiB).

<figure class="report-figure">
  <img src="figures/01/01_throughput.png" alt="노트북에서 요청 크기에 따른 처리량">
  <p align="center"><small>(a) 노트북 (WD_BLACK SN850X, PCIe 4.0 x4)</small></p>
  <img src="figures/01/01_throughput_jetson.png" alt="Jetson Orin Nano에서 요청 크기에 따른 처리량">
  <p align="center"><small>(b) Jetson Orin Nano (SK hynix Gold P31, PCIe 3.0 x4)</small></p>
  <figcaption><em>그림 4.1: 두 장치에서 전체·train·test 자료의 읽기 비용 중앙값으로 환산한 처리량. 수직선은 train 자료의 최고 처리량 위치와 3점 이동 중앙값을 적용한 처리량의 99% 도달 위치를 나타낸다.</em></figcaption>
</figure>

전체 측정 크기에 대한 train RMSE를 최소화하여 선택된 two-line 모델의 전환점은 노트북에서 $z_0=208$ KiB, Jetson Orin Nano에서 $z_0=636$ KiB였다(이 값은 위의 두 처리량 지표와 구분한다). $z$를 KiB, 비용을 µs로 두면 두 장치에서 적합된 모델은 각각

$$
\begin{aligned}
T_{\mathrm{2L}}^{\text{노트북}}(z)&\approx
\begin{cases}
12.22+0.1251\,z, & 0<z<208,\\
0.1838\,z, & z\ge208,
\end{cases}\\
T_{\mathrm{2L}}^{\text{Jetson}}(z)&\approx
\begin{cases}
28.11+0.2803\,z, & 0<z<636,\\
0.3245\,z, & z\ge636
\end{cases}
\end{aligned}
$$

이다. 3.2절의 기호로는 노트북이 $\alpha_z\approx0.1838\;\mathrm{\mu s/KiB}$, $\lambda_z\approx0.0588\;\mathrm{\mu s/KiB}$이고, Jetson이 $\alpha_z\approx0.3245\;\mathrm{\mu s/KiB}$, $\lambda_z\approx0.0442\;\mathrm{\mu s/KiB}$이다.

그림 4.2는 두 장치의 test 자료 측정값과 각 모델의 예측 곡선을 비교하며, 표 4.2에는 두 장치에서 전환점을 적합한 two-line 및 hinge 모델과 affine 모델의 오차를 정리하였다.

<figure class="report-figure">
  <img src="figures/01/02_model_fit.png" alt="노트북에서 Test 자료의 읽기 비용과 모델 예측 곡선">
  <p align="center"><small>(a) 노트북 (Two-line (efficiency) 고정 전환점: 240 KiB)</small></p>
  <img src="figures/01/02_model_fit_jetson.png" alt="Jetson Orin Nano에서 Test 자료의 읽기 비용과 모델 예측 곡선">
  <p align="center"><small>(b) Jetson Orin Nano (Two-line (efficiency) 고정 전환점: 608 KiB)</small></p>
  <figcaption><em>그림 4.2: 두 장치에서의 요청 크기별 읽기 비용 측정값과 모델 예측. Test profile은 test 자료의 중앙값이다. Two-line (free)는 표 4.2의 Two-line 모델이며, Two-line (efficiency)는 전환점을 각 장치의 train 최고 처리량 크기로 고정한 비교 설정이다.</em></figcaption>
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

노트북에서 two-line 모델은 affine 모델보다 훨씬 작은 test 오차를 보였으며(test RMSE 2.043 µs, test MAPE 3.415%), Jetson Orin Nano에서도 전환점이 세 배 가까이 커졌음에도 test RMSE 5.967 µs, test MAPE 5.281%로 근사 정확도가 유지되었다. 두 장치 모두 train RMSE와 test RMSE가 비슷하여, 적합에 쓰지 않은 반복 측정에서도 일관된 오차를 보였다. 비교 모델 중 test 오차가 가장 작은 것은 두 장치 모두 hinge 모델이었으나, Jetson에서 hinge 모델은 전환점을 40 KiB에 두고 큰 요청에서 기울기가 완만해지는 오목한 형태로 적합되어 포화 이후 원점 비례 조건을 만족하지 않는다.

크기별 오차를 더 자세히 보기 위해, 그림 4.3에 두 장치에서 예측값으로부터 test 자료의 측정값을 뺀 잔차를 나타내었다. 노트북의 약 480 KiB 구간과 Jetson의 약 260–310 KiB 및 516–540 KiB 구간에서는 여러 모델이 실제 읽기 비용을 낮게 예측하며(음의 잔차), 이는 그림 4.1에서 나타난 각 장치의 국소적인 처리량 하락과 대응한다.

<figure class="report-figure">
  <img src="figures/01/03_residuals.png" alt="노트북에서 각 모델의 예측 잔차">
  <p align="center"><small>(a) 노트북</small></p>
  <img src="figures/01/03_residuals_jetson.png" alt="Jetson Orin Nano에서 각 모델의 예측 잔차">
  <p align="center"><small>(b) Jetson Orin Nano</small></p>
  <figcaption><em>그림 4.3: 두 장치에서의 요청 크기별 예측 잔차. 양수는 읽기 비용의 과대 예측, 음수는 과소 예측을 의미한다.</em></figcaption>
</figure>

이처럼 두 장치의 실측 처리량에는 모두 요청 크기에 따른 국소적인 변동이 남아 있다. 3.2절에서 둔 일정한 포화 처리량은 이러한 변동을 단순화한 근사 조건이며, 이 실험에서는 두 SSD에서 그에 따른 오차를 평가하였다.

### 제 2 절 비용 모델에서의 선택 알고리즘 비교

이번 실험에서는 4.1절에서 각 장치에 적합한 two-line 모델을 사용하여, 노트북과 Jetson Orin Nano의 비용 함수 아래에서 Global DP, Chunk Greedy, Tiles, Top-$R$의 보존 중요도와 추정 읽기 비용을 비교하였다. 3.3절의 Global DP를 고정 행 예산에서의 비율 최적해로 두고, 각 선택 방법이 이 기준에 얼마나 가까운지 살펴본다. 이 절의 지연시간은 비용 모델의 추정값이며, 행을 선택하는 계산 시간과 실제 SSD 읽기 시간은 4.3절에서 다룬다.

#### 4.2.1 입력 자료와 비용 모델

중요도는 각 장치에서 실제 언어 모델을 실행하여 얻었다. [Qwen2.5-0.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct)에 세 개의 텍스트 입력을 주고, attention과 MLP의 projection에 들어가는 activation을 수집하였다. 채널별 activation 절댓값의 평균을 그 채널의 중요도로 삼았으며, 이 중요도 벡터 하나를 trace라 부른다. 장치마다 총 504개 trace를 사용하였다.

가중치는 원소당 2바이트이며, 입력 채널별 가중치를 한 행으로 배열했을 때 행 수를 $N$, 행당 원소 수를 $D$라 하자. Projection의 크기 $N\times D$는 다음 네 가지이다.

- $896\times128$ ($w=0.25$ KiB)
- $896\times896$ ($w=1.75$ KiB)
- $896\times4864$ ($w=9.50$ KiB)
- $4864\times896$ ($w=1.75$ KiB)

모든 방법에 4.1절에서 각 장치에 적합한 two-line 모델을 적용하였다. 한 행의 크기가 $w$ KiB이면 전환점은 $\ell_0=z_0/w$행이므로, 예를 들어 $896\times896$($w=1.75$ KiB)에서는 노트북($z_0=208$ KiB)이 $\ell_0\approx118.86$, Jetson Orin Nano($z_0=636$ KiB)가 $\ell_0\approx363.43$이다. 선택된 행들을 최대 연속 구간으로 합친 뒤 각 구간의 비용을 더하여 $L(M)$을 계산하였다.

각 trace에서 요청 행 비율을 $f\in\{0.1,0.2,\ldots,0.9\}$로 바꾸며

$$
R=\max\{1,\lfloor fN\rfloor\}
$$

개의 행을 예산으로 주었다.

#### 4.2.2 비교 방법과 평가 지표

비교한 방법은 다음 네 가지이다.

- **Global DP**: 정확히 $R$개 행을 선택하면서 $I(M)/L(M)$을 최대화하는 3.3절의 방법이다. 다른 방법을 평가하는 기준으로 사용한다.
- **Top-$R$**: 중요도가 가장 큰 $R$개 행을 선택한다.
- **Tiles**: 3.4절의 방법이다. 타일 길이는 각 장치의 전환점을 올림한 $B=\lceil\ell_0\rceil$을 기본으로 하고, 이보다 길거나 짧은 길이도 함께 시험하였다.
- **Chunk Greedy**: 2.2절의 greedy 방법이다. 다른 방법과 같은 장치별 two-line 비용을 제공하였으며, 후보 설정은 원 논문의 기하 설정을 따라 두 장치 모두 $\ell_{\min}=\Delta\ell=J=8$ KiB($4864\times896$에서는 $\ell_{\min}=\Delta\ell=12$ KiB, $J=16$ KiB)로 두고, 최대 크기는 각 장치의 99% 도달 크기 $s_{99}$(노트북 233 KiB, Jetson 560 KiB)로 두었다.

Global DP, Tiles, Top-$R$은 예산을 모두 채우지만, Chunk Greedy는 더 적은 행을 선택할 수 있다. 비교에는 각 방법이 실제로 반환한 mask의 중요도와 비용을 사용하였다.

평가에는 두 지표를 사용한다. **보존 중요도**는 전체 중요도 중 mask가 보존한 비율이다. **DP 대비 비율**은 같은 trace와 요청 예산에서, 각 방법의 중요도–지연시간 비율을 Global DP의 값으로 나눈 것이다. 3.5절과 같이 $q(M)=I(M)/L(M)$이라 쓰고 Global DP의 mask를 $M_{\mathrm{DP}}$라 하면, 두 지표는 차례로

$$
100\cdot\frac{I(M)}{\sum_i v_i},
\qquad
100\cdot\frac{q(M)}{q(M_{\mathrm{DP}})}
$$

이며 단위는 %이다. 아래의 수치는 모두 trace 간 중앙값이며, DP 대비 비율은 trace마다 먼저 계산한 뒤 중앙값을 구하였다.

#### 4.2.3 중요도와 추정 읽기 비용

그림 4.4는 두 장치의 $896\times896$에서 요청 예산을 바꾸었을 때의 결과이다. 각 점은 하나의 trace이며, 같은 예산에서 중요도와 지연시간의 중앙값을 각각 구하여 연결하였다. 점선은 각 장치에서의 Global DP 중앙값을 나타낸다.

<figure class="report-figure report-figure--wide">
  <img src="figures/02/01_importance_latency_896x896.png" alt="노트북 896 × 896에서 Global DP, Chunk Greedy, Tiles, Top-R의 보존 중요도와 추정 읽기 비용">
  <p align="center"><small>(a) 노트북 ($s=\ell_0\approx118.86$행)</small></p>
  <img src="figures/02/01_importance_latency_896x896_jetson.png" alt="Jetson Orin Nano 896 × 896에서 Global DP, Chunk Greedy, Tiles, Top-R의 보존 중요도와 추정 읽기 비용">
  <p align="center"><small>(b) Jetson Orin Nano ($s=\ell_0\approx363.43$행)</small></p>
  <figcaption><em>그림 4.4: 두 장치에서 요청 행 비율에 따른 보존 중요도와 two-line 추정 읽기 비용 ($896\times896$). 색은 요청 비율을 나타내며, 그림의 s는 행 단위 전환점이고 Paper greedy는 본문의 Chunk Greedy이다. Baseline/coarse와 fine 패널은 서로 다른 가로축 범위를 사용하고, 가로축은 로그 척도이다.</em></figcaption>
</figure>

요청 비율이 50%일 때는 $R=448$이다. 이 예산에서 두 장치의 네 방법 결과를 정리하면 표 4.3과 같다. Tiles는 각 장치의 $B=\lceil\ell_0\rceil$(노트북 $119$, Jetson $364$)을 사용하였다.

표 4.3: $896\times896$, 50% 예산에서의 보존 중요도와 추정 읽기 비용 (trace 간 중앙값)

| 장치 | 방법 | 보존 중요도 (%) | 추정 읽기 비용 (ms) | DP 대비 비율 (%) |
| --- | --- | ---: | ---: | ---: |
| 노트북 | Global DP | 58.44 | 0.1441 | 100.00 |
|  | Chunk Greedy | 58.97 | 0.1483 | 96.82 |
|  | Tiles ($B=119$) | 56.32 | 0.1470 | 95.87 |
|  | Top-$R$ | 72.48 | 2.6400 | 7.22 |
| Jetson | Global DP | 54.74 | 0.2544 | 100.00 |
|  | Chunk Greedy | 57.48 | 0.2760 | 94.84 |
|  | Tiles ($B=364$) | 55.66 | 0.2760 | 94.54 |
|  | Top-$R$ | 72.40 | 6.0661 | 5.85 |

두 장치 모두에서 같은 경향이 나타났다. Top-$R$은 중요도를 가장 많이 보존하지만, 추정 읽기 비용이 노트북에서 다른 세 방법의 18배, 전환점이 더 큰 Jetson에서는 22배 이상으로 커진다. Tiles와 Chunk Greedy는 Top-$R$보다 중요도를 덜 보존하는 대신 읽기 비용을 Global DP와 비슷한 수준으로 낮추어, 두 장치 모두에서 최적 비율의 95–97% 안팎에 도달하였다.

표 4.3에서 Chunk Greedy가 두 장치 모두 Global DP보다 높은 보존 중요도(노트북 58.97% 대 58.44%, Jetson 57.48% 대 54.74%)를 보인 것은 Global DP가 중요도 $I(M)$ 자체가 아니라 비율 $I(M)/L(M)$을 최대화하기 때문이다. $R=448$에서 Global DP는 대부분의 trace(노트북 77.8%, Jetson 87.5%)에서 전환점보다 짧은 구간을 두지 않고 최소 읽기 비용 $\alpha R$(노트북 0.1441 ms, Jetson 0.2544 ms)을 유지한다. 반면 Chunk Greedy는 잔여 예산을 채우는 과정에서 $\ell_0$보다 짧은 후보 구간을 자주 포함하여(노트북 96.5%, Jetson 93.1%의 trace에서 발생) 중요도를 더 얻는 대신, 짧은 구간의 추가 비용으로 추정 읽기 비용이 더 큰 비율로(0.1483 ms, 0.2760 ms) 늘어난다. 분모의 상대 증가율이 분자보다 크므로 목적함수인 비율은 두 장치의 모든 trace에서 Global DP보다 낮다(중앙값 96.82%, 94.84%). 또한 Tiles의 추정 읽기 비용이 최소 비용 $\alpha R$보다 약간 큰 것(노트북 0.1470 ms, Jetson 0.2760 ms)은 $448=3\times119+91$(노트북)과 $448=1\times364+84$(Jetson)에서 전환점보다 짧은 잔여 구간($r=91$, $r=84$)이 남기 때문이며, 이 구간이 완전 타일과 떨어져 놓인 trace(노트북 88.2%, Jetson 89.6%)에서는 3.5.3절에서 설명한 대로 잔여 구간의 추가 비용 $\lambda(\ell_0-r)$이 더해진다.

네 가지 shape 전체의 50% 예산 DP 대비 비율을 표 4.4에 정리하였다. 두 장치의 모든 shape에서 Tiles와 Chunk Greedy의 DP 대비 비율은 94.5%를 넘었고, Top-$R$은 노트북에서 27% 미만, Jetson에서 22% 미만이었다. 두 방법을 비교하면 노트북에서는 네 shape 중 세 곳에서 Chunk Greedy가 0.9–2.2%p 높았던 반면, 전환점이 큰 Jetson에서는 반대로 네 shape 중 세 곳($896\times128$, $896\times4864$, $4864\times896$)에서 Tiles가 Chunk Greedy보다 0.3–2.2%p 높았다.

표 4.4: 두 장치의 네 가지 shape에서 50% 예산일 때의 DP 대비 비율 (%, trace 간 중앙값)

| $N\times D$ | 노트북 Chunk Greedy | 노트북 Tiles | 노트북 Top-$R$ | Jetson Chunk Greedy | Jetson Tiles | Jetson Top-$R$ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| $896\times128$ | 99.72 | 100.00 | 1.30 | 99.71 | 100.00 | 1.28 |
| $896\times896$ | 96.82 | 95.87 | 7.22 | 94.84 | 94.54 | 5.85 |
| $896\times4864$ | 97.51 | 95.78 | 26.60 | 94.91 | 97.11 | 21.24 |
| $4864\times896$ | 98.68 | 96.46 | 6.10 | 97.08 | 97.98 | 4.84 |

<section class="report-measurement-setup">

### 제 3 절 실제 선택 시간과 SSD 읽기 시간 비교

이번 실험에서는 두 장치에서 모두 Chunk Greedy, Tiles, Top-$R$을 실제로 실행하고, 선택한 행들을 각 장치의 SSD에 저장한 파일에서 읽는 시간을 측정하였다. 4.2절의 지연시간은 비용 모델의 추정값이었고, 행을 선택하는 계산에 걸리는 시간은 다루지 않았다. 여기서는 두 하드웨어에서 행을 선택하는 시간과 SSD에서 읽는 시간을 직접 측정하여 두 가지를 확인한다. 첫째는 4.2절에서 추정한 방법 간 읽기 비용의 관계가 **실제 읽기 시간**에서도 나타나는지이고, 둘째는 **행을 선택하는 계산 시간**을 포함하면 방법 간 차이가 어떻게 달라지는지이다. Global DP는 이번 실측 비교에 포함하지 않았다.

#### 4.3.1 측정 설정

각 장치의 4.2절 중요도 자료에서 shape별로 저장 순서상 균등한 간격의 32개 trace를 골라, 장치마다 총 128개를 사용하였다. 요청 행 비율은 $f\in\{0.3,0.4,\ldots,1.0\}$으로 바꾸었으며, 행 예산은 4.2절과 같이

$$
R=\max\{1,\lfloor fN\rfloor\}
$$

이다.

읽는 대상은 임의 바이트로 채워 각 장치의 SSD에 저장한 파일이다. 행마다 실제 가중치와 같은 바이트 수를 갖도록 파일의 행을 해석하고, 선택한 행 위치에 해당하는 데이터를 읽었다. 읽기에는 4.1절과 같이 최대 6개 스레드와 O_DIRECT를 사용한다. 실제 모델 가중치를 사용한 추론은 이 측정에 포함하지 않는다.

각 trace와 예산에서 3회 warmup 뒤 30회 측정하였다. 매 반복에서 방법의 실행 순서를 무작위로 섞었고, 방법마다 mask를 다시 계산한 뒤 읽기를 수행하였다. Jetson Orin Nano에서는 4.1.1절과 같이 500 ms 이상 멈춘 읽기를 버리고 다시 측정하였다(전체 측정 중 92회).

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

4.2절에서는 모든 방법에 two-line 모델의 비용을 주었다. 이번에는 근사 대신 4.1절에서 각 장치에 대해 측정한 크기별 비용(7회 반복 전체의 중앙값)을 그대로 주었다. 이에 맞추어 Tiles의 기준 크기도 측정한 크기 중 KiB당 비용이 가장 작은 크기 $z_\ast$(노트북 **240 KiB**, Jetson Orin Nano **648 KiB**)로 두었다.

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

Chunk Greedy의 선택 시간은 후보를 얼마나 촘촘하게 만드는지에 따라 달라진다. 2.2절의 최소 후보 길이 $\ell_{\min}$과 이동 간격 상한 $J$가 작을수록 점수를 계산하고 정렬할 후보가 늘어나기 때문이다. 최대 후보 길이는 읽기 비용을 측정한 상한인 768 KiB에 해당하는 행 수로 두고, $\ell_{\min}$과 $J$($\Delta\ell=\ell_{\min}$)는 측정 전에 장치와 shape마다 다음 순서로 정하였다.

1. 두 값을 각각 4–64 KiB 범위에서 4 KiB 간격으로 바꾸어 가며, 난수 중요도에서 선택 시간(GPU 정렬)을 측정한다.
2. 선택 시간이 1.6 ms 이하인 설정 가운데 두 값의 합이 가장 작은 것을 고른다.

그 결과 $(\ell_{\min},J)$는 네 가지 shape($896\times128$, $896\times896$, $896\times4864$, $4864\times896$)에 대하여 노트북에서 차례로 $(4,4)$, $(4,4)$, $(4,4)$, $(8,8)$ KiB로, Jetson Orin Nano에서 차례로 $(4,4)$, $(8,8)$, $(4,20)$, $(12,20)$ KiB로 정해졌다.

4.2절과 같이 Chunk Greedy는 예산보다 적은 행을 선택할 수 있다. 비교는 동일한 trace와 요청 예산을 기준으로 수행하고, 중요도는 각 방법이 반환한 mask에서 계산하였다.

</section>

#### 4.3.4 보존 중요도와 종류별 실행 시간

그림 4.5–4.7은 두 장치에서 측정한 $896\times896$의 결과이다. 세로축은 모두 보존 중요도이고, 가로축은 차례로 선택 시간, 읽기 시간, 전체 시간이다. 각 장치 안에서 세 그림은 같은 trace, 요청 예산과 mask를 사용한다. 각 점은 하나의 trace이며, 실선은 요청 예산별 중앙값을 연결한 것이다. 점선은 비교 기준으로 둔 Chunk Greedy(GPU 정렬)의 중앙값이다.

50% 예산인 $R=448$에서의 두 장치 중앙값은 표 4.6과 같다. Tiles는 각 장치의 기준 길이(노트북 $B=138$, Jetson $B=371$)를 사용하였다.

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

**선택 시간**에서 방법 간 차이가 가장 컸다. 노트북에서 Tiles의 선택 시간은 0.01 ms로 GPU 정렬을 쓰는 Chunk Greedy(1.04 ms)의 약 100분의 1이며 CPU 정렬(4.25 ms)과 비교하면 차이는 더 크다. Jetson Orin Nano에서도 Tiles의 선택 시간은 0.04 ms로 Chunk Greedy GPU 정렬(0.92 ms)의 약 23분의 1, CPU 정렬(1.92 ms)의 약 48분의 1이었다. 그림 4.5에서 보듯이 이 차이는 두 장치의 다른 예산에서도 일관되게 나타난다. 다만 100% 예산에서는 모든 방법이 선택 계산을 생략하고 전체 행을 읽는다. 그림 4.5와 그림 4.7에서 Chunk Greedy의 곡선이 마지막 점에서 왼쪽으로 이동하는 것은 이 때문이다.

두 방법의 선택 시간이 노트북에서 약 100배, Jetson에서 약 23배 차이 나는 데에는 후보 수 조정 조건과 구현 경로의 차이가 함께 작용한다. 첫째, 후보 수 측면에서 Chunk Greedy는 1.6 ms 한도 안에서 가장 촘촘한 간격을 고르는 규칙에 따라 $896\times896$($w=1.75$ KiB, 상한 768 KiB)에서 노트북은 $\ell_{\min}=J=4$ KiB(2행)로 219개 길이의 중첩 후보 74,241개에, Jetson은 $\ell_{\min}=J=8$ KiB(4행)로 109개 길이의 중첩 후보 18,530개에 점수를 매긴다. 사전 튜닝에서 후보 간격을 넓혀 후보 수를 줄이면 GPU 정렬 기준 선택 시간은 노트북(8–64 KiB)에서 0.10–0.28 ms, Jetson(12–64 KiB)에서 0.43–1.01 ms까지 감소한다. 반면 Tiles는 노트북($B=138$)에서 두 배치의 비중첩 완전 타일 11개(6개와 5개)와 잔여 구간($r=34$), Jetson($B=371$)에서 완전 타일 3개(2개와 1개)와 잔여 구간($r=77$) 위치만 평가한다. 둘째, 구현 측면에서 두 방법 모두 누적합 계산과 mask 구성은 최적화된 C++ 확장으로 CPU에서 수행한다. 그러나 Chunk Greedy(GPU 정렬)는 수만 개 후보의 점수를 GPU로 넘겨 PyTorch의 CUDA 정렬을 실행한 뒤 정렬 인덱스를 다시 CPU로 가져와 겹침 여부를 순서대로 검사하며, CPU 정렬은 단일 스레드에서 전체 후보를 정렬하느라 4.25 ms(노트북, 74,241개)와 1.92 ms(Jetson, 18,530개)가 걸린다. Jetson에서 노트북보다 배율이 작아진 것도 후보 수가 4분의 1로 줄어든 데다 CPU·GPU 공유 메모리 구조이고 Arm 코어의 단일 스레드 속도가 상대적으로 느려 Tiles가 0.04 ms 걸렸기 때문이다. 이에 비해 Tiles는 전체 정렬 대신 평균 선형 시간의 부분 선택(`std::nth_element`)으로 상위 $K$개 타일만 고르고 CPU 안에서 계산을 마치므로, 대규모 후보 정렬과 GPU 커널 호출·전송, 타일 간 겹침 검사가 모두 생략된다.

<figure class="report-figure report-figure--wide">
  <img src="figures/03/01_selection_latency_896x896.png" alt="노트북 896 × 896에서 보존 중요도와 선택 시간">
  <p align="center"><small>(a) 노트북 ($s\approx137.14$행)</small></p>
  <img src="figures/03/01_selection_latency_896x896_jetson.png" alt="Jetson Orin Nano 896 × 896에서 보존 중요도와 선택 시간">
  <p align="center"><small>(b) Jetson Orin Nano ($s\approx370.29$행)</small></p>
  <figcaption><em>그림 4.5: 두 장치에서의 보존 중요도와 선택 시간 ($896\times896$). 색은 요청 비율을 나타내며, 그림의 s는 각 장치의 $z_\ast$를 행 단위로 환산한 기준이고 Paper greedy와 Paper는 본문의 Chunk Greedy이다. Baseline/coarse와 fine 패널은 서로 다른 가로축 범위를 사용하고, 가로축은 로그 척도이다.</em></figcaption>
</figure>

**읽기 시간**의 방법 간 관계는 두 장치 모두 4.2절에서 비용 모델로 추정한 관계와 같았다. Tiles와 Chunk Greedy의 읽기 시간은 노트북에서 0.4 ms 안팎(0.41 vs 0.38 ms), Jetson에서 0.5–0.6 ms(0.62 vs 0.52 ms)로 비슷하고, Top-$R$은 노트북에서 그 약 다섯 배(1.99 ms), Jetson에서 약 여섯 배(3.55 ms)이다. 4.2절의 추정에서는 이 차이가 18–22배였으므로, 실측에서의 배율은 추정보다 작았다.

<figure class="report-figure report-figure--wide">
  <img src="figures/03/01_io_latency_896x896.png" alt="노트북 896 × 896에서 보존 중요도와 읽기 시간">
  <p align="center"><small>(a) 노트북 ($s\approx137.14$행)</small></p>
  <img src="figures/03/01_io_latency_896x896_jetson.png" alt="Jetson Orin Nano 896 × 896에서 보존 중요도와 읽기 시간">
  <p align="center"><small>(b) Jetson Orin Nano ($s\approx370.29$행)</small></p>
  <figcaption><em>그림 4.6: 두 장치에서의 보존 중요도와 읽기 시간 ($896\times896$).</em></figcaption>
</figure>

**전체 시간**은 두 장치 모두에서 Tiles가 가장 짧았다. Chunk Greedy는 두 장치 모두 읽기보다 선택에 더 긴 시간을 쓰므로, 읽기 시간이 비슷한데도 Tiles의 전체 시간은 노트북에서 Chunk Greedy(GPU 정렬)의 약 3분의 1(0.45 vs 1.49 ms), Jetson에서 약 절반(0.76 vs 1.58 ms)이었다. Top-$R$은 선택은 빠르지만 읽기 시간이 길어, 두 장치 모두 전체 시간이 Tiles의 네 배를 넘었다. 한편 이 조건에서 Tiles의 보존 중요도는 Chunk Greedy보다 노트북에서 3.6%p, Jetson에서 4.2%p 낮았다.

<figure class="report-figure report-figure--wide">
  <img src="figures/03/01_wall_latency_896x896.png" alt="노트북 896 × 896에서 보존 중요도와 전체 시간">
  <p align="center"><small>(a) 노트북 ($s\approx137.14$행)</small></p>
  <img src="figures/03/01_wall_latency_896x896_jetson.png" alt="Jetson Orin Nano 896 × 896에서 보존 중요도와 전체 시간">
  <p align="center"><small>(b) Jetson Orin Nano ($s\approx370.29$행)</small></p>
  <figcaption><em>그림 4.7: 두 장치에서의 보존 중요도와 선택·읽기 전체 시간 ($896\times896$).</em></figcaption>
</figure>

나머지 shape에서도 두 장치 모두 같은 관계가 나타나는지 보기 위해, 같은 장치·trace·요청 예산끼리 짝지어 Tiles의 측정값에서 Chunk Greedy의 측정값을 뺐다. Tiles는 각 장치와 shape의 기준 길이 $B=\lceil s\rceil$을, Chunk Greedy는 GPU 정렬을 사용하였다. 표 4.7은 장치와 shape마다 32개 trace와 8개 예산의 256쌍에서 구한 차이의 중앙값이다. 시간의 차이가 음수이면 Tiles가 더 짧다는 뜻이다.

표 4.7: 두 장치의 shape별 Tiles에서 Chunk Greedy(GPU 정렬)를 뺀 차이 (256쌍의 중앙값)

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

읽기 시간의 차이는 두 장치의 모든 shape에서 최대 0.11 ms 이내로 작았고, Jetson의 큰 두 shape($896\times4864$, $4864\times896$)에서는 오히려 Tiles의 읽기 시간이 소폭 더 짧았다($-0.08$ ms, $-0.03$ ms). 선택 시간의 절감 폭이 읽기 시간의 차이보다 훨씬 커서, 전체 시간은 두 장치의 네 가지 shape 모두에서 일관되게 Tiles가 짧았다. 보존 중요도는 두 장치 모두 $896\times128$에서 같거나 Tiles가 소폭 높았고, 나머지 세 shape에서는 Tiles가 약 0.7–1.9%p 낮았다.

## 제 5 장 결론

본 논문은 SSD의 처리량 포화를 고려하여 읽을 행을 선택하는 문제를 정확히 $R$개 행을 고르는 문제로 다시 정의하고, two-line 지연 모델 아래에서 최적해를 구하는 Global DP와 계산이 가벼운 타일 기반 선택 방법인 Tiles를 제시하였다.

SSD 포화 특성과 메모리 구조가 다른 두 하드웨어—PCIe 4.0 SSD와 외장 GPU를 갖춘 노트북과, PCIe 3.0 SSD와 공유 메모리를 갖춘 Jetson Orin Nano—에서 Tiles는 모두 Neuron Chunking의 greedy 선택 방법인 Chunk Greedy와 비슷한 읽기 시간을 훨씬 짧은 선택 시간으로 얻었다. $896\times896$ 가중치 행렬의 50% 예산에서 두 방법의 SSD 읽기 시간은 노트북에서 약 0.4 ms, Jetson에서 0.5–0.6 ms로 비슷하였으나, 선택 시간은 Tiles가 노트북에서 0.01 vs 1.04 ms(약 100분의 1), Jetson에서 0.04 vs 0.92 ms(약 23분의 1)였다. 그 결과 선택과 읽기를 합한 전체 시간은 Tiles가 노트북에서 약 3분의 1, Jetson에서 약 절반이었고, 두 장치의 네 가지 행렬 크기 모두에서 일관되게 Tiles가 더 짧았다. 그 대신 이 조건에서 Tiles의 보존 중요도는 3.6–4.2%p(전체 예산 쌍 중앙값 기준 최대 1.9%p) 낮았다.

비용 모델에서의 비교에서도 두 장치 모두 일관된 결과가 나타났다. 전환점이 세 배 가까이 다른 두 SSD($z_0=208$ KiB와 $636$ KiB)에서 two-line 모델은 각각 3.4%, 5.3%의 test MAPE로 읽기 비용을 근사하였고, 네 가지 행렬 크기의 50% 예산에서 Tiles와 Chunk Greedy는 모두 Global DP가 구한 최적 비율의 94.5% 이상에 도달하였다. 특히 전환점이 큰 Jetson에서는 네 가지 크기 중 세 곳에서 Tiles의 최적 대비 비율이 Chunk Greedy보다 높았다.

본 논문의 한계와 향후 과제는 다음과 같다.

- **모델의 정확도와 종단간 추론**: 선택 방법을 단일 행렬의 보존 중요도와 읽기 시간으로 평가하였다. 선택한 행만 읽어 실제 LLM이나 VLM 전체를 추론했을 때의 과제 정확도와 종단간 프레임 처리 시간은 후속 확인이 필요하다.
- **잔여 구간의 처리**: Tiles는 타일 길이로 나누어떨어지지 않는 잔여 예산을 단일 연속 구간으로 채운다. 이 구간이 완전 타일과 인접하지 않고 전환점보다 짧으면 3.5.3절의 최소 길이 조건에서 벗어나 추가 읽기 비용이 발생할 수 있다.
- **비용 모델**: Two-line 모델은 포화 이후의 처리량을 일정하다고 둔다. 두 장치의 실측 처리량에는 모두 요청 크기에 따른 국소적인 변동이 남아 있었고, 이 제약을 두지 않은 hinge 모델의 test 오차가 더 작았다.

## 참고문헌

[1] K. Alizadeh, S. I. Mirzadeh, D. Belenko, S. Khatamifard, M. Cho, C. C. Del Mundo, M. Rastegari, and M. Farajtabar, “LLM in a flash: Efficient large language model inference with limited memory,” in *Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)*, 2024, pp. 12562–12584.

[2] Y.-W. Jeong, Y. Park, K.-d. Seo, J. J. Yoo, and K. H. Park, “An SSD-based storage system for an interactive media server using video frame grouping,” *ETRI Journal*, vol. 35, no. 1, pp. 69–79, 2013.

[3] K. Yang, S. Kim, M. Kim, N. Zhang, C. Zhang, and Y. Lee, “VLM in a flash: I/O-efficient sparsification of vision-language model via neuron chunking,” in *39th Conference on Neural Information Processing Systems (NeurIPS 2025)*, 2025, arXiv:2511.18692.

[4] R. Bellman, *Dynamic Programming*. Princeton University Press, 1957.

[5] W. Dinkelbach, “On nonlinear fractional programming,” *Management Science*, vol. 13, no. 7, pp. 492–498, 1967.

## 부록: 재현 자료

4장의 두 하드웨어 결과를 생성한 Jupyter 노트북과 실행 코드, 측정 데이터, 분석 결과는 다음 저장소에 있다.

<https://github.com/yabsed/vlm-in-flash-jupyter>

Neuron Chunking의 Chunk Greedy와 SSD reader에는 원 논문의 [공개 구현](https://github.com/snuhcs/vlm-flash)을 사용하였다.

각 절의 결과를 생성한 노트북은 표 A.1과 같다. 모든 절의 측정 자료와 노트북은 이 저장소의 `results`(노트북)와 `jetson`(Jetson Orin Nano) 폴더에 동일한 하위 경로로 정리되어 있다(단, 요약 노트북인 `02_06`과 `03_05`는 `results/`에 있으며 `jetson/`의 표 수치는 해당 폴더의 CSV에서 동일한 식으로 계산하였다).

표 A.1: 절별 노트북 (`results/` 및 `jetson/` 공통)

| 절 | 노트북 | 내용 |
| --- | --- | --- |
| 4.1 | `01/01_01_measure_chunk_latency` | 읽기 비용 측정 |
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

## Abstract

**Tile-Based Selective Weight Loading under SSD Throughput Saturation**

<p align="right">
Handong Seol<br>
Department of Computer Science and Engineering<br>
The Undergraduate School<br>
Seoul National University
</p>

When a large language or vision-language model (VLM) runs on a portable device, weights that do not fit in DRAM stay on flash, and only the rows that matter for the current input are read. Because SSD throughput rises with request size and then saturates, read time for a given row budget depends on how contiguous the selected rows are. Neuron Chunking by Yang et al. models this behavior and poses row selection as maximizing retained importance per unit of estimated read time via a greedy multi-scale selector (Chunk Greedy).

This thesis shows that, because that formulation only bounds the row count from above, a single contiguous chunk is always optimal, and restates the problem as selecting exactly $R$ rows. It then introduces a two-line latency model that approximates throughput saturation with two line segments, splitting read cost into a term proportional to $R$ and a short-chunk penalty. Using this structure, it presents Global DP, which finds the optimal mask via dynamic programming and Dinkelbach's method, and Tiles, which selects fixed-length tiles in expected $O(N)$ time. When every chunk reaches the breakpoint, importance retained relative to Top-$R$ lower-bounds optimality, whereas an unmerged residual interval in Tiles requires the general efficiency factor.

On a laptop (PCIe 4.0 NVMe SSD, breakpoint 208 KiB) and a Jetson Orin Nano (PCIe 3.0 NVMe SSD, unified memory, breakpoint 636 KiB), the two-line model achieved test MAPEs of 3.4% and 5.3%. On activation traces from a language model, for an $896\times896$ matrix at a 50% budget, Tiles reached 95.9% (laptop) and 94.5% (Jetson) of the Global DP optimal ratio versus 96.8% and 94.8% for Chunk Greedy, exceeding 94.5% across all four shapes on both devices. In direct measurements, Tiles and Chunk Greedy had comparable SSD read times, while Tiles cut selection time by roughly 100$\times$ on the laptop (0.01 vs. 1.04 ms) and 23$\times$ on the Jetson (0.04 vs. 0.92 ms), reducing total time to about one third and one half and outperforming Chunk Greedy across every shape on both platforms.

**Keywords: selective weight loading, SSD throughput saturation, activation sparsification, dynamic programming, fractional programming, on-device inference**
